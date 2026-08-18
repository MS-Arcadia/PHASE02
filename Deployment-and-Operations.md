# Arcadia — Deployment and Operations

How the platform is built, deployed, observed and operated. Every command here is one that
runs against the live system.

- [1. Topology](#1-topology)
- [2. CI/CD](#2-cicd)
- [3. Applying the platform](#3-applying-the-platform)
- [4. Configuration and secrets](#4-configuration-and-secrets)
- [5. Observability](#5-observability)
- [6. Scaling and resources](#6-scaling-and-resources)
- [7. TLS and networking](#7-tls-and-networking)
- [8. Runbook](#8-runbook)

---

## 1. Topology

Everything runs in the `arcadia` namespace of a k3s cluster.

```mermaid
graph TB
    internet(("Internet"))

    subgraph cluster["k3s cluster · namespace: arcadia"]
        subgraph ing["Traefik Ingress + cert-manager"]
            h1["arcadia.aptcodegen.online"]
            h2["api.arcadia.aptcodegen.online"]
            h3["grafana.arcadia.aptcodegen.online"]
            h4["minio.arcadia.aptcodegen.online"]
        end

        subgraph deploys["Deployments (stateless)"]
            fe["frontend ×1"]
            gw["api-gateway ×3"]
            svcs["12 domain services<br/>×1 each, HPA to 4"]
            obs["prometheus · grafana<br/>alertmanager · alloy"]
        end

        subgraph sts["StatefulSets (stateful)"]
            pg[("postgres<br/>pgvector/pg16")]
            kf[("kafka<br/>KRaft")]
            rd[("redis")]
            mn[("minio")]
            lk[("loki")]
        end
    end

    internet --> h1 & h2 & h3 & h4
    h1 --> fe
    h2 --> gw
    h3 --> obs
    h4 --> mn
    gw --> svcs
    svcs --> pg & kf & rd
    svcs --> mn
    obs --> lk

    classDef ingC fill:#1168bd,stroke:#0b4884,color:#fff
    classDef depC fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    classDef stsC fill:#7d5ba6,stroke:#5c4179,color:#fff
    class h1,h2,h3,h4 ingC
    class fe,gw,svcs,obs depC
    class pg,kf,rd,mn,lk stsC
```

Stateful components are `StatefulSet`s with `PersistentVolumeClaim`s; everything else is a
`Deployment` and can be replaced at any moment.

**PostgreSQL runs the `pgvector/pgvector:pg16` image**, not plain `postgres`. The
recommendation service stores semantic embeddings in a `vector` column and its migration
opens with `CREATE EXTENSION IF NOT EXISTS vector`. On the stock image that migration
fails, the service logs it and carries on starting — so it reports healthy while every
query against the new columns errors.

---

## 2. CI/CD

Every service repository carries the same three-stage pipeline, triggered on push to
`main`.

```mermaid
graph LR
    push["push to main"] --> check

    subgraph check["check"]
        lint["lint"] --> typecheck["typecheck"] --> test["unit + contract tests"] --> mig["migrations<br/>append-only"]
    end

    check --> image

    subgraph image["image"]
        build["docker build"] --> smoke["smoke test:<br/>starts, reports unready<br/>without a database,<br/>refuses an untokened request"]
        smoke --> push2["push to ghcr.io"]
    end

    image --> deploy

    subgraph deploy["deploy"]
        kube["kubectl set image"] --> rollout["rollout status<br/>--timeout"]
    end

    classDef s fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    class lint,typecheck,test,mig,build,smoke,push2,kube,rollout s
```

The smoke stage is the one worth explaining. It starts the built image with a deliberately
unreachable database and asserts three things:

1. `/livez` answers `UP` — the process starts.
2. `/readyz` answers `503` — readiness is genuinely wired to a dependency, not hard-coded.
3. An untokened request is refused with `401` rather than a 500.

That third check is what catches a service whose auth dependency was accidentally removed.
The second catches the classic "readiness probe returns 200 unconditionally" mistake, which
makes a rollout succeed into a broken service.

Deployment is `kubectl set image` followed by `rollout status`. A failed rollout leaves the
previous ReplicaSet serving, so a bad build degrades to "the old version is still running"
rather than an outage.

---

## 3. Applying the platform

`infra/deploy/k8s/apply.sh` brings up or reconciles the whole namespace in one command. It
is idempotent — safe to re-run — and refuses to proceed if `.env` still holds placeholder
values.

```bash
cd infra
export KUBECONFIG=~/.kube/config.ahmz

./deploy/k8s/apply.sh --dry-run      # print what would change
./deploy/k8s/apply.sh                # create namespace, secret, configmaps, manifests
./deploy/k8s/apply.sh --config-only  # refresh configmaps only
./deploy/k8s/apply.sh --restart      # roll every deployment
```

Manifests are numbered so filename order is apply order: stateful backing services first
(`01`–`04`), domain services next (`10`–`21`, `25`), edge last (`22`–`24`), then
observability (`26`–`28`, `33`–`34`) and RBAC (`90`).

### Local development

The same platform runs under Docker Compose with no Kubernetes:

```bash
cd infra
make images     # build every service image
make up         # start everything
make wait       # block until all services report ready
make logs       # follow
make nuke       # stop and delete volumes
```

### Seeding a demo

```bash
export ARCADIA_API=https://api.arcadia.aptcodegen.online
eval $(kubectl -n arcadia get secret arcadia-secrets -o json | python3 -c "
import sys,json,base64
d=json.load(sys.stdin)['data']
for k in ('SUPER_ADMIN_EMAIL','SUPER_ADMIN_PASSWORD'):
    print(f'export {k}={base64.b64decode(d[k]).decode()}')")

python3 deploy/seed-demo.py
```

The seeder drives the **public gateway** with real accounts and real tokens — registration,
admin approval, role granting, upload, review, pricing, publish, purchase, review, post,
festival, and a matched market trade. Nothing writes to a database directly.

That is the point: a run that finishes is evidence the whole workflow works on the
deployment it just ran against. A seeder that inserted rows would leave the platform
looking populated while proving nothing.

---

## 4. Configuration and secrets

Configuration comes from environment variables, set in the deployment manifests. Anything
sensitive comes from the `arcadia-secrets` Kubernetes secret, created by `apply.sh` from a
local `.env` that is never committed.

| Secret key | Used by |
|---|---|
| `JWT_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE` | every service |
| `POSTGRES_USER`, `POSTGRES_PASSWORD` | PostgreSQL and every service's DSN |
| `SUPER_ADMIN_EMAIL`, `SUPER_ADMIN_PASSWORD` | auth-profile, seeded on first boot |
| `GATEWAY_CALLBACK_SECRET` | payment — signs bank callbacks |
| `MEDIA_S3_*`, `MINIO_ROOT_*` | media and MinIO |
| `GIFT_CARD_PEPPER` | wallet — salts gift card hashes |
| `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` | Grafana |

Two settings are easy to get wrong and worth calling out, because both fail silently:

**`PUBLIC_BASE_URL` must be the ingress hostname, not a cluster-internal name.**
media-service signs absolute download URLs with it and hands them to a browser;
payment-service builds its redirect and callback links from it. A cluster name resolves
nowhere outside the cluster, so every game cover renders as a broken image while the API
returns a URL that looks entirely correct.

**`SERVICE_TOKEN` is deliberately empty** for marketplace. Empty means the service signs its
own short-lived SERVICE-role token from the shared `JWT_SECRET` per call. A long-lived token
pasted here expires, and when it does, matching silently stops finding trades.

---

## 5. Observability

```mermaid
graph LR
    subgraph services["Services"]
        s1["/metrics<br/>Prometheus format"]
        s2["stdout<br/>structured JSON"]
    end

    prom["<b>Prometheus</b><br/>scrapes every service<br/>+ cAdvisor"] --> am["<b>Alertmanager</b><br/>routes by severity"]
    alloy["<b>Grafana Alloy</b><br/>reads pod logs<br/>via Kubernetes API"] --> loki["<b>Loki</b><br/>single binary"]

    s1 --> prom
    s2 --> alloy
    prom --> graf["<b>Grafana</b><br/>16 provisioned dashboards"]
    loki --> graf

    classDef o fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    class prom,am,alloy,loki,graf o
```

### Metrics

Every service exports the same RED metrics under platform-wide names, so a cross-service
panel selects one series:

| Metric | Labels |
|---|---|
| `arcadia_http_requests_total` | `service`, `method`, `route`, `status` |
| `arcadia_http_request_duration_seconds` | `service`, `method`, `route` |
| `arcadia_rpc_*` | the Go services' gRPC equivalents |

Routes are labelled by **template**, never the concrete path — labelling by path would mint
a time series per order id and eventually take Prometheus down.

Dashboards are generated, not hand-drawn: `deploy/observability/generate-dashboards.py`
emits one per service plus a platform overview, and `--check` runs in CI so a dashboard
cannot drift from the metrics it queries.

### Logs

Structured JSON on stdout, collected by Grafana Alloy **through the Kubernetes API** rather
than by tailing `/var/log/pods` from a hostPath. That means no privileged container and no
host mount on a shared cluster, and RBAC scoped to reading pods and their logs in one
namespace. The trade is load on the API server, negligible at this size.

Two labels are promoted for indexing — `level` and `service`. Everything else, including the
correlation id, stays inside the line: a label per correlation id would create a stream per
request.

Tracing one request across services:

```logql
{namespace="arcadia"} |= "<correlation-id>"
```

Grafana's Loki datasource defines `correlation_id` as a derived field, so clicking it on any
log line opens exactly that query.

### Alerts

Routed by severity — `page` for anything touching money or availability, `ticket` for
degradation.

| Alert | Fires when | Severity |
|---|---|---|
| `LedgerMismatch` | a wallet balance stops equalling the sum of its ledger | page |
| `OutboxStalled` | oldest unpublished event older than 120s | page |
| `OutboxPermanentlyFailed` | any event exhausted its retries | page |
| `EventsDeadLettered` | anything reached the dead-letter path | page |
| `PaymentAmountMismatch` | a bank callback disagrees with the intent | page |
| `ServiceDown` | a scrape target is down | page |
| `HighErrorRate` | 5xx rate over budget | page |
| `LatencyBudgetExceeded` | p99 over budget | ticket |

---

## 6. Scaling and resources

| Component | Min | Max | Trigger |
|---|---|---|---|
| `api-gateway` | 3 | 10 | 70% CPU |
| every domain service | 1 | 4 | 70% CPU |

The gateway keeps three replicas because it is the single entry point: one pod restarting
must not be an outage.

Requests are deliberately small — this is a demonstration platform, not one under load — and
limits are sized per service rather than uniformly:

```yaml
resources:
  limits:   {memory: 256Mi, cpu: 150m}
  requests: {memory: 128Mi, cpu: 50m}
```

**auth-profile-service is the exception, at a full core.** It hashes passwords with bcrypt,
which is deliberately expensive. At 150m — under a fifth of a core — a single sign-in took
longer than the liveness probe's timeout, the probe failed three times, and the kubelet
killed a pod that was doing exactly what it had been asked to do. A handful of sign-ins was
enough to take auth down. Its probes also get five seconds rather than the default one.

The CPU *request* stays small on purpose: the cost is a spike per login, and a limit is a
ceiling for a spike rather than a reservation, so idle cost and node commitment are
unchanged.

---

## 7. TLS and networking

Four hostnames, each with its own certificate, issued and renewed by cert-manager through
the `letsencrypt-dns-cloudflare` ClusterIssuer.

**DNS-01, not HTTP-01.** The platform sits behind a proxy, and an HTTP-01 challenge would be
answered by the proxy rather than the cluster. DNS-01 proves control of the domain instead,
which works regardless of what fronts the origin.

The gateway rewrites any redirect `Location` header that points back at an upstream into a
public path. Without it, a service redirecting to its own address sends a browser to
`http://review-service:8088/...` — an address that resolves nowhere outside the cluster,
over a scheme an HTTPS page will not follow. It also stops every 3xx advertising an internal
hostname and port.

---

## 8. Runbook

### Is the platform healthy?

```bash
export KUBECONFIG=~/.kube/config.ahmz
kubectl -n arcadia get pods
curl -s https://api.arcadia.aptcodegen.online/ | jq '.routes | length'   # expect 12
```

### A service is failing

```bash
kubectl -n arcadia logs -l app=<service> --tail=100
kubectl -n arcadia describe pod -l app=<service> | grep -A8 "Last State"
kubectl -n arcadia rollout restart deploy/<service>
```

### Roll back a bad deploy

```bash
kubectl -n arcadia rollout undo deploy/<service>
kubectl -n arcadia rollout status deploy/<service>
```

### A purchase is stuck

The saga sweeper re-issues commands for sagas that stopped advancing; it runs on a timer and
can be triggered by hand:

```bash
curl -X POST https://api.arcadia.aptcodegen.online/orders/v1/admin/sagas/sweep \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)"
```

### Wallet balances look wrong

The ledger is the source of truth; the balance column is a projection. Reconciliation proves
they agree:

```bash
curl -X POST https://api.arcadia.aptcodegen.online/wallet/v1/admin/reconcile \
  -H "Authorization: Bearer $ADMIN_TOKEN" -H "Idempotency-Key: $(uuidgen)"
```

### Back up the databases

```bash
kubectl -n arcadia exec postgres-0 -- sh -c 'pg_dumpall -U $POSTGRES_USER' > backup.sql
```

### Events are not arriving

```bash
kubectl -n arcadia exec kafka-0 -- kafka-topics.sh --bootstrap-server localhost:9092 --list
kubectl -n arcadia exec kafka-0 -- kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 --describe --all-groups | grep -v "LAG *0"
```

Check the outbox before blaming the broker — if `arcadia_outbox_oldest_pending_age_seconds`
is climbing, the dispatcher is the problem, not Kafka.
