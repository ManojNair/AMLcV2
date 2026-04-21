# Azure ML Multi-Subscription Architecture

Redesign the Azure ML estate from a single subscription into a CAF-aligned Azure Landing Zone with a portfolio-based subscription split (~30 application subs), a central Azure ML Registry for cross-workspace MLOps, hub-and-spoke networking, and subscription vending — so batch-endpoint, compute-target, and core quotas are no longer the ceiling.

## Why the current design is hitting a wall

Microsoft's Azure ML service limits ([how-to-manage-quotas](https://learn.microsoft.com/azure/machine-learning/how-to-manage-quotas?view=azureml-api-2)) are enforced **per subscription, per region**. Relevant caps for your estate:

- **Endpoints per region (sum of managed online + Kubernetes + batch): 100** (hard default; increase possible but still bounded).
- **Deployments per region (sum across all types): 500**.
- **Total compute limit per region: default 500, absolute max 2,500** (shared across training clusters, compute instances, and managed online endpoint deployments).
- **Dedicated cores per region per VM family**: default 24–300, increasable.
- **Workspace is NOT a quota boundary** — 300 workspaces in one subscription still share the one sub-level pool.

Your current footprint in one subscription, one region:

- 100 products × 3 envs = **300 workspaces** (workspaces have no hard sub limit, but every compute target, endpoint, and core attached to them does).
- 300 × 14-node cluster = **~4,200 cores** committed, plus **≥300 compute targets** before counting compute instances and endpoint deployments — which is how you've reached the 2,500 compute-target ceiling.
- Even 1 batch endpoint per workspace would be **300 endpoints — 3× the 100-endpoint cap**.

