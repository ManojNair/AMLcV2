# Azure Machine Learning at Scale — Multi-Subscription Architecture Handbook

> **Audience**: Cloud architects, platform engineers, MLOps engineers, data-science leads.
> **Goal**: Understand why the current single-subscription Azure ML estate has hit Azure limits, what the target multi-subscription landing-zone architecture looks like, and exactly how to migrate to it without breaking production.
> **Status**: Draft v1.0 — for review.

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [Why we need to change — the current-state problem](#2-why-we-need-to-change--the-current-state-problem)
3. [Azure ML concepts — the building blocks explained](#3-azure-ml-concepts--the-building-blocks-explained)
4. [Quota math — how it all adds up to the ceiling](#4-quota-math--how-it-all-adds-up-to-the-ceiling)
5. [Azure Landing Zones in 5 minutes](#5-azure-landing-zones-in-5-minutes)
6. [Target architecture](#6-target-architecture)
7. [Component deep dive — inside an application landing zone](#7-component-deep-dive--inside-an-application-landing-zone)
8. [Migration playbook — single subscription to multi-subscription](#8-migration-playbook--single-subscription-to-multi-subscription)
9. [Operational guardrails (day-2)](#9-operational-guardrails-day-2)
10. [FAQ](#10-faq)
11. [References](#11-references)

---

## 1. Executive summary

> **TL;DR**
> Our current state — 100 products × 3 environments × 14-node clusters all in one subscription — is structurally incompatible with Azure's per-subscription service limits for Azure ML. The remediation is not "ask for more quota"; it is to split the estate into an **Azure Landing Zone** with ~30 application-landing-zone subscriptions grouped by *portfolio* (~10 products each) and share MLOps artefacts through a **central Azure ML Registry**. This gives ~30× headroom on every hard limit we're currently hitting, contains blast radius, and makes cost chargeback trivial.

| Metric | Today (1 sub) | Target (~34 subs) |
|---|---|---|
| Subscriptions | 1 | 3 platform + 1 shared + 30 app LZs |
| Workspaces | 300 in 1 sub | ~10 per sub |
| Batch endpoints per sub | Hitting 100 cap | <50 (5–10× headroom) |
| Compute targets per sub | Hitting 2,500 cap | <100 (25× headroom) |
| Cores per sub per VM family | At limit, blocked | ~10× headroom |
| Blast radius of misconfig | Entire estate | One portfolio-env |
| Cost allocation | Manual tag-based | Native per-sub |
| New-product onboarding | Manual ticket | Self-service via subscription vending |

---

## 2. Why we need to change — the current-state problem

### 2.1 The footprint, in numbers

- **100 products**, each product = one AI/ML use case (e.g., demand forecasting, churn prediction, anomaly detection).
- **3 environments** per product (dev / test / prod) ⇒ **300 Azure ML workspaces**.
- **14-node compute cluster per environment** ⇒ 300 clusters and **~4,200 committed cores** (even before scoring bursts).
- **Batch workloads** — no real-time scoring, so every deployment is a batch endpoint.
- **All inside one subscription, one region.**

### 2.2 The hard limits we're hitting

Azure enforces limits **per subscription, per region** — not per workspace. A workspace is a management container; it doesn't get its own quota pool. So 300 workspaces in one subscription share the same ceiling as 1 workspace in one subscription.

> **Warning — these three caps are the blockers**
>
> 1. **Endpoints per region: 100** (sum of managed online + Kubernetes online + batch endpoints). You have batch endpoints per product per env; at even 1 endpoint per workspace you're 3× over.
> 2. **Total compute limit per region: 500 default, 2,500 absolute max** (training clusters + compute instances + managed online endpoint deployments). 300 clusters alone consumes 12% of the max; add endpoint deployments and compute instances and you're at the ceiling.
> 3. **Dedicated cores per region per VM family: 24–300 default** (increasable, but still bounded). 4,200+ committed cores plus burst scoring routinely breaches this.
>
> These are *hard* limits. You can raise them on a ticket, but Microsoft capacity constraints and platform safety put absolute ceilings behind them — they are not infinitely elastic.

### 2.3 Why "just increase the quota" doesn't fix it

- Several of the caps (notably the 2,500 compute-target max) are *absolute* — Microsoft will not raise them beyond that in a single subscription.
- Every increase is a support-ticket round-trip with capacity review. It doesn't scale to 100 product teams.
- Even when you succeed, you still share one blast-radius domain: a misbehaving product in one workspace can starve others because the quota is pooled.
- Cost chargeback across 100 products inside one subscription depends on tag discipline — brittle.
- Azure's own guidance is explicit: when you approach subscription limits, the pattern is **scale out across subscriptions**, not scale up the subscription.
  > "Use subscriptions as scale units, and scale out resources and subscriptions as required" — [CAF subscription recommendations](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions#quota-and-capacity-recommendations)

---

## 3. Azure ML concepts — the building blocks explained

Before looking at quota math and the target design, it's worth making sure we all mean the same thing by each building block. This section is deliberately from-first-principles.

### 3.1 Workspace

> **What it is.** An Azure Machine Learning **workspace** is the top-level logical container for an ML project. It holds: the experiment/run history, registered models, datasets (data assets), environments, pipelines, and pointers to compute. A workspace is realized as an ARM resource (`Microsoft.MachineLearningServices/workspaces`).
>
> **What it depends on.** Every workspace creates or links to: an Azure **Key Vault**, an **Application Insights** instance, an **Azure Container Registry (ACR)**, and a default **Azure Storage account (ADLS Gen2)**.
>
> **Quota impact.** Workspaces themselves have *no hard per-subscription cap* — but everything inside them (compute, endpoints, cores) counts against the subscription pool. So a workspace is a logical unit, not a quota boundary.

**Rule of thumb we use:** one workspace per (product, environment). No sharing workspaces across products.

### 3.2 Compute cluster (a.k.a. `AmlCompute`)

> **What it is.** A managed, auto-scalable pool of VMs that Azure ML uses to run training jobs and batch scoring jobs. You specify the VM SKU (e.g. `Standard_DS3_v2`), `min_nodes`, and `max_nodes`. Azure handles provisioning, patching, scale-up when jobs arrive, and scale-down when idle.
>
> **How it's used today.** Each of our 300 workspaces has a cluster with `min_nodes=14`, `max_nodes=14` — permanently provisioned. That means 14 VMs × 300 clusters × ~8 cores/VM ≈ 33,000+ cores permanently allocated across the estate. This is both a cost and a quota problem.
>
> **How it should be used.** For batch workloads (ours), the correct pattern is `min_nodes=0, max_nodes=14`. Jobs submit, cluster scales up in ~5 minutes, jobs run, cluster scales to zero. You pay only for actual job time, and cores aren't permanently reserved.

**Quota it consumes:**
- **1 compute target** (counts toward the 2,500 total-compute ceiling) — whether `min_nodes=0` or 14.
- **Cores while nodes are live** (counts toward per-VM-family core quota) — with min=0, this is only during jobs.

### 3.3 Compute instance

> **What it is.** A single-VM development workstation pre-loaded with Jupyter, VS Code server, and the AML SDK — effectively a "cloud laptop" for a data scientist.
>
> **Quota impact.** Each compute instance counts as **1 compute target** toward the 2,500 cap. With 100 data scientists × 1 compute instance each = 100 targets, just on the dev side. This is often the silent contributor to compute-target exhaustion.

### 3.4 Batch endpoint

> **What it is.** A stable URL/resource that accepts a batch-scoring request (e.g. "score this 10GB file") and hands it off to one or more **batch deployments**. The endpoint is the *front door*; it is the thing with a name, an auth boundary, and a traffic-splitting rule.
>
> **Why it exists separately from the deployment.** You can version your model (deploy v2 alongside v1) under the same endpoint and flip traffic 0%/100% → 50%/50% → 100%/0% without changing the URL that downstream pipelines call. It decouples consumers from deployments.
>
> **Quota impact.** Every batch endpoint counts toward the **100 endpoints per subscription per region** cap (that cap is the sum of managed online + Kubernetes online + batch endpoints — they all compete for the same 100).

### 3.5 Batch deployment

> **What it is.** A specific *version* of a model running behind a batch endpoint, bound to a compute cluster. When the endpoint receives a job, the deployment's compute cluster runs the scoring code. You can have multiple deployments behind one endpoint for A/B or canary rollouts.
>
> **Quota impact.** Counts toward the **500 deployments per subscription per region** cap (again, summed across online + batch + Kubernetes).

**Mental model:**
```
Batch endpoint (the URL)
  ├── Batch deployment v1  ────►  Compute cluster A
  └── Batch deployment v2  ────►  Compute cluster B (or same as A)
```

### 3.6 Managed online endpoint

> **What it is.** Real-time (synchronous, sub-second) scoring endpoint. Not used by us today (pure batch estate), but still worth knowing: the **same 100-endpoint cap** applies, so if online scoring shows up later, it competes with batch for that cap.

### 3.7 Model registry — workspace registry vs. Azure ML Registry

There are two very different things both called "registry", and the distinction is central to our multi-sub design.

> **Workspace model registry.** Each workspace has a built-in registry for models, components, and environments. Scope: that one workspace. This is what most teams use by default.
>
> **Azure ML Registry (the org-level one).** A separate ARM resource (`Microsoft.MachineLearningServices/registries`) that lives *outside* any one workspace and is intended to be **shared by many workspaces, across subscriptions**. Models, components, and environments registered here can be pulled into any workspace the registry is shared with, preserving lineage.
>
> We need the org-level registry to do MLOps across subscriptions — without it, promoting a model from dev-in-sub-A to prod-in-sub-B loses lineage.

### 3.8 Environment, ACR, Key Vault, ADLS — the supporting cast

| Component | Purpose | Where it lives |
|---|---|---|
| **Environment** (AML asset) | The docker image + Python/conda spec used to run a job. Versioned inside a workspace or registry. | Workspace (default) or Registry (shared) |
| **Azure Container Registry (ACR)** | Stores the built Docker images for environments. Every workspace creates/attaches to one. | Resource group of the workspace |
| **Key Vault** | Stores secrets and keys referenced by the workspace (e.g. storage keys, service principal secrets). | Resource group of the workspace |
| **ADLS Gen2 / Storage Account** | Workspace default storage: run outputs, logs, model blobs, artefact store. Also usually the source of training/scoring data. | Resource group of the workspace (default) or central data landing zone |
| **Application Insights** | Workspace telemetry and endpoint invocation logs. | Resource group of the workspace |

---

## 4. Quota math — how it all adds up to the ceiling

This section shows, line by line, where our 1-sub estate is today and why a ~30-sub estate clears the cliff.

### 4.1 The three governing limits (single region)

| Limit | Default | Absolute max | Notes |
|---|---|---|---|
| Endpoints per subscription per region (sum of managed online + K8s online + batch) | 100 | Increasable on ticket, bounded | Hard cap for the estate |
| Deployments per subscription per region (sum of all types) | 500 | Increasable on ticket, bounded | |
| Total compute per subscription per region (training clusters + compute instances + managed online endpoint deployments) | 500 | **2,500 (absolute max)** | Microsoft will not raise above 2,500 in one sub |
| Cores per VM family per subscription per region | 24–300 | Increasable on ticket | Per-family, not total |

> **Important**: these limits are **regional**. They reset per region. Multi-region is a legitimate relief valve — but it doesn't fix the core problem, it just delays it.

### 4.2 Concrete per-sub budget in the current state

Assume a conservative footprint per product per environment:

| Thing | Count per product per env | 100 products × 3 envs |
|---|---|---|
| Workspaces | 1 | 300 |
| Compute clusters | 1 (training), sometimes +1 for batch scoring | 300–600 compute targets |
| Compute instances (per data scientist) | ~1–3 across the product team | 100–300 |
| Batch endpoints | 1–3 (one per scoring use-case) | 300–900 |
| Batch deployments | 2–3 per endpoint (current + candidate) | 600–2,700 |
| Cores permanently reserved (14 nodes × 8 cores) | 112 | 33,600 |

Against the limits:

| Limit | Budget | Current demand | Verdict |
|---|---|---|---|
| Endpoints (cap 100 per sub/region) | 100 | 300–900 | **3–9× over** |
| Compute targets (cap 2,500 max) | 2,500 | ~400–900 | Tight, hitting in practice |
| Deployments (cap 500) | 500 | 600–2,700 | **Over** |
| Cores per VM family | ~300 on default | 33,600 reserved alone | **Massively over** |

This is why we're blocked. It's not a quota-increase problem; the demand structurally doesn't fit in one subscription.

### 4.3 Quota math in the target state (~30 app LZ subs)

With 10 products grouped into 1 portfolio and 1 subscription per portfolio per environment:

| Thing | Per portfolio-env sub | Cap | Headroom |
|---|---|---|---|
| Workspaces | 10 | no hard cap | n/a |
| Compute clusters | 10–20 | 2,500 | 125× |
| Compute instances | 10–30 | 2,500 | 80× |
| Batch endpoints | 10–30 | 100 | 3–10× |
| Batch deployments | 20–90 | 500 | 5–25× |
| Cores (autoscaled, min=0) | ~500 during bursts | per-family ~300–500 default, increasable | comfortable |

Every dimension has 5×+ headroom. If a single portfolio grows past its sub's budget, you vend another sub for it — no redesign.

---

## 5. Azure Landing Zones in 5 minutes

Before we describe the target, a short primer on the CAF vocabulary we're adopting.

### 5.1 Management groups

> A **management group** is a container for subscriptions. You assign Azure Policy, RBAC, and cost budgets at an MG; all subs under it inherit them. MGs form a tree under the tenant root.

Why it matters: instead of configuring 30 subscriptions individually for "no public network on AML workspaces", you set one policy at the `Corp` MG and every sub below inherits it.

### 5.2 Platform landing zone vs. application landing zone

> **Platform landing zone.** A small set of central subscriptions owned by the platform team that provides shared services: identity, networking (hub VNet + firewall + DNS), management (Log Analytics, monitoring, Defender for Cloud).
>
> **Application landing zone.** A subscription (or small group of subs) owned by a workload team. It hosts one application or a coherent group of applications. It is peered to the platform's hub and inherits platform policy.

In our design, each portfolio-env sub is an application landing zone. The three platform subs (Identity, Management, Connectivity) plus a Shared AI Services sub make up the platform layer.

### 5.3 Subscription vending

> **Subscription vending** is an automated, repeatable process to create a fully-configured subscription in response to a request. The output is a subscription that is: placed in the correct MG, peered to the hub, policy-assigned, budget-alerted, tagged, RBAC-seeded, and (for us) pre-provisioned with a baseline AML workspace and managed VNet.

This is how we get from "provisioning a new portfolio takes 3 weeks of tickets" to "PR merged, sub ready in 30 minutes". Microsoft provides reference modules:

- Bicep: [AVM `ptn/lz/sub-vending`](https://github.com/Azure/bicep-registry-modules/tree/main/avm/ptn/lz/sub-vending)
- Terraform: [Azure/lz-vending/azurerm](https://registry.terraform.io/modules/Azure/lz-vending/azurerm/latest)

---

## 6. Target architecture

### 6.1 Subscription layout (single region)

| Type | Count | Purpose |
|---|---|---|
| **Identity** (platform) | 1 | Microsoft Entra ID, Entra PIM, RBAC source of truth |
| **Management** (platform) | 1 | Central Log Analytics workspace, Azure Monitor, Defender for Cloud, Automation |
| **Connectivity** (platform) | 1 | Hub VNet, Azure Firewall Premium, Private DNS zones, Bastion |
| **Shared AI Services** | 1 | **Central Azure ML Registry**, Microsoft Purview, Central ACR (base images), optional feature store |
| **Application LZ — Portfolio X Dev** | 10 | ~10 workspaces/sub, experimentation + training |
| **Application LZ — Portfolio X Test** | 10 | Integration / pre-prod validation |
| **Application LZ — Portfolio X Prod** | 10 | Production batch scoring |
| **Sandbox** (optional) | 1–2 | Data-science throwaway experimentation, not in promotion path |
| **Total** | **~34** | |

### 6.2 How the 100 products are grouped into portfolios

A *portfolio* is a group of ~10 products that share at least one of:

- **Business domain** (all credit-risk products, all supply-chain products, etc.)
- **Data domain** (all products that consume the customer-master data)
- **Tenant / BU** (all products owned by the same business unit)
- **Compliance class** (all PII-heavy products in one group, non-PII in another)

> **Tip**: pick the axis most stable over a 3-year horizon. Business domain usually wins; it rarely reshuffles. Avoid axes tied to team org charts — they re-org.

Two exceptions to the "10 per portfolio" rule:

1. **Elevated-criticality or regulated products** get their own sub per env (e.g., if one product handles card-holder data and the other 9 don't, isolate it).
2. **Noisy-neighbour products** — any product whose burst profile alone would exhaust a shared sub's quota — get their own sub.

### 6.3 Cross-subscription MLOps via Azure ML Registry

This is the single most important design decision after the subscription split. Without it, splitting subs breaks MLOps lineage.

```
Train in Portfolio1-Dev sub:
   az ml job create ...
        ↓ (registers model version)
Central Azure ML Registry (Shared AI Services sub):
   org-registry / model=churn-predictor / v=42
        ↓ (CI pipeline pulls from registry)
Deploy to Portfolio1-Test sub:
   az ml batch-deployment create --model azureml://registries/org-registry/models/churn-predictor/versions/42
        ↓ (manual approval gate)
Deploy to Portfolio1-Prod sub:
   same command, different workspace
```

What the registry preserves:
- Lineage back to the Dev training run (job id, git commit, dataset version, environment).
- The exact environment (image + conda) used for training — no "works on my workspace" drift.
- Components (pipeline steps) can be published once in dev and re-used in test/prod as-is.

### 6.4 Networking

Hub-and-spoke topology applies at the subscription layer. Every application landing zone sub gets a spoke VNet peered to the central hub in the Connectivity sub. Five networking subsystems underpin this, each with its own limits.

#### 6.4.1 Core topology principles

- **Hub-and-spoke** is the canonical CAF topology. Every app LZ sub has a spoke VNet peered to the central hub.
- **Private endpoints** on every AML workspace; public network access disabled by policy.
- **Managed VNet isolation** on each workspace ([managed VNet docs](https://learn.microsoft.com/azure/machine-learning/how-to-managed-network)) — simplest option, AML auto-creates private endpoints inside the managed VNet for outbound service access. Recommended over BYO-VNet for all batch workloads.
- **Private DNS zones** centralized in the Connectivity sub; spoke VNets link to them (auto-linked by the vending module).
- **Egress** via Azure Firewall Premium in the hub, for inspection and FQDN allow-listing of AML service endpoints.

#### 6.4.2 Networking limits — what we track and why

| Networking limit | Azure limit | At 30 spokes (100 products) | At 90 spokes (300 products) | Notes |
|---|---|---|---|---|
| VNet peerings per VNet | 500 default, **1,000 max** | 30 | 90 | Primary scale limit. Switch to Azure Virtual WAN at ~500 spokes. |
| Private DNS zone VNet links | **1,000 per zone** | ~30/zone | ~90/zone | 6 zones needed per AML workspace. 90 spokes × 6 = 540 total links across zones — fine. |
| Private endpoints per VNet | **1,000** | ~60–80 per spoke | ~60–80 per spoke | Per-spoke count is constant regardless of total spoke count. Never a problem. |
| NSG rules per NSG | 1,000 default, **4,096 max** | ~20–30 rules | ~20–30 rules per spoke | Hub NSG grows slightly but hub rules are generic. Spoke NSGs are stamped from a template. |
| Routes per route table (UDR) | **400** | ~5–10 | ~5–10 | Force-tunnel to Firewall uses a single default route (0.0.0.0/0) + a few service-tag routes. |
| Azure Firewall FQDN rules | **10,000 per policy** | ~15 rules using FQDN tags | ~15–20 rules | AML FQDN tag covers the service; one internal pip proxy rule covers packages. |
| Subnets per VNet | **3,000** | 2 per spoke | 2 per spoke | Non-issue. |
| IP address space | No hard cap; planning required | Requires /22 per spoke | Requires a /8 range reserved upfront | **Must be planned before first spoke is vended.** See IP plan below. |

#### 6.4.3 IP address plan

IP exhaustion and address overlap are the most common operational failures in hub-and-spoke at scale. Every spoke must have a non-overlapping CIDR block, allocated from a central IPAM tool at vending time.

```
10.0.0.0/8  ← entire enterprise Azure range
│
├── 10.0.0.0/16   ← Hub VNet (Connectivity Sub)
│    ├── 10.0.0.0/24   GatewaySubnet  (ExpressRoute / VPN GW — /27 min, /24 gives headroom)
│    ├── 10.0.1.0/24   AzureFirewallSubnet  (min /26; /24 recommended)
│    ├── 10.0.2.0/24   AzureBastionSubnet  (min /26)
│    └── 10.0.3.0/24   Management / Jumpbox
│
├── 10.1.0.0/16   ← Shared AI Services Sub
│    ├── 10.1.0.0/24   private-endpoints subnet
│    └── 10.1.1.0/24   reserved
│
└── 10.100.0.0/10  ← Application Landing Zones
     (4 million IPs → 1,024 × /22 spokes; well beyond any realistic scale)
     ├── Portfolio1-Dev   : 10.100.0.0/22    (1,022 usable IPs)
     ├── Portfolio1-Test  : 10.100.4.0/22
     ├── Portfolio1-Prod  : 10.100.8.0/22
     ├── Portfolio2-Dev   : 10.100.12.0/22
     ├── Portfolio2-Test  : 10.100.16.0/22
     ├── Portfolio2-Prod  : 10.100.20.0/22
     └── ... each portfolio occupies a /20 block (3 × /22)
```

**Why `/22` per spoke?** With 10 workspaces per portfolio:

| Resource | IPs needed |
|---|---|
| Private endpoints (6 per workspace × 10 workspaces) | ~60 IPs |
| AML compute nodes (14 per cluster × 10 clusters) | ~140 IPs |
| AML Managed VNet internal addresses | ~200 IPs buffer |
| DNS resolver, bastion, other infra | ~20 IPs |
| **Total active** | **~420 IPs** |
| `/22` capacity | 1,022 IPs |
| **Headroom** | **~58% — doubles product density before needing a /21** |

> **Tooling**: deploy [Azure IPAM](https://azure.github.io/ipam/) into the Management sub. The subscription vending module calls the IPAM API to claim the next free `/22` block automatically; no manual spreadsheet required.

#### 6.4.4 Private DNS zones required for AML

Six zones must exist in the Connectivity sub. The vending module links each new spoke VNet to all six at creation time.

| Private DNS zone | Used for |
|---|---|
| `privatelink.api.azureml.ms` | AML workspace API and Studio |
| `privatelink.notebooks.azure.net` | AML Notebooks |
| `privatelink.blob.core.windows.net` | Default storage (Blob) |
| `privatelink.file.core.windows.net` | Default storage (File) |
| `privatelink.vaultcore.azure.net` | Key Vault |
| `privatelink.azurecr.io` | Container Registry |

**Failure mode to avoid**: if the vending module runs but DNS zone linking fails (a common race-condition bug in Bicep/Terraform if the zone link is not declared as an explicit dependency), workspaces appear healthy in the Portal but training jobs fail with opaque DNS errors. Add a post-deploy smoke test that resolves all six zone FQDNs from a VM in the spoke before marking a vend as successful.

#### 6.4.5 Azure Firewall rules for AML

Use **FQDN tags** where available — they keep rule count low and Microsoft updates them as the service changes its endpoints.

| What | FQDN tag or explicit FQDN | Direction |
|---|---|---|
| AML workspace + compute | `AzureMachineLearning` (built-in tag) | Outbound |
| Azure Monitor / App Insights | `AzureMonitor` (built-in tag) | Outbound |
| Microsoft Container Registry (base images) | `MicrosoftContainerRegistry` (built-in tag) | Outbound |
| OS patches (Ubuntu/RHEL) | `packages.microsoft.com`, `archive.ubuntu.com` | Outbound |
| Python packages (prod: block and route to internal proxy) | Internal Artifactory / Azure Artifacts FQDN | Outbound |
| Azure Storage (cross-sub data) | Service tag `Storage.WestEurope` + FQDN on private endpoint | Mixed |

**Recommendation for production**: mandate an **internal pip/conda proxy** (Azure Artifacts or self-hosted Artifactory/Nexus). All package traffic routes to the internal proxy; direct access to `pypi.org` / `conda.anaconda.org` is blocked. This eliminates a supply-chain risk, speeds up cluster startup (packages cached), and removes the need for public internet rules in prod at the cost of one extra infrastructure component.

#### 6.4.6 AML Managed VNet vs. BYO-VNet

| Mode | How it works | Operational burden | Recommended for |
|---|---|---|---|
| **Managed VNet** ✅ | AML manages a per-workspace VNet. You declare outbound rules; AML creates private endpoints inside it automatically. The spoke VNet only carries the workspace ARM PE + supporting service PEs. | Low — no subnet or NSG management | All batch workloads in this estate |
| **BYO-VNet** | You create subnets, NSGs, UDRs in the spoke. AML compute runs in those subnets. Full control over routing. | High — you own every NSG rule, UDR, and PE | Only if a workspace must co-locate on the same VNet as a resource that can't use private endpoints (rare) |

With Managed VNet, the spoke `/22` only needs two subnets: `private-endpoints` (for the workspace's ARM-level PEs) and nothing else — compute runs inside AML's managed VNet, not the spoke. This shrinks spoke subnet planning considerably.

> **Operations note**: when a Managed VNet workspace is first provisioned or first runs a job, AML spins up the managed VNet asynchronously. The first job on a cold workspace can take 5–10 extra minutes on first use. This is a one-time cost per workspace per lifecycle (not per job).

### 6.5 Identity & RBAC

RBAC seeded per portfolio/env via Microsoft Entra groups:

| Group | Scope | Role(s) |
|---|---|---|
| `ml-<portfolio>-<env>-reader` | sub | Reader + AzureML Data Scientist (read) |
| `ml-<portfolio>-<env>-contributor` | sub | AzureML Data Scientist (write), Contributor on RG |
| `ml-<portfolio>-<env>-approver` | sub | Approves promotion gates, owns the endpoint |
| `ml-platform-admins` | mg (Corp) | Owner of the landing-zone primitives |

Microsoft Entra PIM gates elevated roles (Contributor/Owner) to time-boxed activations.

### 6.6 Observability

All workspaces, compute, and endpoints send diagnostic logs to the central Log Analytics workspace in the Management sub (configured via Azure Policy `Deploy-Diagnostic-Settings`). A single workbook shows:

- Per-sub endpoint count vs. 100-cap
- Per-sub compute-target count vs. 2,500-cap
- Per-VM-family core consumption vs. quota
- Per-workspace active cores (staleness detection)
- Per-endpoint invocation count, error rate, latency p50/p95/p99

Alert rules fire at 70% of any limit so the platform team can vend another sub or request an increase *before* developers hit the wall.

### 6.7 Scaling beyond 100 products — does this design hold at 300?

Yes — and by design. The single most important property of this architecture is that it is **linear in the number of portfolios**. Everything inside a subscription (workspace count, compute-target count, endpoint count, core usage) stays the same as the estate grows; you simply vend more subscriptions. That is the Microsoft-recommended "subscriptions as scale units" pattern ([CAF quota and capacity recommendations](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions#quota-and-capacity-recommendations)).

#### 6.7.1 What the numbers look like

| Products | Portfolio density | Portfolios | App LZ subs (×3 envs) | Platform + shared subs | **Total subs** |
|---|---|---|---|---|---|
| 100 | 10 | 10 | 30 | 4 | **~34** |
| 200 | 10 | 20 | 60 | 4 | ~64 |
| 200 | 15 | ~14 | 42 | 4 | ~46 |
| **300** | **10** | **30** | **90** | **4** | **~94** |
| **300** | **15** | **20** | **60** | **4** | **~64** |
| **300** | **20** | **15** | **45** | **4** | **~49** |
| 500 | 20 | 25 | 75 | 4 | ~79 |

At every row, the per-sub workload is unchanged — ~10–20 workspaces, ~30–50 compute targets, ~20–50 endpoints. Nothing inside a sub gets closer to any AML limit as we grow; vending simply horizontally scales the platform.

#### 6.7.2 Azure platform ceilings we don't approach

Even at 300 products we sit far inside every tenant-level bound:

| Azure limit | Default | Our usage at 300 products | Headroom |
|---|---|---|---|
| Subscriptions per tenant | 5,000 | ~94 | ~50× |
| Management groups per tenant | 10,000 | ~8 | 1,000× |
| Policy assignments per scope | 200 | ~15 | ~13× |
| Role assignments per sub | 2,000 | ~50 | ~40× |

The only platform limit worth modelling as a first-class capacity plan is the **hub VNet peering count** (default 500, max 1,000). At 90 spokes we're under even the default.

#### 6.7.3 Five pinch points to monitor as the estate grows

None of these is a blocker. Each has a clear threshold and a targeted tweak.

1. **Hub VNet peerings.** Default 500, max 1,000 per VNet. At 90 spokes we're comfortable. At 500+ spokes (would require ~600+ products at current density) switch to **Azure Virtual WAN**. vWAN is Microsoft's recommended pattern for very large enterprise hub topologies and scales horizontally across multiple hubs.
2. **Central Azure ML Registry.** No hard item limit, but RBAC granularity gets painful past ~50 portfolios — one registry with 50+ portfolio groups attached becomes hard to reason about. Lever: **split the single central registry into per-BU registries** (`registry-retail`, `registry-finance`, `registry-supplychain`) still vended from the Shared AI Services sub. Cross-BU model reuse becomes a two-registry pull, which is rare and acceptable.
3. **Central Log Analytics workspace.** One LAW handles hundreds of GB/day comfortably. Past ~1 TB/day ingestion (plausible at 300 products with verbose AML diagnostic logs) split into **per-BU LAWs** by replicating the Management-sub pattern inside each BU's MG, with a higher-level LAW for cross-BU reporting.
4. **Platform team capacity.** Operational overhead is linear in sub count, but vending + MG-level policy inheritance keeps the per-sub cost small. Target ratio at steady state: **~1 FTE platform engineer per 25 application LZ subs**. Below that you backlog on vending; above, you're overstaffed.
5. **Cost Management query scope.** Cost Management queries are bounded per scope. Past ~100 subs, avoid tenant-wide scans in live dashboards — do **per-portfolio or per-BU rollups** and export to ADLS for long-range analytics.

#### 6.7.4 Three levers to flatten growth if sub sprawl becomes a concern

- **Raise portfolio density** from 10 → 15 → 20 products/sub. Still leaves 2–3× headroom on per-sub limits. Sub count grows 2× slower. Trade-off: larger in-sub blast radius. Reasonable from ~150 products on.
- **Collapse Dev + Test into one sub per portfolio** once CI/CD is trusted; keep Prod isolated. Drops 3 subs/portfolio to 2 — **~33% fewer subs** overall. Trade-off: dev-test quota isolation reduced.
- **Promote large BUs to their own sub-MG** once a BU has 3+ portfolios. The BU gains policy autonomy without breaking platform governance and can host its own registry and LAW. Reasonable from ~50 portfolios.

#### 6.7.5 When we'd redesign instead of scale

The design holds cleanly through **~500 products / ~80 portfolios**. Beyond that, consider:

- **Multi-region active** to double per-sub limits naturally (each region has its own 100-endpoint / 2,500-compute / core budget).
- **Azure Virtual WAN** instead of classic hub-and-spoke (past ~500 spokes, or for multi-hub topologies).
- **Data mesh pattern** — per-BU data landing zones feeding per-BU AI landing zones. Appropriate once the org has formal data-domain ownership.

> **The take-home.** Scaling from 100 → 300 products is a vending exercise, not a redesign. Everything in §1–§6 still applies verbatim. The only decisions at 300 are (a) pick a portfolio density, (b) optionally split the central registry per BU, and (c) start planning vWAN when you cross ~500 spokes.

---

## 7. Component deep dive — inside an application landing zone

Each app LZ sub (e.g., `Portfolio1-Prod`) is provisioned identically from a vending template:

```
Subscription: Portfolio1-Prod
  ├── Resource Group: platform
  │    ├── Spoke VNet
  │    │    ├── Subnet: aml-compute       (AML managed VNet uses this)
  │    │    └── Subnet: private-endpoints (all PEs land here)
  │    └── Private DNS zone links (to central zones)
  │
  ├── Resource Group: product-a-prod
  │    ├── AML Workspace: ws-porta-prod
  │    │    ├── Managed VNet: enabled
  │    │    ├── Public access: disabled
  │    │    └── User-assigned MI: ws-porta-prod-mi
  │    ├── Key Vault: kv-porta-prod
  │    ├── Storage: stporta-prod (ADLS Gen2)
  │    ├── ACR: acrportaprod
  │    ├── App Insights: ai-porta-prod
  │    ├── Compute Cluster: cluster-batch (min=0, max=14)
  │    └── Batch Endpoint: porta-score
  │         └── Batch Deployment: porta-score-v42 → cluster-batch
  │
  ├── Resource Group: product-b-prod
  │    ├── ... (same pattern)
  │
  └── Resource Group: shared-portfolio1
       └── (optional) shared compute / shared data store if portfolio products co-use data
```

### Why one workspace per product per environment?

- **Separation of concerns.** Each product's registered models, runs, environments, and datasets live in their own audit boundary.
- **Cost.** Workspace diag logs, storage, and Key Vault are cheap; collocating products into one workspace saves pennies and costs clarity.
- **Blast radius.** Deleting a workspace's Key Vault by accident affects only one product.

### Why a separate compute cluster per workspace?

- AML compute clusters are scoped to a workspace — you don't share clusters across workspaces. With `min_nodes=0` the cost of having N of them is ~0 when idle.
- Workload affinity: different products need different VM SKUs (GPU vs. memory-optimized vs. general). Per-workspace clusters let each product pick its own SKU.

### Why a central ACR for base images *and* a per-workspace ACR?

- The **central ACR** (Shared AI Services sub) holds *base* images — Python + common libs + org-approved security patches. Rebuilt weekly, scanned, signed.
- Each workspace's **own ACR** holds the product-specific layered images built on top of the base. Built per-environment-change, scoped to that workspace's RBAC.
- This is a classic upstream/downstream split: bases are shared, derivatives are isolated.

---

## 8. Migration playbook — single subscription to multi-subscription

> **Principle**: parallel, not rip-and-replace. Stand up the new landing zone alongside the old subscription; migrate product-by-product; never have a product "half-moved".

### 8.1 Phases

```mermaid
gantt
  title Single-sub to multi-sub migration (indicative, single region)
  dateFormat YYYY-MM-DD
  section Foundation
  Stand up ALZ (MGs, platform subs, policy) : f1, 2026-05-01, 21d
  Deploy Shared AI Services + central registry : f2, after f1, 10d
  Build subscription vending module : f3, after f1, 14d
  section Pilot
  Define portfolios (group 100 products) : p1, after f2, 7d
  Vend Portfolio1 (3 subs) : p2, after p1, 3d
  Migrate 5 pilot products into Portfolio1 : p3, after p2, 21d
  Validate cross-sub MLOps promotion : p4, after p3, 7d
  section Rollout
  Portfolio2-3 migration : r1, after p4, 30d
  Portfolio4-6 migration : r2, after r1, 30d
  Portfolio7-10 migration : r3, after r2, 30d
  section Decom
  Decommission old subscription : d1, after r3, 14d
```

### 8.2 Phase 0 — Foundation (weeks 1–5)

| Step | Owner | Output |
|---|---|---|
| 0.1 Define MG hierarchy (Tenant → Platform / Landing Zones / Sandbox / Decommissioned) | Cloud platform | MG hierarchy IaC |
| 0.2 Create Identity, Management, Connectivity subs | Cloud platform | 3 platform subs, hub VNet, firewall, Log Analytics |
| 0.3 Assign policy set at Corp MG | Cloud platform | 10+ AML policies enforced by default |
| 0.4 Build subscription vending module | Cloud platform | Bicep/Terraform module deploys a new app LZ in <30 min |
| 0.5 Create Shared AI Services sub + central Azure ML Registry | Cloud platform + MLOps | `org-registry` resource deployed |

### 8.3 Phase 1 — Portfolio definition (week 6)

1. List all 100 products with: business domain, data sensitivity, owner BU, criticality, current burst profile (endpoints, cores, jobs/day).
2. Group into 10 portfolios of ~10 products on your chosen axis (see [§6.2](#62-how-the-100-products-are-grouped-into-portfolios)).
3. Identify exceptions — products that need their own sub.
4. Publish the portfolio map and review with product owners.

### 8.4 Phase 2 — Pilot (weeks 7–10)

Pick one portfolio with 5–10 low-criticality products. This is the pilot.

Vend three subs: `Portfolio1-Dev`, `Portfolio1-Test`, `Portfolio1-Prod`. The vending module should produce:

- Spoke VNet peered to hub
- Private DNS zone links
- Baseline AML workspace (managed VNet, public access off, diag to central LAW, user-assigned MI)
- Policy assignments inherited from MG
- RBAC groups seeded
- Tags applied (`portfolio`, `env`, `cost-center`)

### 8.5 Per-product migration runbook

For each product moving from the old single sub to its new portfolio sub:

```text
Pre-flight
  1. Freeze model training in the old workspace (no new runs).
  2. Snapshot the list of assets in the old workspace:
     - registered models (name + versions)
     - registered environments
     - registered components
     - data assets (pointers only; actual data stays in the data landing zone)
     - pipeline / job definitions (usually in git already)

Rehydrate via the central registry (not copy-paste)
  3. For each model version worth keeping:
       az ml model create --name <m> --version <v> --path <old-artifact-uri>
                          --registry-name org-registry
     This uploads the model artefact to the central registry, preserving lineage.
  4. For each environment worth keeping:
       az ml environment create --name <e> --version <v> --build-context <...>
                                --registry-name org-registry
  5. Optionally publish components likewise.

Deploy into the new workspace
  6. In the new portfolio-env workspace:
       az ml batch-endpoint create --name <product>-score
       az ml batch-deployment create --endpoint-name <product>-score
                                     --model azureml://registries/org-registry/models/<m>/versions/<v>
                                     --compute cluster-batch
                                     --file deployment.yml
  7. Redirect upstream data pipelines (Data Factory / Databricks jobs / ADF triggers) to invoke the new endpoint URL.

Cutover
  8. Run the new endpoint in parallel with the old one for 1–2 scoring cycles. Compare outputs.
  9. When confident, stop the old endpoint, then delete it, then delete the old workspace and its RG.
  10. Remove the product's tags from the old sub's cost reports.

Do NOT
  - Don't "Move-AzResource" a workspace across subscriptions. Workspaces technically support a move, but the dependent ACR, App Insights, Key Vault, Storage, compute targets, and private endpoints almost never move cleanly. Re-provision is safer.
  - Don't migrate compute instances. Data scientists re-create their instance in the new workspace (it takes ~3 minutes); anything valuable was in git or ADLS anyway.
  - Don't share workspaces across portfolios — one workspace per product, always.
```

### 8.6 Phase 3 — Rollout (weeks 11–22)

Three portfolios per wave, each wave ~4 weeks. Each wave:

1. Vend the portfolio's 3 subs (`Dev`, `Test`, `Prod`).
2. Migrate products in order of *lowest* criticality first within the portfolio.
3. Validate 2 batch scoring cycles in parallel before decommissioning old.

Monitor the old sub's quota as products leave — every migration frees up endpoints, compute targets, and cores, which relieves pressure on products still stuck there.

### 8.7 Phase 4 — Decommission (2 weeks after last migration)

1. Verify the old sub has zero AML workspaces, endpoints, and compute targets.
2. Reassign the old sub to the `Decommissioned` MG.
3. Strip it of Reader/Contributor roles except for a single audit group.
4. Keep it for 90 days for cost reconciliation, then cancel.

### 8.8 Dos and don'ts

> **Do**
> - Migrate one portfolio at a time. Never parallelize multiple portfolios in the same wave during the first two waves.
> - Keep the central registry as the only cross-sub surface for models, environments, and components. If you find yourself copying binaries across subs outside the registry, stop.
> - Automate the vending module ruthlessly. Every manual step during rollout of 30 subs will bite you.
> - Monitor the old sub's quota daily during rollout. It should trend downward.

> **Don't**
> - Don't try to re-use VM cores between old and new subs. Request a fresh core-quota budget per new sub up front.
> - Don't skip the pilot. The first portfolio catches all the registry, DNS, firewall-rule, and RBAC gotchas that would otherwise hit production migrations.
> - Don't decommission the old sub until 100% of products are out *and* have run at least one full scoring cycle in the new sub.

---

## 9. Operational guardrails (day-2)

### 9.1 Policy set at the Corp MG

The following are built-in Azure Policy definitions; assign them as an initiative at the Corp MG so every app LZ sub inherits them:

| Policy | Effect |
|---|---|
| `Azure Machine Learning workspaces should disable public network access` | Deny |
| `Azure Machine Learning compute instances should have idle shutdown` | Deny |
| `Azure Machine Learning computes should be in a virtual network` | Audit/Deny |
| `Azure Machine Learning workspaces should use private link` | Deny |
| `Azure Machine Learning workspaces should use user-assigned managed identity` | Audit |
| `Resource logs in Azure Machine Learning workspaces should be enabled` | DeployIfNotExists |
| `Inherit tags from subscription` | Modify |

### 9.2 Quota watch workbook

A single Azure Monitor workbook that, for every app LZ sub, shows:

- Endpoint count vs. 100-cap (red at 70+)
- Compute-target count vs. 2,500-cap (red at 1,750+)
- Active cores per VM family vs. per-sub quota
- Trend over 30 days per metric

### 9.3 Cost chargeback

- Tag policy enforces `product`, `portfolio`, `env`, `cost-center` on every RG. The subscription itself carries `portfolio` and `env` tags.
- Each portfolio gets a Cost Management budget at the sub scope; 80%/100%/120% alerts to `ml-<portfolio>-owner` distribution list.
- Monthly rollup: sub cost → portfolio → BU, pushed to the CFO chargeback system via a daily export to a central ADLS account.

### 9.4 Workspace staleness

Workspaces rot. A workspace that hasn't had active cores in 90 days should be flagged:

- Built-in metric `count of active cores` → alert at 0 for 90 consecutive days.
- Product owner notified; workspace archived (RG deleted, metadata retained in registry).

---

## 10. FAQ

> **Q: Why not just move to a second region for more quota?**
> A: It works as a *pressure-relief valve* for hot subs, but it doesn't scale — multi-region has its own cost (data egress, duplicate infra, DR complexity) and it doesn't address blast radius or cost attribution. Use multi-region only when a specific sub actually needs 2× its single-region cap.

> **Q: Can we keep everything in one subscription and just raise limits?**
> A: No. The 2,500 compute-target cap is an absolute platform maximum. Several caps are bounded even with support tickets. And one misbehaving product can still starve others.

> **Q: Do we need a separate subscription per product?**
> A: No. At 100 products, per-product subs = 300 subs = massive ops overhead for no real benefit. Portfolios (~10 per sub) give you 5–10× headroom with 1/10th the ops surface. Only isolate individual products when they have distinct compliance, sovereignty, or noisy-neighbour requirements.

> **Q: Why a central Azure ML Registry? Can't I just use each workspace's own registry?**
> A: Workspace registries are scoped to one workspace. Promoting a model from dev-in-sub-A to prod-in-sub-B requires a cross-workspace artefact store that preserves lineage. The org-level AML Registry is the only Microsoft-supported way to do that.

> **Q: What about real-time (managed online) endpoints?**
> A: Same 100-endpoint cap applies — they compete with batch for that cap. Our current estate is pure batch, but if online scoring arrives, factor it into the portfolio sizing (keep a ~20% headroom per sub).

> **Q: Can we share a compute cluster across workspaces?**
> A: Not with AmlCompute (it's workspace-scoped). You can attach an AKS cluster to multiple workspaces via Azure ML Kubernetes compute — but that shifts the operational model significantly. Stick with per-workspace AmlCompute (min=0) for batch; the cost of idle clusters is ~0.

> **Q: What happens to historical experiment data when we migrate?**
> A: It stays in the old workspace's storage. You can export key run metadata before decommissioning (AML SDK supports dumping runs/metrics to JSON). In practice, most teams archive it to blob storage and move on; only a handful of "golden" runs need to be re-registered in the new workspace.

> **Q: Does moving to CAF ALZ delay us?**
> A: The foundation takes ~5 weeks upfront, but it parallelizes with portfolio definition. The ALZ foundation is a one-time cost that pays for itself after the 2nd portfolio migration — every new sub after that is a 30-minute vending job rather than a 3-week ticket queue.

---

## 11. References

- **Azure ML quotas and limits** — [how-to-manage-quotas](https://learn.microsoft.com/azure/machine-learning/how-to-manage-quotas?view=azureml-api-2)
- **Azure ML service limits** — [resource-limits-capacity](https://learn.microsoft.com/azure/machine-learning/resource-limits-capacity?view=azureml-api-2)
- **Compute targets in Azure ML** — [concept-compute-target](https://learn.microsoft.com/azure/machine-learning/concept-compute-target?view=azureml-api-2)
- **What is a workspace** — [concept-workspace](https://learn.microsoft.com/azure/machine-learning/concept-workspace?view=azureml-api-2)
- **Batch endpoints** — [concept-endpoints-batch](https://learn.microsoft.com/azure/machine-learning/concept-endpoints-batch?view=azureml-api-2)
- **Share models across workspaces with registries** — [how-to-share-models-pipelines-across-workspaces-with-registries](https://learn.microsoft.com/azure/machine-learning/how-to-share-models-pipelines-across-workspaces-with-registries?view=azureml-api-2)
- **Managed VNet isolation** — [how-to-managed-network](https://learn.microsoft.com/azure/machine-learning/how-to-managed-network)
- **CAF — What is an Azure Landing Zone** — [landing-zone overview](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- **CAF — Subscription recommendations** — [resource-org-subscriptions](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions)
- **CAF — Subscription vending** — [subscription-vending](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)
- **CAF — Transition existing environments to ALZ** — [transition](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/enterprise-scale/transition)
- **Azure ML as a data product (Cloud-Scale Analytics)** — [azure-machine-learning](https://learn.microsoft.com/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/best-practices/azure-machine-learning)
- **Azure ML Well-Architected service guide** — [service-guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-machine-learning)
- **Bicep AVM subscription vending** — [avm/ptn/lz/sub-vending](https://github.com/Azure/bicep-registry-modules/tree/main/avm/ptn/lz/sub-vending)
- **Terraform lz-vending** — [Azure/lz-vending/azurerm](https://registry.terraform.io/modules/Azure/lz-vending/azurerm/latest)

---

> **Change log**
> - v1.0 — initial draft. Single region. 10 portfolios × 3 envs. Central registry in Shared AI Services sub.
