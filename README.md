# Azure ML Multi-Subscription Architecture

Reference architecture and migration handbook for scaling an Azure Machine Learning estate of **100 products × 3 environments** out of a single subscription and into a **CAF-aligned Azure Landing Zone** with a portfolio-based subscription split.

---

## The problem, in one paragraph

Everything — 100 products, 3 environments each, a 14-node cluster per environment, all batch workloads — is in **one Azure subscription, one region**. Azure ML limits are enforced per subscription per region: 100 endpoints, 2,500 compute targets (absolute max), and per-VM-family core quotas. We are at or over all three. Raising quotas doesn't fix it — the 2,500 compute-target cap is an absolute platform ceiling, and pooling everything in one sub leaves blast radius and cost attribution broken.

## The fix, in one paragraph

Split into an Azure Landing Zone: **3 platform subscriptions** (identity, management, connectivity), **1 shared AI services subscription** hosting a central Azure ML Registry, and **~30 application-landing-zone subscriptions** — one per (portfolio, environment), where a portfolio groups ~10 related products. Cross-subscription MLOps promotion uses the central registry to preserve lineage. Subscription vending automates new-portfolio onboarding. This gives 5–25× headroom on every limit we're hitting today, contains blast radius per portfolio-env, and makes cost chargeback native (sub = billing boundary).

---

## Documents

| Document | Audience | When to read |
|---|---|---|
| **[Architecture](docs/azure-ml-multi-subscription-architecture.md)** | Architects, platform leads | You want the target architecture, Mermaid diagrams, and the design plan with phased todos. |
| **[Handbook](docs/azure-ml-multi-subscription-handbook.md)** | Architects, MLOps engineers, data-science leads | You want the *why* behind each decision, deep explanations of every Azure ML component, quota math, and the full migration playbook with CLI runbooks. |

### Which one do I read first?

- **Executive / VP / steering** — Handbook §1 ([Executive summary](docs/azure-ml-multi-subscription-handbook.md#1-executive-summary)) and Architecture "What this buys you" section.
- **Cloud architect / platform engineer** — Architecture doc end-to-end, then Handbook §§5–9 for day-2.
- **MLOps engineer** — Handbook §§3, 6.3, 8 (concepts, cross-sub registry, and the per-product migration runbook).
- **Data scientist / product owner** — Handbook §§3, 8.5 (what a workspace/endpoint/cluster is, and what changes during migration).

---

## Target architecture at a glance

```mermaid
flowchart TB
    classDef plat fill:#0078D4,stroke:#004578,color:#fff
    classDef shared fill:#107C10,stroke:#064A06,color:#fff
    classDef alz fill:#5C2D91,stroke:#2B0B4E,color:#fff

    subgraph Platform["Platform Landing Zone (3 subs)"]
        Identity[Identity Sub<br/>Entra ID + PIM]:::plat
        Mgmt[Management Sub<br/>Log Analytics + Monitor + Defender]:::plat
        Conn[Connectivity Sub<br/>Hub VNet + Firewall + DNS]:::plat
    end

    subgraph Shared["Shared AI Services (1 sub)"]
        Reg[Azure ML Registry<br/>central model catalog]:::shared
        Purv[Microsoft Purview]:::shared
        CACR[Central ACR<br/>base images]:::shared
    end

    subgraph AppLZ["Application Landing Zones (30 subs)"]
        P1D[Portfolio1 Dev]:::alz
        P1T[Portfolio1 Test]:::alz
        P1P[Portfolio1 Prod]:::alz
        PNx[... Portfolio2..10<br/>x 3 envs = 27 more subs]:::alz
    end

    Conn --- AppLZ
    Reg -. publish from dev .- P1D
    Reg -. deploy to test .- P1T
    Reg -. deploy to prod .- P1P
    Reg -. shared across all portfolios .- PNx
    Mgmt -. diag logs .- AppLZ
    Identity -. RBAC .- AppLZ
```

See the [Architecture doc](docs/azure-ml-multi-subscription-architecture.md#architecture-diagrams) for the full topology, networking, MLOps flow, and detailed application-LZ views (all Mermaid).

---

## Key numbers

| | Today | Target |
|---|---|---|
| Subscriptions | 1 | ~34 |
| Workspaces per sub | 300 | ~10 |
| Endpoints per sub (cap 100) | 300–900 (**over**) | 10–30 (3–10× headroom) |
| Compute targets per sub (cap 2,500) | 400–900 (at ceiling) | 20–50 (50–125× headroom) |
| Cores reserved (all clusters) | ~33,600 (fixed 14 nodes × 300 clusters) | Autoscaled min=0, pay per use |
| Blast radius of a misconfig | Entire estate | One portfolio-env |
| New-product onboarding | Manual ticket (~3 weeks) | Vended sub (~30 min) |

---

## Rollout timeline

Indicative, single-region, assuming a dedicated platform team:

- **Weeks 1–5** — Landing-zone foundation (MG hierarchy, platform subs, policy, vending module).
- **Week 6** — Portfolio definition (group 100 products into 10 portfolios).
- **Weeks 7–10** — Pilot: vend Portfolio1 (dev/test/prod), migrate 5–10 pilot products, validate promotion flow.
- **Weeks 11–22** — Rollout: 3 portfolios per 4-week wave.
- **Weeks 23–24** — Decommission original subscription.

Full Gantt in the [Handbook §8.1](docs/azure-ml-multi-subscription-handbook.md#81-phases).

---

## Status

Draft v1.0 — for review with cloud platform, MLOps, and product owner stakeholders.

## References

Authoritative sources for every decision in these docs:

- [Azure ML quotas and limits](https://learn.microsoft.com/azure/machine-learning/how-to-manage-quotas?view=azureml-api-2)
- [What is an Azure Landing Zone (CAF)](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- [Subscription vending](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)
- [Share models across workspaces with Azure ML Registries](https://learn.microsoft.com/azure/machine-learning/how-to-share-models-pipelines-across-workspaces-with-registries?view=azureml-api-2)
- [Azure ML Well-Architected service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-machine-learning)

Full reference list in the [Handbook §11](docs/azure-ml-multi-subscription-handbook.md#11-references).