CAF is explicit on the fix: ["Use subscriptions as scale units, and scale out resources and subscriptions as required"](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions#quota-and-capacity-recommendations). You need to go multi-subscription, and the right model is a CAF Azure Landing Zone.

## Recommended architecture: CAF Azure Landing Zone + portfolio split

### Subscription split strategy

Three viable axes, sized against the 100-endpoint and 2,500-compute hard caps:

- **Per product per env (~300 subs)** — maximum isolation, maximum ops overhead, unnecessary blast-radius isolation for most orgs.
- **Per env only (3 subs)** — simplest, but you'll hit the same limits again once you pass ~30 products per env.
- **Per portfolio per env (~30 subs)** — **recommended**: group ~10 related products into a "portfolio" (business domain, data domain, or tenant affinity). Each application landing zone subscription then holds ~10 workspaces, well under every quota with 5–10× headroom. Aligns with CAF's "flexible criteria to group subscriptions" ([subscription recommendations](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions#subscription-recommendations)).

Treat this as a default with two exceptions:

- **Elevated-criticality or noisy-neighbor products** get their own dedicated sub per env.
- **Sandbox/experimentation** uses a separate sub per portfolio under a `Sandbox` management group.

Sizing per portfolio-env sub (~10 products): ~10 workspaces, ~30–50 compute targets, ~20–50 endpoints — all comfortably under defaults. Request endpoint/compute increases only when a specific portfolio approaches them.

### Management group and subscription hierarchy

```mermaid
flowchart TD
    Root[Tenant Root Group]
    Root --> ALZ[Contoso-ALZ]
    ALZ --> Platform[Platform MG]
    ALZ --> LandingZones[Landing Zones MG]
    ALZ --> Sandbox[Sandbox MG]
    ALZ --> Decom[Decommissioned MG]

    Platform --> Identity[Identity Sub]
    Platform --> Mgmt[Management Sub - Log Analytics, Automation]
    Platform --> Conn[Connectivity Sub - Hub VNet, Firewall, DNS]

    LandingZones --> Corp[Corp MG - private workloads]
    Corp --> Shared[Shared AI Services Sub - central AML Registry, Purview, Feature Store]
    Corp --> P1D[Portfolio1-Dev Sub]
    Corp --> P1T[Portfolio1-Test Sub]
    Corp --> P1P[Portfolio1-Prod Sub]
    Corp --> PNOther["... Portfolio2..N x dev test prod ..."]
```

Total recommended subscription count (single-region): **~34**

- 3 platform (identity, management, connectivity)
- 1 shared AI services (registry, Purview, shared feature store)
- 10 portfolios × 3 envs = 30 application landing zones
- Optional: 1–2 sandbox subs under the Sandbox MG

### Reference architecture per application landing zone (Portfolio-Prod example)

```mermaid
flowchart LR
    subgraph ConnSub[Connectivity Sub]
        Hub[Hub VNet + Azure Firewall + Private DNS Zones]
    end
    subgraph SharedSub[Shared AI Services Sub]
        Registry[Azure ML Registry - models, components, environments]
        Purview[Microsoft Purview]
        ACRShared[Central ACR - base images]
    end
    subgraph PortfolioSub[Portfolio1-Prod Sub - spoke]
        Spoke[Spoke VNet - peered to hub]
        WS1[AML Workspace - Product A]
        WS2[AML Workspace - Product B]
        WSN[AML Workspace - Product ...]
        Cluster1[14-node Compute Cluster]
        Cluster2[14-node Compute Cluster]
        BEP[Batch Endpoints]
        KV[Key Vault]
        ADLS[ADLS Gen2]
        ACR[Workspace ACR]
        AI[App Insights]
    end

    Hub <--> Spoke
    WS1 --> Cluster1
    WS2 --> Cluster2
    WS1 --> BEP
    WS1 --> Registry
    WS2 --> Registry
    Registry --> WSN
    WS1 --> ADLS
    WS1 --> KV
    WS1 --> ACR
    ACRShared --> ACR
```

Key architectural choices inside every application landing zone (per [Azure ML as a data product](https://learn.microsoft.com/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/best-practices/azure-machine-learning) and [WAF service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-machine-learning)):

- **One workspace per product per env**, deployed into a dedicated resource group with its own Key Vault, App Insights, ACR, and storage.
- **Managed VNet isolation + private endpoints** on the workspace; public network access disabled. Enforced via Azure Policy.
- **User-assigned managed identities** per workspace; no keys.
- **Diagnostic logs** to the central Log Analytics in the Management sub.
- **Workspace-level quota caps** on VM families ([workspace-level quotas](https://learn.microsoft.com/azure/machine-learning/how-to-manage-quotas?view=azureml-api-2#workspace-level-quotas)) to prevent one product starving others inside the same portfolio sub.
- **Compute cluster**: move from fixed 14 nodes to `min_nodes=0, max_nodes=14` with idle scale-down (batch only — no SLA loss); this alone frees cores and reduces collision with the 2,500 compute-target cap.

### Cross-subscription MLOps with Azure ML Registry

The concern with splitting subscriptions is lineage between dev → test → prod. Azure ML **Registry** is designed for exactly this ([share models across workspaces with registries](https://learn.microsoft.com/azure/machine-learning/how-to-share-models-pipelines-across-workspaces-with-registries?view=azureml-api-2)):

- One **organization-wide registry** in the Shared AI Services sub (central catalog of models, components, environments).
- Optional per-portfolio registries for tighter access boundaries.
- Promotion flow: train in `Portfolio1-Dev` → register model version in the registry → deploy from registry to `Portfolio1-Test` workspace → on approval, deploy to `Portfolio1-Prod`. End-to-end lineage is preserved across subscriptions.

### Platform-level guardrails (defined once, applied everywhere)

Applied at the `Corp` management group so every application landing zone inherits them:

- Azure Policy set (built-in): workspace disables public network access; compute uses VNet; local auth disabled; private link; compute instances have idle shutdown; diagnostic logs enabled ([AML built-in policies](https://learn.microsoft.com/azure/well-architected/service-guides/azure-machine-learning#azure-policies)).
- RBAC baseline via Microsoft Entra groups (per portfolio): `ml-<portfolio>-<env>-reader/contributor/approver`.
- Cost: budget alerts per sub; tag policy (`product`, `portfolio`, `env`, `cost-center`).
- Networking: private DNS zones centralized in the Connectivity sub; spokes peered to the hub.

### Subscription vending

Automate new-portfolio or new-product onboarding ([subscription vending](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)) using the Microsoft-maintained modules:

- [Bicep AVM subscription vending module](https://github.com/Azure/bicep-registry-modules/tree/main/avm/ptn/lz/sub-vending), or
- [Terraform lz-vending module](https://registry.terraform.io/modules/Azure/lz-vending/azurerm/latest).

Define product lines: `aml-portfolio-dev`, `aml-portfolio-test`, `aml-portfolio-prod` — each template pre-provisions the spoke VNet, private DNS links, Log Analytics wiring, policy assignments, and a baseline workspace with managed VNet.

### Migration path from today's single subscription

1. Deploy the new landing zone (management groups, platform subs, policies) **in parallel** with the existing sub ([transition guidance](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/align-scenario-regional-org#transition-to-the-azure-landing-zone-reference-architecture)).
2. Stand up the Shared AI Services sub with the central Azure ML Registry.
3. Vend one portfolio (dev/test/prod subs) as a pilot; migrate 5–10 products into it. Re-create workspaces in the new subs and rehydrate models/components from the registry; point pipelines at new workspace IDs. Don't try to `Move-AzResource` workspaces — clean re-provision is safer.
4. Roll out portfolio-by-portfolio. Park the old sub under the `Decommissioned` MG once empty.
5. Proactively monitor per-sub usage against the 100-endpoint / 2,500-compute / core limits; create a workbook ([AML workspace metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-machinelearningservices-workspaces-metrics)) and raise limits per-sub only when a sub crosses 70%.

### What this buys you

- Hard caps effectively multiplied by ~30: **3,000 endpoints, 75,000 compute-target slots, 30× core quota** across the estate — without needing any non-standard limit increases.
- Blast radius of a misbehaving product is contained to one portfolio-env sub.
- Cost/chargeback is clean (subscription = billing boundary per portfolio-env).
- Scales: when a portfolio grows past its sub's headroom, vend another sub for it — no redesign.

### Networking limits — comprehensive assessment

Hub-and-spoke at this scale involves more than just VNet peering. Every networking primitive has its own ceiling. The table below maps each Azure networking limit against our concrete usage at 100 products (30 spokes) and 300 products (90 spokes).

| Networking limit | Azure limit | At 30 spokes (100 products) | At 90 spokes (300 products) | Action required |
|---|---|---|---|---|
| VNet peerings per VNet | 500 (default), **1,000 (max)** | 30 | 90 | None. At ~500 spokes switch to Azure Virtual WAN. |
| Private DNS zone VNet links | **1,000 per zone** | ~30 links/zone | ~90 links/zone | None. Well under limit at any realistic scale. |
| Private endpoints per VNet | **1,000** | ~60–80 PEs per spoke | ~60–80 PEs per spoke | None. Per-spoke count stays constant; this limit is per VNet, not total. |
| NSG rules per NSG | 1,000 (default), **4,096 (max)** | ~20–30 rules | ~20–30 rules | None. Rules are per-spoke; the hub NSG is the only one that grows with scale. |
| Routes per route table (UDR) | **400** | ~5–10 (RFC 1918 + AML FQDNs) | ~5–10 | None. Force-tunnel to Firewall uses a default route (0.0.0.0/0), not per-spoke routes. |
| Azure Firewall policy rules | **10,000 FQDN rules per policy** | ~100–200 (AML FQDNs + OS patch repos) | ~200–500 | None. AML requires ~30 FQDNs per workspace; use wildcard FQDN rules to keep count low. |
| Subnets per VNet | **3,000** | 2 per spoke (`aml-compute`, `private-endpoints`) | 2 per spoke | None. |
| VNet address space per subscription | No hard cap (CIDR planning) | Requires /16 per spoke if naively allocated | Requires careful IPAM | **Action: allocate from a central IPAM (see IP plan below).** |

#### IP address plan

IP address exhaustion is the most common failure mode in hub-and-spoke at scale. Every spoke needs a non-overlapping CIDR block, and the hub needs its own ranges. Plan this upfront; retrofitting CIDR is painful.

```
10.0.0.0/8  — entire enterprise range reserved for Azure
├── 10.0.0.0/16  — Hub VNet (Connectivity Sub)
│    ├── 10.0.0.0/24  — GatewaySubnet (ExpressRoute / VPN)
│    ├── 10.0.1.0/24  — AzureFirewallSubnet (Azure Firewall requires /26 min; /24 gives room)
│    ├── 10.0.2.0/24  — AzureBastionSubnet
│    └── 10.0.3.0/24  — Management / Jumpbox subnet
│
├── 10.1.0.0/16  — Shared AI Services Sub
│    ├── 10.1.0.0/24  — private-endpoints subnet
│    └── 10.1.1.0/24  — reserved
│
├── 10.100.0.0/8 — Application Landing Zones (spokes)
│    ├── Portfolio1-Dev   : 10.100.0.0/22   (1,022 IPs — covers ~10 workspaces with PEs + compute)
│    ├── Portfolio1-Test  : 10.100.4.0/22
│    ├── Portfolio1-Prod  : 10.100.8.0/22
│    ├── Portfolio2-Dev   : 10.100.12.0/22
│    ├── Portfolio2-Test  : 10.100.16.0/22
│    ├── Portfolio2-Prod  : 10.100.20.0/22
│    └── ...  (each portfolio block = 3 × /22 = /20 per portfolio)
│
│    Capacity: 10.100.0.0/10 → 4 million IPs → room for 1,024 × /22 spokes
```

A `/22` per spoke (1,022 usable IPs) is sized for ~10 workspaces each needing:
- 6 private endpoints × 1 IP = 6 IPs per workspace → 60 IPs for 10 workspaces
- Compute cluster nodes: up to 14 nodes × 1 IP = 14 IPs per cluster → 140 IPs for 10 clusters
- AML managed VNet overhead (internal addresses): ~50 IPs per workspace → 500 IPs buffer

Total per spoke: ~700 IPs in active use, `/22` = 1,022 — comfortable with ~30% buffer.

> **IPAM tooling**: Use [Azure IPAM](https://azure.github.io/ipam/) (open-source, deploys to Azure) or your existing IPAM tool. Stamp the CIDR assignment into the subscription vending module so every new spoke is auto-allocated without overlap.

#### Private DNS zones required for AML

Each workspace needs DNS records in **five** private DNS zones. These zones must exist in the Connectivity sub; each new spoke VNet must be linked to all five.

| DNS zone | Used by |
|---|---|
| `privatelink.api.azureml.ms` | AML workspace API |
| `privatelink.notebooks.azure.net` | AML notebooks |
| `privatelink.blob.core.windows.net` | ADLS / Blob storage |
| `privatelink.file.core.windows.net` | Azure File storage |
| `privatelink.vaultcore.azure.net` | Azure Key Vault |
| `privatelink.azurecr.io` | Azure Container Registry |

6 zones × 90 spokes = **540 VNet links** — well under the 1,000-link-per-zone limit at any scale this design targets.

> The subscription vending module must add each new spoke VNet as a link to all six zones automatically. Without this, private-endpoint DNS resolution fails silently (the workspace appears to provision but jobs fail with network errors).

#### Azure Firewall FQDN rules for AML

Each AML workspace needs outbound connectivity to a set of Microsoft endpoints for training jobs (OS patching, Python packages, telemetry). Using **Firewall Policy with FQDN tags** keeps rule count manageable:

| Rule type | FQDNs covered | Approach |
|---|---|---|
| Azure ML service | `*.api.azureml.ms`, `*.notebooks.azure.net` | FQDN tag `AzureMachineLearning` (built-in tag, covers all required AML FQDNs) |
| Azure Monitor | `*.monitor.azure.com`, `*.applicationinsights.azure.com` | FQDN tag `AzureMonitor` |
| ACR base images | `mcr.microsoft.com`, `*.data.mcr.microsoft.com` | FQDN tag `MicrosoftContainerRegistry` |
| OS / Python packages | `packages.microsoft.com`, `pypi.org`, `files.pythonhosted.org`, `conda.anaconda.org` | Explicit FQDN rules — allow-list only the package repos your products use |
| Conda / pip mirrors | Internal Artifactory/Nexus (recommended for air-gapped) | Single FQDN rule to internal proxy; block direct pypi access via deny rule |

Rule count with FQDN tags: **~10–15 rules** — negligible against the 10,000-rule limit.

> **Recommendation**: enforce an internal pip/conda proxy (Artifactory or Azure Artifacts) in prod. It eliminates the open outbound to public package repos entirely, speeds up cluster startup (packages cached locally), and makes supply-chain auditing tractable.

#### AML Managed VNet vs. bring-your-own VNet

Azure ML workspaces have two isolation modes:

| Mode | What it does | Recommended for |
|---|---|---|
| **Managed VNet** (recommended) | AML creates and manages a per-workspace VNet. You declare outbound rules; AML creates the private endpoints automatically inside it. No subnet management. | Almost all workloads — simpler, less error-prone |
| **Bring-your-own VNet (BYO-VNet)** | You manage subnets, NSGs, UDRs. Full control but you own all the complexity. | Cases where you need to co-locate AML compute on the same VNet as a database or another service that can't use private endpoints |

With Managed VNet: the spoke VNet in the subscription still exists (for private endpoints on the workspace ARM resource, storage, ACR, Key Vault), but the actual compute traffic runs inside AML's managed VNet and exits through a managed private endpoint to the spoke/hub. This is simpler to operate and is what the subscription vending template should deploy.

### Design decisions

- **Single region** — sized for single region. If you later add a second region, the same limits reset per region, giving instant additional headroom for any sub under pressure; this is the cheapest relief valve and worth keeping in reserve.
- **Landing Zone style**: full CAF ALZ (not lightweight). At 100 products and enterprise scale, the policy/RBAC/networking standardization and subscription vending are what keep this manageable — lightweight saves days of setup and costs months of ops pain later.
- **Split axis**: portfolio (~10 products) per env. Revisit to "per product per env" only for the small number of products with regulatory isolation or truly hostile noisy-neighbor profiles.

## Implementation roadmap

1. **Foundation** — Stand up Azure Landing Zone foundation: management group hierarchy (Platform / Landing Zones / Sandbox / Decommissioned), platform subs (Identity, Management, Connectivity), hub VNet + Azure Firewall + private DNS zones, central Log Analytics.
2. **Policy & RBAC** — Apply AML Azure Policy set at the Corp MG (no public network, VNet required, private link, diagnostic logs, idle shutdown, tag enforcement); define Entra group RBAC baseline per portfolio/env.
3. **Shared services** — Create Shared AI Services subscription with the central Azure ML Registry, Microsoft Purview, central ACR for base images, and (optional) central feature store.
4. **Vending** — Implement subscription vending using the AVM Bicep or Terraform lz-vending module; define product lines `aml-portfolio-dev/test/prod` that pre-provision spoke VNet, DNS, policies, and a baseline AML workspace with managed VNet.
5. **Portfolio model** — Define the 10 portfolios by grouping the 100 products (by business domain, data domain, or tenant); identify any high-criticality or noisy products that warrant dedicated single-product subs.
6. **Pilot migration** — Vend the first portfolio (dev/test/prod), migrate 5–10 pilot products by re-provisioning workspaces and rehydrating assets via Azure ML Registry; validate cross-subscription dev→test→prod promotion flow.
7. **Compute right-sizing** — Convert 14-node fixed clusters to autoscaled clusters (`min_nodes=0, max_nodes=14`) with idle scale-down; set workspace-level VM-family quota caps per workspace inside each portfolio sub.
8. **Rollout** — Roll out remaining portfolios wave by wave; decommission the original single subscription once empty and move it under the Decommissioned MG.
9. **Observability** — Build an Azure Monitor workbook tracking per-sub endpoint count, compute-target count, and core usage against limits; alert at 70% so limit increases or new subs can be vended proactively.

## Architecture diagrams

All diagrams are Mermaid — they render natively in Cursor preview, GitHub, Confluence (mermaid macro), and mermaid.live.

### Full landing zone topology (Azure Architecture Center style)

```mermaid
architecture-beta
    group tenant(logos:microsoft-azure)[Microsoft Entra Tenant Contoso]

    group platform(cloud)[Platform Landing Zone] in tenant
    group connsub(cloud)[Connectivity Subscription] in platform
    group idsub(cloud)[Identity Subscription] in platform
    group mgmtsub(cloud)[Management Subscription] in platform

    service fw(logos:microsoft-azure)[Azure Firewall Premium] in connsub
    service hub(logos:microsoft-azure)[Hub VNet] in connsub
    service pdns(logos:microsoft-azure)[Private DNS Zones] in connsub
    service bastion(logos:microsoft-azure)[Azure Bastion] in connsub

    service entra(logos:microsoft-azure)[Microsoft Entra ID] in idsub
    service pim(logos:microsoft-azure)[Entra PIM] in idsub

    service law(logos:microsoft-azure)[Log Analytics Workspace] in mgmtsub
    service mon(logos:microsoft-azure)[Azure Monitor] in mgmtsub
    service defender(logos:microsoft-azure)[Defender for Cloud] in mgmtsub

    group shared(cloud)[Shared AI Services Subscription] in tenant
    service registry(logos:microsoft-azure)[Azure ML Registry] in shared
    service purview(logos:microsoft-azure)[Microsoft Purview] in shared
    service acrc(logos:microsoft-azure)[Central ACR] in shared
    service fs(logos:microsoft-azure)[Feature Store] in shared

    group devsub(cloud)[Portfolio1 Dev Sub] in tenant
    service wsdev(logos:microsoft-azure)[AML Workspace Dev] in devsub
    service cldev(logos:microsoft-azure)[Compute Cluster Dev] in devsub

    group testsub(cloud)[Portfolio1 Test Sub] in tenant
    service wstest(logos:microsoft-azure)[AML Workspace Test] in testsub
    service cltest(logos:microsoft-azure)[Compute Cluster Test] in testsub

    group prodsub(cloud)[Portfolio1 Prod Sub] in tenant
    service wsprod(logos:microsoft-azure)[AML Workspace Prod] in prodsub
    service clprod(logos:microsoft-azure)[Compute Cluster Prod] in prodsub
    service bep(logos:microsoft-azure)[Batch Endpoint] in prodsub
    service adls(logos:microsoft-azure)[ADLS Gen2] in prodsub
    service kv(logos:microsoft-azure)[Key Vault] in prodsub
    service acrp(logos:microsoft-azure)[Workspace ACR] in prodsub
    service ai(logos:microsoft-azure)[App Insights] in prodsub

    hub:R -- L:fw
    hub:B -- T:pdns
    wsdev:T -- B:hub
    wstest:T -- B:hub
    wsprod:T -- B:hub
    wsdev:R -- L:registry
    wstest:R -- L:registry
    wsprod:R -- L:registry
    wsprod:B -- T:clprod
    wsprod:L -- R:adls
    wsprod:L -- R:kv
    wsprod:R -- L:bep
    acrc:B -- T:acrp
    law:L -- R:wsprod
```

> Note: `architecture-beta` renders Azure icons inline in Cursor preview, GitHub, and mermaid.live. If a renderer doesn't support it, the second view below is a compatible fallback.

### Hub-and-spoke networking (expanded to show multiple portfolios)

```mermaid
flowchart TB
    classDef plat fill:#0078D4,stroke:#004578,color:#fff
    classDef shared fill:#107C10,stroke:#064A06,color:#fff
    classDef alz fill:#5C2D91,stroke:#2B0B4E,color:#fff
    classDef extern fill:#C8C6C4,stroke:#605E5C,color:#000

    subgraph OnPrem[On-Premises or Corporate Network]
        ER["ExpressRoute / VPN"]:::extern
        Users["Data Scientists / MLOps Engineers"]:::extern
    end

    subgraph ConnSub["Connectivity Sub (Platform)"]
        HubVNet["Hub VNet"]
        AFW["Azure Firewall Premium"]
        PDNS["Private DNS Zones (privatelink.api.azureml.ms etc.)"]
        Bastion["Azure Bastion"]
    end

    subgraph MgmtSub["Management Sub (Platform)"]
        LAW["Log Analytics Workspace"]
        DfC["Defender for Cloud"]
        AutoAcct["Automation Account"]
    end

    subgraph IdSub["Identity Sub (Platform)"]
        Entra["Microsoft Entra ID + PIM"]
    end

    subgraph SharedSub["Shared AI Services Sub"]
        Reg["Azure ML Registry (central)"]
        Purview["Microsoft Purview"]
        CentralACR["Central ACR (base images)"]
        FS["Feature Store (optional)"]
    end

    subgraph P1D["Portfolio1-Dev Sub (spoke)"]
        P1DV["Spoke VNet + PEs"]
        P1DW["AML Workspaces"]
    end
    subgraph P1T["Portfolio1-Test Sub (spoke)"]
        P1TV["Spoke VNet + PEs"]
        P1TW["AML Workspaces"]
    end
    subgraph P1P["Portfolio1-Prod Sub (spoke)"]
        P1PV["Spoke VNet + PEs"]
        P1PW["AML Workspaces"]
    end

    subgraph P2P["Portfolio2-Prod Sub (spoke)"]
        P2PV["Spoke VNet + PEs"]
        P2PW["AML Workspaces"]
    end

    subgraph PNP["Portfolio N x env Subs (n=10)"]
        PNPV["Spoke VNets + PEs"]
    end

    ER --> AFW
    Users --> Bastion
    Bastion --> HubVNet
    AFW <--> HubVNet
    HubVNet <--> PDNS

    HubVNet <--> P1DV
    HubVNet <--> P1TV
    HubVNet <--> P1PV
    HubVNet <--> P2PV
    HubVNet <--> PNPV

    P1DW -- diag logs --> LAW
    P1TW -- diag logs --> LAW
    P1PW -- diag logs --> LAW
    P2PW -- diag logs --> LAW

    P1DW -- publish models --> Reg
    Reg -- deploy models --> P1TW
    Reg -- deploy models --> P1PW
    Reg -- deploy models --> P2PW

    CentralACR -- base images --> P1DW
    CentralACR -- base images --> P1PW

    Entra -. RBAC .-> P1PW
    Entra -. RBAC .-> P1TW
    Entra -. RBAC .-> P1DW
    DfC -. policy eval .-> P1PW

    class ConnSub,MgmtSub,IdSub plat
    class SharedSub shared
    class P1D,P1T,P1P,P2P,PNP alz
    class OnPrem extern
```

### Inside a single application landing zone (Portfolio-Prod subscription)

```mermaid
flowchart LR
    classDef net fill:#0078D4,stroke:#004578,color:#fff
    classDef ml fill:#5C2D91,stroke:#2B0B4E,color:#fff
    classDef data fill:#008272,stroke:#003B36,color:#fff
    classDef sec fill:#A80000,stroke:#4C0000,color:#fff
    classDef obs fill:#8661C5,stroke:#3C2A70,color:#fff

    subgraph Hub[Connectivity Sub]
        HV["Hub VNet"]:::net
        FW["Azure Firewall"]:::net
        DNS["Private DNS Zones"]:::net
    end

    subgraph Spoke[Portfolio1-Prod Subscription]
        direction TB
        SV["Spoke VNet"]:::net
        PESubnet["private-endpoints subnet"]:::net
        ComputeSubnet["aml-compute subnet"]:::net

        subgraph RG_ProductA["RG: product-a-prod"]
            WSA["AML Workspace - Product A"]:::ml
            CLA["Compute Cluster min=0 max=14"]:::ml
            BEA["Batch Endpoints"]:::ml
            KVA["Key Vault"]:::sec
            SAA["ADLS Gen2 (workspace default)"]:::data
            ACRA["ACR"]:::ml
            AIA["App Insights"]:::obs
            MIA["User-Assigned Managed Identity"]:::sec
        end

        subgraph RG_ProductB["RG: product-b-prod"]
            WSB["AML Workspace - Product B"]:::ml
            CLB["Compute Cluster min=0 max=14"]:::ml
            BEB["Batch Endpoints"]:::ml
        end
    end

    subgraph DataSrc[Enterprise Data Landing Zone]
        DLZ["ADLS Gen2 / OneLake"]:::data
        DBX["Azure Databricks"]:::data
    end

    subgraph Shared[Shared AI Services Sub]
        Reg["Azure ML Registry"]:::ml
        Purv["Microsoft Purview"]:::data
    end

    subgraph Mgmt[Management Sub]
        LAW["Log Analytics"]:::obs
    end

    HV <--> SV
    HV --- DNS
    FW --- HV

    WSA --- PESubnet
    CLA --- ComputeSubnet
    WSA --> CLA
    WSA --> BEA
    WSA --> KVA
    WSA --> SAA
    WSA --> ACRA
    WSA -- telemetry --> AIA
    MIA -. auth .-> WSA
    MIA -. auth .-> SAA

    WSB --- PESubnet
    CLB --- ComputeSubnet
    WSB --> CLB
    WSB --> BEB

    SAA <-- private endpoint --> DLZ
    WSA <-- data access --> DBX
    SAA -- catalog --> Purv

    WSA <-- register / deploy --> Reg
    WSB <-- register / deploy --> Reg

    WSA -- diag --> LAW
    WSB -- diag --> LAW
    BEA -- diag --> LAW
```

### MLOps promotion flow across subscriptions

```mermaid
sequenceDiagram
    autonumber
    participant DS as Data Scientist
    participant Dev as Portfolio1-Dev Sub<br/>(AML Workspace)
    participant Reg as Shared AI Services Sub<br/>(AML Registry)
    participant Test as Portfolio1-Test Sub<br/>(AML Workspace)
    participant Prod as Portfolio1-Prod Sub<br/>(AML Workspace + Batch Endpoint)
    participant Mon as Management Sub<br/>(Log Analytics)

    DS->>Dev: az ml job create (training pipeline)
    Dev->>Dev: Run on compute cluster (min=0, max=14)
    Dev->>Reg: az ml model create --registry-name org-registry
    Note over Reg: Model version v1 registered<br/>with lineage to Dev run
    Reg->>Test: Deploy to batch endpoint (CI/CD)
    Test->>Test: Run validation / integration tests
    Test-->>Reg: Promote model v1 -> Approved
    Reg->>Prod: Deploy to batch endpoint (CD, approval gated)
    Prod->>Prod: Score batches against ADLS data
    Prod->>Mon: Diagnostic logs + metrics
    Test->>Mon: Diagnostic logs + metrics
    Dev->>Mon: Diagnostic logs + metrics
```

### Detailed landing-zone topology (nested subscriptions view)

An expanded view that shows the full set of application landing zones (Portfolio1 dev/test/prod fully expanded, Portfolios 2–10 collapsed), and the key cross-sub flows. Renders in standard Mermaid — no Azure-icon pack required.

```mermaid
flowchart TB
    classDef platmg fill:#E6F2FB,stroke:#0078D4,color:#243A5E,stroke-width:2px
    classDef corpmg fill:#F3E8FD,stroke:#773ADC,color:#243A5E,stroke-width:2px
    classDef platsub fill:#FFFFFF,stroke:#0078D4,color:#243A5E
    classDef sharedsub fill:#FFFFFF,stroke:#107C10,color:#243A5E
    classDef alzsub fill:#FFFFFF,stroke:#5C2D91,color:#243A5E
    classDef netres fill:#0078D4,stroke:#004578,color:#fff
    classDef mlres fill:#773ADC,stroke:#2B0B4E,color:#fff
    classDef computeres fill:#FF8C00,stroke:#8A4A00,color:#fff
    classDef datares fill:#107C10,stroke:#064A06,color:#fff
    classDef secres fill:#D13438,stroke:#7A1F21,color:#fff
    classDef obsres fill:#8661C5,stroke:#3C2A70,color:#fff
    classDef placeholder fill:#FAFAFA,stroke:#999,color:#555,stroke-dasharray:5 5

    subgraph TenantTitle[Microsoft Entra Tenant]

        subgraph PlatMG["Platform Management Group"]
            subgraph IdSub2["Identity Sub"]
                EID["Microsoft Entra ID"]:::netres
                EPIM["Entra PIM"]:::netres
            end
            subgraph MgmtSub2["Management Sub"]
                LAW2["Log Analytics"]:::obsres
                MON2["Azure Monitor"]:::obsres
                DFC2["Defender for Cloud"]:::secres
                POL2["Azure Policy"]:::netres
            end
            subgraph ConnSub2["Connectivity Sub"]
                HUB2["Hub VNet"]:::netres
                FW2["Azure Firewall"]:::secres
                PDNS2["Private DNS Zones"]:::netres
                BST2["Azure Bastion"]:::netres
            end
        end

        subgraph CorpMG["Corp / Landing Zones Management Group"]

            subgraph SharedSub2["Shared AI Services Sub"]
                SREG["Azure ML Registry"]:::mlres
                SPV["Microsoft Purview"]:::datares
                SCACR["Central ACR"]:::netres
                SFS["Feature Store"]:::datares
            end

            subgraph P1Dev["Portfolio1 - Dev Sub (spoke)"]
                P1DVN["Spoke VNet + PEs"]:::netres
                P1DWS["~10 AML Workspaces"]:::mlres
                P1DCL["Compute Clusters min=0 max=14"]:::computeres
                P1DS["Key Vault | ADLS | ACR | AI"]:::datares
            end

            subgraph P1Test["Portfolio1 - Test Sub (spoke)"]
                P1TVN["Spoke VNet + PEs"]:::netres
                P1TWS["~10 AML Workspaces"]:::mlres
                P1TBE["Batch Endpoints (integration)"]:::computeres
                P1TS["Key Vault | ADLS | ACR | AI"]:::datares
            end

            subgraph P1Prod["Portfolio1 - Prod Sub (spoke)"]
                P1PVN["Spoke VNet + PEs"]:::netres
                P1PWS["~10 AML Workspaces"]:::mlres
                P1PCL["Compute Clusters min=0 max=14"]:::computeres
                P1PBE["Batch Endpoints (prod scoring)"]:::computeres
                P1PS["Key Vault | ADLS | ACR | AI"]:::datares
            end

            subgraph P2["Portfolio2 - Dev/Test/Prod (3 subs)"]
                P2lbl["~10 workspaces per sub<br/>vended from same template"]:::placeholder
            end
            subgraph P3["Portfolio3 - Dev/Test/Prod (3 subs)"]
                P3lbl["Same baseline pattern"]:::placeholder
            end
            subgraph PN["Portfolio4..10 - 21 more subs"]
                PNlbl["Total application LZs: 30"]:::placeholder
            end
        end
    end

    HUB2 <--> P1DVN
    HUB2 <--> P1TVN
    HUB2 <--> P1PVN
    HUB2 -. peering .-> P2
    HUB2 -. peering .-> P3
    HUB2 -. peering .-> PN

    P1DWS -- publish model --> SREG
    SREG -- deploy to test --> P1TWS
    SREG -- approved deploy to prod --> P1PWS
    SREG -. shared across portfolios .- P2
    SREG -. shared across portfolios .- P3

    SCACR -- base images --> P1DWS
    SCACR -- base images --> P1PWS

    P1DS -. diag logs .-> LAW2
    P1TS -. diag logs .-> LAW2
    P1PS -. diag logs .-> LAW2
    P1PBE -. diag logs .-> LAW2

    EID -. RBAC .-> P1PWS
    POL2 -. policy inheritance .-> CorpMG

    class PlatMG platmg
    class CorpMG corpmg
    class IdSub2,MgmtSub2,ConnSub2 platsub
    class SharedSub2 sharedsub
    class P1Dev,P1Test,P1Prod,P2,P3,PN alzsub
```

## Scaling beyond 100 products

The design is **linear in the number of portfolios** — growth scales predictably without architectural change.

### Sizing at different product counts

| Product count | Portfolio density | Portfolios | App LZ subs (×3 envs) | Platform + shared subs | **Total** |
|---|---|---|---|---|---|
| 100 (today's target) | 10 | 10 | 30 | 4 | **~34** |
| 200 | 10 | 20 | 60 | 4 | ~64 |
| 200 | 15 | ~14 | 42 | 4 | ~46 |
| **300** | **10** | **30** | **90** | **4** | **~94** |
| **300** | **15** | **20** | **60** | **4** | **~64** |
| **300** | **20** | **15** | **45** | **4** | **~49** |
| 500 | 20 | 25 | 75 | 4 | ~79 |

At every row, per-sub resource counts stay the same (~10–20 workspaces, ~30–50 compute targets, ~20–50 endpoints) — nothing inside a sub gets closer to the limits as the estate grows. You just vend more subs.

### Azure platform ceilings we will not approach

| Azure limit | Value | Our usage at 300 products | Headroom |
|---|---|---|---|
| Subscriptions per tenant | 5,000 | ~94 | 50× |
| Management groups per tenant | 10,000 | ~8 | 1,000× |
| Policy assignments per scope | 200 | ~15 | 13× |
| Role assignments per sub | 2,000 | ~50 | 40× |

### Pinch points to watch as we grow

Five things to monitor as the estate scales past 100 products — none is a blocker, but each has a threshold where the design pattern needs a targeted tweak:

1. **Hub VNet peering count.** Default 500, max 1,000 per VNet. At 90 spokes (300 products, 10 per portfolio) we're comfortably under. Past ~500 spokes, switch to **Azure Virtual WAN**, which scales horizontally and is the Microsoft-recommended pattern for very large enterprise networks.
2. **Central Azure ML Registry.** No hard item limit, but RBAC granularity becomes awkward past ~50 portfolios (too many groups with access to one registry). Lever: **split into per-BU registries** (e.g., `registry-retail`, `registry-finance`, `registry-supplychain`) — still centrally vended from the Shared AI Services sub. Accept two-registry promotion for the rare cross-BU model reuse.
3. **Central Log Analytics workspace.** A single LAW can comfortably handle hundreds of GB/day. Past ~1 TB/day ingestion (rough threshold for a 300-product estate with verbose AML diag logs), split into **per-BU LAWs** by replicating the Management sub pattern into each BU's MG, and chain to a higher-level LAW for cross-BU reporting.
4. **Platform team capacity.** Operational cost is ~linear in sub count, but vending + MG-level policy inheritance keeps the per-sub cost low. Target ratio: **~1 FTE platform engineer per 25 application LZ subs** at steady state. Below that, you'll backlog on vending requests; above, you're overstaffed.
5. **Cost Management query scope.** Cost Management queries bound per scope; past ~100 subs, avoid tenant-wide scans in dashboards and use **per-portfolio or per-BU rollups** with scheduled exports to ADLS for long-range analytics.

### Levers to control sub sprawl

If the platform team wants to flatten the growth curve, three levers are available — each has a trade-off, choose based on org maturity:

- **Increase portfolio density** from 10 → 15 → 20 products per sub. Still leaves 2–3× headroom on per-sub limits; sub count grows 2× slower. Trade-off: larger blast radius inside a portfolio if a single product misbehaves. Recommended from ~150 products onwards.
- **Collapse Dev + Test into one sub** per portfolio once CI/CD is mature; keep Prod isolated. Drops from 3 subs/portfolio to 2 — **~33% fewer subs** overall. Trade-off: dev-test isolation reduced, fewer independent quota pools for integration testing. Recommended only when promotion pipelines are trusted.
- **Promote the largest BUs to their own sub-MG** once a BU holds 3+ portfolios. Gives the BU policy autonomy without breaking platform governance. Enables per-BU registry and LAW. Recommended from ~50 portfolios onwards.

### Where we'd redesign instead of scale

The current design holds cleanly through **~500 products / ~80 portfolios**. Beyond that, consider:

- **Multi-region active** to double per-sub limits naturally — each region has its own 100-endpoint / 2,500-compute budget, giving every portfolio an instant 2× headroom.
- **Azure Virtual WAN** instead of classic hub-and-spoke (past ~500 spokes, or multi-hub).
- **Data mesh pattern** with per-BU data landing zones feeding per-BU AI landing zones — appropriate once the org has defined formal data domains and product ownership.

> **Bottom line**: this architecture is explicitly designed to scale. Going from 100 → 300 products adds ~60 subs but requires zero redesign — just more vending calls. The Microsoft-recommended pattern is exactly this: treat subscriptions as scale units, automate vending, and keep the platform/shared/application-LZ split stable as the portfolio grows.

## References

- [Azure ML quotas and limits](https://learn.microsoft.com/azure/machine-learning/how-to-manage-quotas?view=azureml-api-2)
- [CAF subscription design](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions)
- [Azure Landing Zone reference architecture](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- [Subscription vending](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)
- [Azure ML as a data product](https://learn.microsoft.com/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/best-practices/azure-machine-learning)
- [Azure ML Well-Architected service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-machine-learning)
- [Share models across workspaces with registries](https://learn.microsoft.com/azure/machine-learning/how-to-share-models-pipelines-across-workspaces-with-registries?view=azureml-api-2)
- [AML managed VNet isolation](https://learn.microsoft.com/azure/machine-learning/how-to-managed-network)
- [Azure subscription limits](https://learn.microsoft.com/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Azure Virtual WAN overview](https://learn.microsoft.com/azure/virtual-wan/virtual-wan-about)
