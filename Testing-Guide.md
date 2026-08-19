# Arcadia — Testing Guide

How to verify the platform at each level, and what each level can and cannot catch.

- [1. The test pyramid](#1-the-test-pyramid)
- [2. Per-service tests](#2-per-service-tests)
- [3. End-to-end tests](#3-end-to-end-tests)
- [4. Testing against the live platform](#4-testing-against-the-live-platform)
- [5. Manual verification](#5-manual-verification)
- [6. What each level catches](#6-what-each-level-catches)

---

## 1. The test pyramid

```mermaid
graph TB
    e2e["<b>End-to-end</b> · 123 checks<br/>infra/test/e2e — the whole platform running<br/><i>run manually, ~20s</i>"]
    contract["<b>Contract &amp; API</b><br/>each service's HTTP edge, real routing,<br/>real error mapping, faked siblings"]
    unit["<b>Unit &amp; domain</b> · ~1,780 tests<br/>state machines, money arithmetic, saga transitions<br/><i>no database, no broker, runs in CI on every push</i>"]

    unit --> contract --> e2e

    classDef l fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    class e2e,contract,unit l
```

Each level exists because the one below it cannot see a particular class of failure. That is
not a theory — the end-to-end suite was written after nine bugs surfaced in the first hour
of running a platform whose unit tests were entirely green.

---

## 2. Per-service tests

Every repository runs its own tests with no infrastructure — no database, no broker, no
sibling service.

```bash
cd <service>
make test          # unit + contract
make lint          # ruff / vet + staticcheck
make cover         # coverage report
```

Python services use `pytest` with fakes selected by configuration; Go services use the
standard toolchain with the race detector.

### What a service test proves

| Kind | Example |
|---|---|
| Domain invariants | `publish` on an unpriced game is refused; an illegal state transition is a 409 |
| Money arithmetic | a 70/30 split of an odd amount puts the remainder on the last part |
| Saga transitions | a duplicate `WalletDebited` is a no-op, not a second advance |
| Authorisation | a `BASIC_USER` token cannot reach a developer route |
| Error mapping | a domain error becomes an RFC 7807 document with the right status and `reason` |

### Regression tests worth knowing about

Several tests exist specifically to pin down bugs that were expensive to find. They follow a
pattern: prove the fix, and separately prove the *broken* arrangement still fails.

```bash
# The correlation id survives an unhandled exception (all 10 Python services)
cd catalog-service && make test -- -k correlation_id

# A gift to a non-existent account is refused before anything is charged
cd order-service && make test -- -k gift

# The wallet credential is minted per call, not once at startup
cd marketplace-service && go test ./internal/adapter/out/wallets/
```

The middleware-ordering tests are the clearest example. One asserts the fixed order works;
another rebuilds the exact broken order and asserts the bug reproduces. If the second ever
starts failing, the arrangement it documents has changed and the guarantee needs rechecking.

---

## 3. End-to-end tests

123 checks against a **running** platform — real Kafka, real PostgreSQL, real files.

```bash
cd infra
make up && make wait     # the platform must be running
make e2e                 # ~20 seconds
```

Deliberately **not** in CI: it needs the whole stack up, and a suite that is slow and
environment-dependent in a pipeline gets disabled the first time it flakes.

| Suite | Covers |
|---|---|
| `test_00_identity` | register, approve, login, roles, bans |
| `test_01_publishing` | the publishing workflow end to end |
| `test_02_purchase` | the full saga: debit, ownership, 70/30 split |
| `test_03_refund` | the twelve-hour window and its reversals |
| `test_04_gift` | gifting, the message fee, non-refundability |
| `test_05_compensation` | a failed grant refunds the buyer |
| `test_06_media` | upload, type sniffing, signed delivery, private assets |
| `test_07_preorders` | holds, capture at release, cancellation |
| `test_08_discount_codes` | preview, redeem, limits |
| `test_09_instalments` | plans, collection, default and revocation |
| `test_10_notifications` | events becoming notifications, staff-directed ones included |
| `test_11_gateway` | routing, CORS, rate limits, correlation propagation |
| `test_12_marketplace` | items, order book, matching, settlement |
| `test_13_festivals` | festivals, discount proposal and developer approval |
| `test_14_community` | posts, comments, reactions, moderation |
| `test_15_review` | reviews, ratings, ownership checks |
| `test_16_recommendations` | ingestion and suggestion generation |
| `test_99_platform_health` | every service ready, every topic present |

---

## 4. Testing against the live platform

The demo seeder doubles as the highest-value integration test: it drives the public gateway
with real accounts and real tokens, so a completed run exercises registration, approval,
role granting, upload, review, pricing, publication, purchase, review, community post,
festival and a matched market trade.

```bash
cd infra
export ARCADIA_API=https://api.arcadia.aptcodegen.online
eval $(kubectl -n arcadia get secret arcadia-secrets -o json | python3 -c "
import sys,json,base64
d=json.load(sys.stdin)['data']
for k in ('SUPER_ADMIN_EMAIL','SUPER_ADMIN_PASSWORD'):
    print(f'export {k}={base64.b64decode(d[k]).decode()}')")

python3 deploy/seed-demo.py
```

It is idempotent — existing accounts are reused, published titles skipped — so it is safe to
run repeatedly.

### Smoke-checking the edge

```bash
# The gateway knows all twelve services
curl -s https://api.arcadia.aptcodegen.online/ | jq '.routes | length'

# The public catalogue answers without a token
curl -s "https://api.arcadia.aptcodegen.online/catalog/v1/games?limit=3" | jq '.total'

# CORS allows every method the platform serves
curl -s -X OPTIONS "https://api.arcadia.aptcodegen.online/community/v1/posts/x/reactions" \
  -H "Origin: https://arcadia.aptcodegen.online" \
  -H "Access-Control-Request-Method: PUT" -D - -o /dev/null | grep -i allow-methods

# WebSocket upgrade survives the proxy (presence)
curl -s -i --http1.1 -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  "https://api.arcadia.aptcodegen.online/auth/ws/presence" | head -1
```

### Verifying a trace

```bash
CID=$(uuidgen)
curl -s -H "X-Correlation-Id: $CID" \
  "https://api.arcadia.aptcodegen.online/catalog/v1/games?limit=1" > /dev/null
```

Then in Grafana → Explore → Loki:

```logql
{namespace="arcadia"} |= "<the id you sent>"
```

Every line for that request, across every service it touched, in the order the services
recorded them — timestamps come from the services themselves, not from ingestion.

---

## 5. Manual verification

### Demo accounts

The seeder creates one account per role, all sharing a password it prints on completion.

| Role | Email |
|---|---|
| Developer | `developer@arcadia.example` |
| Support | `support@arcadia.example` |
| Player | `player@arcadia.example` |
| Admin | from `SUPER_ADMIN_EMAIL` in the cluster secret |

### A walkthrough that exercises the whole platform

1. **Public browsing** — open the storefront signed out. Games, festivals and the community
   are readable without an account.
2. **Register** — sign up; the account lands `ACTIVE` as a `BASIC_USER` and can sign in
   immediately.
3. **Admin grants a role** — sign in as admin and grant `DEVELOPER`. Only role upgrades go
   through an administrator, not registration itself.
4. **Developer publishes** — register a game, upload art, add a build, submit.
5. **Support reviews** — open the review queue, approve, suggest a price.
6. **Developer prices and publishes** — accept the price, publish. The game appears in the
   store.
7. **Player buys** — top up through the sandbox bank, buy the game, watch it reach the
   library and the wallet ledger record both sides of the split.
8. **Player reviews and posts** — leave a review, post in the game's community.
9. **Gift** — gift a game by the recipient's email; confirm it lands in their library.
10. **Market** — grant an item, place matching buy and sell orders, run matching, confirm
    both wallets moved.
11. **Festival** — admin creates a festival and proposes a discount; the developer approves
    it from `/developer`.

### The sandbox bank

The last two digits of the amount decide the outcome, so every branch is reachable without a
real provider:

| Ends with | Result |
|---|---|
| `01` | declined |
| `02` | pending twice, then confirms |
| `03` | never resolves — the sweeper expires it |
| anything else | confirms |

---

## 6. What each level catches

The honest summary, learned rather than assumed:

| Level | Catches | Blind to |
|---|---|---|
| Unit | Domain rules, arithmetic, state machines | Anything about meeting the world — wiring, config, serialisation |
| Contract / API | Routing, status codes, error shape, authorisation | Whether the *other* service actually answers that way |
| End-to-end | Real integration: Kafka, migrations, saga completion | Production configuration; anything only the cluster has |
| Live seeding | Ingress, TLS, CORS, service-to-service auth, real DNS | Load, concurrency, long-run behaviour |

Two classes of bug in this project were invisible to everything except the last row, and
both are worth remembering:

**Configuration that is wrong only in production.** `PUBLIC_BASE_URL` pointing at a
cluster-internal name meant every game cover was a broken image while the API returned a
URL that looked entirely correct. No test at any level below the cluster could see it.

**A mock that agrees with the client instead of the service.** The storefront's mock
adapter defined its own shapes for the wallet ledger, the library and gift-card listings.
Each looked right in development and was wrong against the real service. The rule that came
out of it: *if the mock disagrees with the service, the mock is wrong* — and the way to find
out is to call the real endpoint, not to read the mock.
