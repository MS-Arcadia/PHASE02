# Arcadia — Phase 2

Delivery documentation for **Arcadia**, a digital game distribution platform built as
fourteen independently deployable services behind one API gateway, running on Kubernetes.

Phase 1 ([PHASE01](https://github.com/MS-Arcadia/PHASE01)) specified the system: requirements,
target architecture, and diagrams. Phase 2 documents **what was actually built**, verified
against the running deployment rather than the plan.

## Documents

| Document | What it covers |
|---|---|
| [System-Architecture.md](System-Architecture.md) | The complete C4 model, service catalogue, event topology, data ownership, the purchase saga, and every cross-cutting pattern |
| [Deployment-and-Operations.md](Deployment-and-Operations.md) | Kubernetes topology, CI/CD, observability, TLS, scaling, and the runbook |
| [Testing-Guide.md](Testing-Guide.md) | How to test the platform at every level, with runnable commands |

## The running system

| | |
|---|---|
| Storefront | `https://arcadia.aptcodegen.online` |
| API gateway | `https://api.arcadia.aptcodegen.online` |
| Grafana | `https://grafana.arcadia.aptcodegen.online` |
| Object storage | `https://minio.arcadia.aptcodegen.online` |

Fourteen services, five stateful backing components, all deployed to the `arcadia`
namespace of a k3s cluster. Every service builds and deploys itself from its own
repository on every push to `main`.

## Service repositories

| Repository | Language | Role |
|---|---|---|
| [api-gateway](https://github.com/MS-Arcadia/api-gateway) | Go | Single public entry point |
| [auth-profile-service](https://github.com/MS-Arcadia/auth-profile-service) | Python | Identity, roles, profiles, presence |
| [catalog-service](https://github.com/MS-Arcadia/catalog-service) | Python | Games, the publishing workflow, ownership |
| [order-service](https://github.com/MS-Arcadia/order-service) | Python | Purchases, gifts, pre-orders, instalments — the saga orchestrator |
| [wallet-service](https://github.com/MS-Arcadia/wallet-service) | Go | Balances, ledger, gift cards, discounts |
| [payment-service](https://github.com/MS-Arcadia/payment-service) | Go | The bank Anti-Corruption Layer |
| [media-service](https://github.com/MS-Arcadia/media-service) | Python | Uploads, storage, signed delivery |
| [notification-service](https://github.com/MS-Arcadia/notification-service) | Python | Turning platform events into user notifications |
| [marketplace-service](https://github.com/MS-Arcadia/marketplace-service) | Go | Player-to-player item trading, order book and matching |
| [review-service](https://github.com/MS-Arcadia/review-service) | Python | Game reviews, ratings, moderation |
| [festival-service](https://github.com/MS-Arcadia/festival-service) | Python | Seasonal sales |
| [community-service](https://github.com/MS-Arcadia/community-service) | Python | Per-game forums |
| [recommendation-service](https://github.com/MS-Arcadia/recommendation-service) | Python | Personalised suggestions, semantic + LLM |
| [search-service](https://github.com/MS-Arcadia/search-service) | Python | Full-text post search |
| [arcadia-frontend](https://github.com/MS-Arcadia/arcadia-frontend) | TypeScript | Next.js storefront |
| [infra](https://github.com/MS-Arcadia/infra) | YAML / Python | Manifests, compose stack, observability, end-to-end suite |
