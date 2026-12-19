# CDS / CDD — Full Engineering Context

> **Version: `v1.0.0`** — regenerated 2026-12-14. Previous snapshot: `v1.0.0-RC1` (`archive/cds-context-v1.0.0-RC1.md`).
>
> **Source of truth: the code.**
> Reconciled against [`wso2/identity-customer-data-service`](https://github.com/wso2/identity-customer-data-service) `main` @ `eb778209`.
> Commit range reviewed: `68513165..eb778209` — **23 commits, 2 merged pull requests, 2026-12-02 → 2026-12-11.**
>
> **Read this first: no Go source changed in this range.** Not one `.go` file, not one line of `dbscripts/`, not one page of `docs/`, not one line of `api/customer-data-service.yaml`. The range is 57 files, +7,939 / −2 lines, and every one of those lines is either a new Kubernetes deployment artifact, a new sample application, the CI that releases them, or the version bump. **Sections 2 through 19 of this document are therefore carried forward verbatim and remain accurate as written** — the runtime, the routing, the scoring engine, the merge semantics, the schema, the job runner and the caches are bit-for-bit what the `v1.0.0-RC1` snapshot described. The changes are confined to §4 (repository layout), §20 (deployment and packaging) and §22 (gaps).
>
> **On the version string.** `version.txt` at `eb778209` reads **`v1.0.0`** — the GA release, set at `370cd570` on 2026-12-10, promoted from `v1.0.0-RC1` with **no code change between the two**. The RC hardened the product; GA ships it. A reader looking for what makes 1.0.0 different from 1.0.0-RC1 in the runtime will find nothing, and that is the finding, not a gap in this document.
>
> **What the range actually adds — two deliverables, both outside the Go tree:**
>
> 1. **A Helm chart** (`install/helm/`, PR #485, 10 files). CDS becomes installable on Kubernetes: a deployment, service, ingress, ConfigMap, secret, HPA and PDB, with a `conf/deployment.yaml` rendered from Helm values. The chart is released on its own tag line, separate from the product. §20 documents it in full, including where its defaults differ from the pack's.
> 2. **The Wayfinder sample** (`samples/apps/wayfinder-sample/`, PR #525, 38 files). A small Express + React travel site that demonstrates guest-to-account profile unification, consent, recommendations and the review queue, with a setup script that registers everything it needs in the Identity Server. It is the first runnable, end-to-end demonstration of CDD in the repository. §20 documents it.
>
> **On the licence headers.** Unchanged. Every file added in this range carries the `Copyright (c) 2026, Choreo Labs LLC. (https://choreolabs.com)` header the `license-headers` job enforces. The Go module path, the GitHub organisation and the product names are untouched.
>
> **On the product name.** Unchanged. The runtime calls itself **CDD / Customer Data Directory** to humans; everything a machine touches is still **CDS**. The new material follows the same split and sharpens it: the Helm chart, the Kubernetes objects and the service are named `cds` / `customer-data-service`, while the sample's user-facing copy says CDD throughout. §2 records the split exactly; do not "fix" one side to match the other.
>
> Where the repo's own `docs/` or `api/customer-data-service.yaml` disagree with the Go source, **the Go source wins**. `docs/` did not change in this range, so every gap §22 listed at `68513165` is still open, and **two new ones opened**: neither the Helm chart nor the sample is mentioned anywhere under `docs/` or in the root `README.md`. §22 names them.
>
> **Section numbering is unchanged** from the previous snapshot — §18 Background Jobs, §19 Logging, §20 Deployment, §21 Scenarios, §22 MVP/roadmap/gaps. Sections 1, 2, 3, 21 and the roadmap portion of 22 carry forward internal requirements material — these are **intent, not implementation**, and are labelled as such.
---

## Table of Contents

1. [Product Vision & Strategic Context](#1-product-vision--strategic-context)
2. [Naming: CDD, CDS, and where each is used](#2-naming-cdd-cds-and-where-each-is-used)
3. [Core Use Cases](#3-core-use-cases)
4. [Repository & Runtime Architecture](#4-repository--runtime-architecture)
5. [Routing, Listeners & URL Structure](#5-routing-listeners--url-structure)
6. [Authentication, Authorization & Scopes](#6-authentication-authorization--scopes)
7. [Organizations & B2B (sub-organizations, sharing)](#7-organizations--b2b-sub-organizations-sharing)
8. [Service Credentials & Secrets](#8-service-credentials--secrets)
9. [Admin Config & Org Enablement](#9-admin-config--org-enablement)
10. [Applications & System Apps](#10-applications--system-apps)
11. [Profiles](#11-profiles)
12. [Profile Schema](#12-profile-schema)
13. [Consent Management](#13-consent-management)
14. [Unification Rules](#14-unification-rules)
15. [How Profile Unification Works](#15-how-profile-unification-works)
16. [IS Sync & Schema Sync](#16-is-sync--schema-sync)
17. [Datasources, Database Schema & Queue](#17-datasources-database-schema--queue)
18. [Background Jobs, Caching & the Attribute Purge](#18-background-jobs-caching--the-attribute-purge)
19. [Logging, Audit & Observability](#19-logging-audit--observability)
20. [Deployment, Packaging & Configuration](#20-deployment-packaging--configuration)
21. [Real-World Scenarios](#21-real-world-scenarios)
22. [MVP, Roadmap & Documentation Gaps](#22-mvp-roadmap--documentation-gaps)

---

## 1. Product Vision & Strategic Context

> *Intent — from requirements material, not code. Carried forward unchanged.*

**We are NOT trying to enter the CDP market.** The goal is to incorporate the useful/possible parts of CDP needs into the WSO2 IAM product.

### Why build this?

- CDPs are bulky, expensive, and overbuilt for SMBs
- Existing CRM systems lack sufficient CDP capabilities
- Identity is the **foundation** of personalization — as a CIAM vendor, WSO2 is uniquely positioned to turn authentication and user context into real-time personalized experiences
- Enables "CIAM 3.0": connecting personalization and identity (the "digital double" story)
- Democratizes enterprise-grade personalization for SMBs without requiring a full CDP stack

### Who are we solving this for?

- **Developers** — want to integrate personalization quickly with minimal overhead
- **Product teams** — want engagement/conversion improvements without dedicated data teams
- **End users / customers** — expect modern, relevant product experiences from first interaction
- **Enterprises with siloed systems** — many systems holding fragmented customer data, wanting a Customer 360 view
- **Startups** — building new digital experiences, want to offload both IAM and customer data storage

### Positioning

> "WSO2's customer data service brings customer context closer to where identity is already managed — at the point of authentication and access."

Key benefits:

- Unified, identity-first customer data management
- Omnichannel 360-degree customer data (web, mobile, in-person)
- Security, privacy, and consent-aware by design
- Developer-friendly APIs and SDKs for personalization
- Guest user profile management and anonymous-to-identified conversion tracking
- Cost-effective entry point (leverages existing IAM infrastructure)

### What CDS is NOT

- Not a full CDP (no segmentation engine, no campaign management OOTB)
- Not replacing IS — it works alongside IS
- Not handling merging of user **accounts** with different UserIDs (that's an IS responsibility) — and this is enforced in code: two permanent profiles with different `user_id` values are never merged

### What changed in the strategic picture this range

The previous range made the product shippable. This one makes it defensible, and the three changes that matter are all about *trust boundaries*:

1. **The token is now checked, not just asked about.** For the whole life of the project, a JWT's validity rested entirely on the introspection call — CDD parsed the claims without verifying the signature. It now verifies the signature against the identity provider's published keys before introspecting (§6). Introspection remains, because it is what detects revocation; what changed is that a forged token no longer reaches it.
2. **The identity server now has a door of its own.** The four sync endpoints (plus the new `POST /config/sync`) can be served on a separate port that optionally requires a client certificate. When that port exists, the admin credentials are refused on the public one. The machine-to-machine surface and the browser/SDK surface are no longer the same surface (§5, §20).
3. **Deleting a schema attribute now deletes its data.** It used to delete only the schema row, leaving orphaned values on every profile. A durable background job now purges them, hides them from reads while it runs, and blocks the name from being reused until it finishes (§18). This is the first feature in the product that needs a job framework, and the framework arrived with it.

Two older facts are unchanged: it ships on its own (`make dist`, now producing `choreo-cdd-*` packs), and it is multi-tenant in the B2B sense.

---

## 2. Naming: CDD, CDS, and where each is used

The rename performed in the previous range stands. This range made one correction on the CDD side and added two names on the CDS side.

| Surface | Name | Examples |
|---|---|---|
| CLI banner and command help | **CDD** | `Customer Data Directory\n\nUsage:\n  cdd <command> [options]` |
| Start-up and runtime log lines | **CDD** | `CDD starting securely on: https://%s`; `HTTPS sync server listening on %s, client certificate required: %t` |
| Operator-facing refusals | **CDD** | `something is already listening on %s, so CDD cannot start there.`; `sync.client_trust_store %s trusts the default certificate the pack ships with…` |
| API error descriptions | **CDD** | `CDD is not enabled for organization: <id>`; `CDD does not know the organization '%s'.` |
| Pack home variable | **CDD** | `CDD_HOME` (resolved by `internal/cli/home.go`) |
| **Application log file** | **CDD** | **`cdd.log`** — renamed from `cds.log` by PR #471. Rotated files are `cdd-2026-12-01.1.log` |
| **Pack artefact name** | **CDD** | **`choreo-cdd-<version>.zip`**, extracting to `choreo-cdd-<version>/` (PR #472, §20) |
| Go module & packages | CDS | `github.com/wso2/identity-customer-data-service`, `internal/...` |
| API base path | CDS | `constants.APIBasePath = "/cds/api"` → every route is `/cds/api/v1/...`; root mux handles `/cds/` |
| Token audience | CDS | `expectedAudience = "iam-cds"` |
| Scopes | CDS | `internal_cds_*`, `internal_org_cds_*` |
| Error codes | CDS | `errorPrefix = "CDS-"` → `CDS-11018`, `CDS-13007`, `CDS-15117` |
| Container home variable | CDS | `CDS_HOME` / `-cdsHome` (resolved by `cmd/server/main.go`) |
| Stored artefacts | CDS | `cds.db`, `cds_db`, `/queue/cds-profile-unification`, `/queue/cds-schema-sync`, `cds_config`, `cds_enabled` |
| IS-side integration | CDS | `PATCH /api/server/v1/configs/cds`, `cds_host`, `cds_application_identifier_type`, `[customer_data_service]` TOML block |
| Docker image binary | CDS | Makefile `BINARY_NAME=cds`, `CMD ["./cds"]` |
| **Runtime binary inside the pack** | **CDD** | `bin/cdd` — Makefile now splits `PRODUCT_NAME=choreo-cdd` from `RUNTIME_NAME=cdd` |

**The home-variable split remains a real operational trap.** The pack binary (`cmd/cdd` → `internal/cli`) resolves `CDD_HOME`, falling back to the pack root derived from the executable's own location, then to the working directory if it contains `repository/conf/deployment.yaml`. The container binary (`cmd/server`) resolves `-cdsHome`, then `CDS_HOME`, then the working directory. Setting the wrong one is silent: the process starts against the wrong tree.

A third name now appears in the pack: the vendor. Licence headers read **Choreo Labs LLC** and the pack is **`choreo-cdd`**, while the repository, module path and IS-side keys stay `wso2` / `cds`.

---

## 3. Core Use Cases

> *Intent — carried forward, with the "Implemented?" column re-checked against `68513165`.*

| Use Case | Description | Implemented? |
|---|---|---|
| **A1 — Identity Stitching** | Link anonymous user activity to registered accounts post-signup/login | Yes — cookie + `POST_ADD_USER`; a user with no permanent profile now has the temporary profile *promoted* and filled from SCIM (§11) |
| **A2 — Unifying Siloed Profiles** | Merge user profiles across devices, channels, applications | Yes — unification rules + parallel worker pool |
| **B1 — Conversion Tracking** | Track anonymous-to-registered conversion | Partial — the lineage exists (`merged_from`), no analytics layer |
| **C1 — Master Data Management** | Single source of truth for customer profiles | Yes — profiles + schema + merge strategies, and a schema delete now removes the data too (§18) |
| **D — Personalization** | APIs for app developers to use customer data to customize app behavior | Yes — consent-filtered reads; consent over application data is now per application *and* per data group (§13) |
| **E — B2B customer data** | One deployment serving a primary organization and its sub-organizations, with controlled sharing | Yes — §7 |

---

## 4. Repository & Runtime Architecture

### Top-level layout

```
cmd/server/        container entry point   (resolves CDS_HOME, calls server.Run)
cmd/cdd/           pack entry point        (os.Exit(cli.Main(os.Args[1:])))
internal/          all domain and system code
config/repository/conf/deployment.yaml     the shipped configuration
dbscripts/         postgres.sql sqlite.sql mysql.sql mssql.sql oracle.sql (+ embed.go)
distribution/      pack build, config rewrite, pack check, default certificate, release notes,
                   package-app-sample.sh (new)
install/helm/      the Kubernetes Helm chart (NEW in this range — see §20)
samples/apps/      wayfinder-sample/ — Express + React demonstration app (NEW — see §20)
docs/              concepts/ and guides/
api/               customer-data-service.yaml (OpenAPI 3)
test/              integration, activemq_integration, schema, setup
.github/workflows/ pr-builder, release, testgrid, dependency-validation, pr-labels,
                   update-deployment-versions, helm-chart-releaser (new), app-samples-release (new)
                   utils/helm-release-builder.sh (new)
Makefile Dockerfile LICENSE.txt version.txt .golangci.yml codecov.yml
```

`scripts/` **no longer exists** (PR #461, `a8108986`): `scripts/local-setup/script.sh` and its five templates were removed. The replacement is `docs/guides/local-development.md`, rewritten to build and run a pack directly (`go build -o ../cdd-local/choreo-cdd-<version>/bin/cdd ./cmd/cdd`). The licence-header checker that briefly lived at `scripts/check-license-headers.sh` was folded into `pr-builder.yml` and deleted (§20). `dbscripts/migrations/` remains removed from an earlier range.

> **Correction to the previous snapshot.** `install/helm/` was listed there as "remains removed". **It is back as of PR #485**, rebuilt from scratch — ten files, a complete Kubernetes deployment. It shares nothing with the chart that was removed. §20 documents it. `samples/` is new in the same range and has no predecessor at all.

### Domain modules under `internal/`

| Module | Responsibility |
|---|---|
| `admin_config/` | Per-org enablement, system apps, CORS origins, identity-resolution thresholds, temporary-profile retention |
| `application/` | Application identity (`app_id` vs `client_id`), registration against IS |
| `consent/` | Consent categories and per-profile consent records |
| `health_check/` | `/health`, `/ready` |
| `identity_provider/` | IdP-facing application models |
| `identity_resolution/` | Blocking, comparison, scoring, decisions, review tasks, rejections, the resolution worker |
| `organization/` | Organization store, tree sync, edge resolution, sub-org guards, **`scope/` and `service/scope_resolution.go`** (new — resolving a change's reach in the tree, §18) |
| `profile/` | Profiles, cookies, application data, consent filtering, transactions, **pending-purge hiding** |
| `profile_schema/` | Attribute definitions, identity-attribute source, schema sync, **`purge/`** (new), **the owned-schema cache** |
| `service_credentials/` | Per-organization OAuth client pairs pushed by the IdP |
| `sharing/` | Resource sharing policies down the organization tree |
| `system/` | Everything cross-cutting (below) |
| `unification_rules/` | Rule CRUD, evidence strength, rule sharing, **`reindex/`** (new — the blocking-index reconcile job) |
| `cli/` | The `cdd` command: home resolution, secrets, certificate warning, port check, **Delve supervision** |

Each domain module keeps the same four-layer shape — `handler/` (HTTP), `service/` (logic), `store/` (SQL), `model/` — with a `provider/` indirection where a singleton is needed.

### `internal/system/` (cross-cutting)

`audit/` · `authn/` (+ `jwks.go`) · `authz/` · `cache/` · `certs/` · `client/` · `config/` · `constants/` · `cors/` · `database/` (+ `client/`, `model/`, `provider/`, `rows/`, `scripts/`) · `errors/` · `httpmw/` · `idp/` · `jobs/` · `log/` (+ `rollingfile/`) · `managers/` · `pagination/` · `queue/` (+ `activemq/`, `inmemory/`) · `reqctx/` · `secrets/` · `security/` · `server/` · `servicecreds/` · `services/` · `utils/` · `workers/`

New in this range: **`jobs/`** (durable background jobs, §18), **`certs/`** (tells apart the certificates CDD is configured with), and a rewritten **`cache/`** (an interface plus an in-memory implementation, configured from `deployment.yaml`). `httpmw/` gained `client.go`, which decides whether a TCP peer is a public address worth recording in an audit record.

### Request context — `internal/system/reqctx`

One `Info` per request, created by the request middleware, mutex-guarded and nil-safe, carrying `correlationID`, `orgHandle`, `orgID`, `actor`, `clientIP`, `userAgent`. `Detach(ctx)` returns a background context that keeps the `Info`, so post-request work (unification, audit) keeps the correlation ID. Actor types: `user`, `application`, `service`, `system`, `anonymous`; `ServiceAdminActorID = "admin_credentials"`, `SystemActorID = "cds"`. **Usernames are never stored in the actor.** The package imports no other CDS package; the application, access and audit logs all read it.

> Note the limit of `Detach`: it keeps the *request context's values*, not the request. Work that must outlive the process — not merely the request — belongs in a background job (§18), which is exactly the lesson PR #454 encodes.

### In-memory caches — `internal/system/cache`

The `cache:` block was removed from `deployment.yaml` in the previous range as a key the server never read. It is back in this one, and now it is read (PRs #388, #509; commits `10f1c532`, `2477bb45`, `f11ac1d4`, `779317f3`).

`cache.Initialize(cfg)` validates the configuration and returns a `CacheManagerInterface`; `server.InitializeCaches(cm)` hands each package its cache. `TypeInMemory = "inmemory"` is the only type; an unknown type, a negative size or a negative `ttl_seconds` **fails the start**. `DefaultSize = 1000`. Until `InitializeCaches` runs, every cache is `cache.Disabled[T](name)`, so nothing is cached — which is why the ordering in the start-up sequence matters.

| Cache name | Holds | Shipped TTL |
|---|---|---|
| `profile_schema` | The schema attributes **an organization owns** (not the effective, inherited or shared schema), keyed by org ID | 30s |
| `unification_rules` | The rule set of each organization | 30s |
| `organization_refs` | `Ref{ID, Handle}` keyed by handle and by ID | 300s |
| `cors_origins` | The allowed CORS origins of each organization, keyed by org ID | 30s |
| `unknown_org_handles` | Negative cache for handles IS does not know | (code default, 1m) |
| `unknown_cors_handles` | Negative cache for preflights on unknown handles | (code default) |
| `scim_claim_mappings` | SCIM→local claim mappings per org handle | 5m (`claimMappingTTL`) |
| `value_rarity` | How many profiles share a blocking value | 10m |

Two safety properties are worth knowing. Values are **copied in and out** (`copyAttributes`) so a caller cannot mutate cached state. And each cache carries a **generation counter**: a `set` whose generation changed since the read began is dropped, so a read that started before a write cannot cache the pre-write value over it.

The caches are **node-local**. The configuration comment states the consequence plainly: *"For a multi-node deployment, keep the TTLs short or disable the caches: a change takes up to the TTL to be effective on all nodes."* `cache.enabled: false` turns every cache off and sends each read to the database. At start, each cache's resolved setting is logged at DEBUG (`Cache %s is enabled with a TTL of %s and a size of %d`).

### Background workers (`internal/system/workers/`)

| Worker | Started by | Behaviour |
|---|---|---|
| Profile unification | `StartProfileWorker` | A pool. `config.ResolveUnificationWorkers(...)` → `queue.Start(handler, workerCount)`. `DefaultUnificationWorkers = 5`; `DefaultSQLiteUnificationWorkers = 1` |
| Schema sync | `StartSchemaSyncWorker` | Consumes `SchemaSyncQueue` |
| Cookie cleanup | `StartCookieCleanupWorker` | `cleanup.cookie.enabled`, `interval: 86400`, `batch_size: 500` |
| Temporary profile cleanup | `StartTemporaryProfileCleanupWorker` | Hourly tick, per-org due check, max 200 batches per org per run |
| **Background jobs** | **`StartBackgroundJobWorker`** | **New.** `jobs.Start()` — the durable job runner (§18). Logs *"Background job runner started. It checks every 30s"* |
| **Unification rule index** | lazily, on first `RunIndexJob` | **New** (`index_jobs.go`). Not started at boot; created on demand, stopped at shutdown |

`reindex.Start()` also runs at start-up. It is not a worker: it registers the reconcile job type and five change hooks (§18).

`profileJobs` keys in-flight unification work on `orgID + "/" + profileID` with `claim` / `again` / `release`, so one profile is never unified by two workers at once and at most one re-run is coalesced.

### Startup sequence (`internal/system/server/server.go`)

`server.Run(cdsHome)`:

1. `utils.SetCDSHome`
2. optional `config/*.env` via godotenv
3. `config.LoadConfig(cdsHome, "/repository/conf/deployment.yaml")`
4. `config.InitializeCDSRuntime`
5. `setupLogging` — app, access and audit streams
6. `idp.NewAdapter(cfg.IDP.Type)` + `idp.SetAdapter`
7. `servicecreds.ValidateConfig`
8. start-up warnings (`secret_warnings.go`)
9. **`validateSync(cfg)`** — new; refuses `sync.require_client_cert` or `sync.server_cert` without a `sync.addr` of its own, and `sync.server_cert`/`sync.server_key` set singly
10. `config.ResolveShutdownGracePeriod` (logged)
11. **`cache.Initialize(cfg.Cache)` → `InitializeCaches(cacheManager)`** — new; each cache's setting logged at DEBUG
12. `initDatabaseFromConfig` → `ValidateDataSource` + `EnsureDatabase`
13. `servicecreds.CheckStore` when enabled
14. `workers.StartProfileWorker` + `RegisterFuzzyResolveFunc` + `RegisterReindexAfterMergeFunc`
15. **`reindex.Start()`** — new
16. `StartSchemaSyncWorker`, `StartCookieCleanupWorker` (if enabled), `StartTemporaryProfileCleanupWorker`
17. **`workers.StartBackgroundJobWorker()`** — new
18. `publicMux, syncMux = initMultiplexers(cfg.SyncSeparate())`; `mux = logStreams.wrap(newCORSMiddleware(publicMux))`
19. certificate checks → `ListenAndServeTLS`; **when a sync listener is configured, a second `http.Server` on `cfg.SyncAddress()`** wrapped in `security.SyncListener`, with its own TLS config

Any failure calls `os.Exit(1)`. HTTP server defaults: `ReadTimeout 15s`, `WriteTimeout 15s`, `ReadHeaderTimeout 5s`, `IdleTimeout 60s`, `MinVersion: tls.VersionTLS12`, `ErrorLog: newServerErrorLog()` so TLS handshake failures (including a refused client certificate on the sync port) land in the app log at ERROR.

At start the server logs `syncModeGuidance(cfg)`, which tells the operator exactly what to put in the Identity Server's `[customer_data_service]` block — *"Identity server: set sync_url to the sync port, 127.0.0.1:8901, and server_url to addr, 127.0.0.1:8900."* — or, without a separate listener, *"Sync endpoints on addr, …. Identity server: set server_url to it, leave sync_url unset."*

### Graceful shutdown (`server/shutdown.go`)

`SIGINT`/`SIGTERM` → one `context.WithTimeout(shutdownGrace)` shared by every step → `server.Shutdown` **first** → the workers stopped concurrently on a `WaitGroup` → `provider.CloseDB()` last, and it runs even if a worker failed to stop. The worker list grew to six: profile, schema sync, cookie cleanup, temporary profile cleanup, **background jobs**, **unification rule index**. `workers.ErrShutdownIncomplete` produces *"The shutdown deadline passed while a job was still running…"*. `shutdown.grace_period_seconds: 25`; zero means the default.

---

## 5. Routing, Listeners & URL Structure

### Two listeners

This is the structural change of the range (PR #415, `vv-sync-listener`, extended by #423).

```
addr        127.0.0.1:8900   the public listener — browsers, SDKs, the Console
sync.addr   127.0.0.1:8901   the sync listener — the Identity Server only
```

`cfg.SyncSeparate()` is true when `sync.addr.port` is non-zero **and** the resulting address differs from `addr`. `sync.addr` with no host inherits `addr`'s host; `sync.addr` equal to `addr` is explicitly *not* a separate listener, and the start-up guidance says so.

Five routes move to the sync listener when there is one (`managers.syncRoutes`):

```
POST /cds/api/v1/profiles/sync
POST /cds/api/v1/profile-schema/sync
POST /cds/api/v1/organizations/event-sync
POST /cds/api/v1/service-credentials/sync
POST /cds/api/v1/config/sync          (new, PR #423)
```

With a sync listener, `NewSplitServiceManager(mux, syncMux)` mounts the same route set twice through `tenantHandler` with complementary predicates: the public mux serves everything **except** those five, and the sync mux serves **only** those five. Health and readiness are mounted on both. A sync request that still arrives on the public port with a `Basic ` header logs a one-time warning naming the sync address — *"The identity server sent a sync request to the public port, which no longer serves the sync endpoints. Point [customer_data_service] sync_url of the identity server at the sync port, …"* — and gets a 404. The `Basic ` test is deliberate, so a port scan does not raise it.

> **The security consequence is the point.** `AuthnWithAdminCredentials` refuses the admin credentials outright on the public listener once a sync listener exists: *"The admin credentials are accepted on the sync port only"* (401). The deployment-wide admin password stops being a credential that anything reachable from a browser will accept.

**Client certificates.** `sync.require_client_cert` sets `tls.RequireAndVerifyClientCert` with `sync.client_trust_store` as the only `ClientCAs` pool — *"Never the system CAs: any certificate a public CA issued would pass."* It is refused without a separate `sync.addr`, because *"a client certificate is required on the sync port only, never on the port browsers and SDKs call"*. The sync listener presents `sync.server_cert`/`sync.server_key`, falling back to `tls.server_cert`/`tls.server_key`.

`checkDefaultCertificateAlone` refuses two mixed states of the trust store, both of which would be a trap: a store that trusts the shipped default certificate **alongside** certificates of this deployment, and a store that trusts the default **while CDD presents a certificate of its own**. The reasoning is in the error text — the default's private key is in every Identity Server 7.3.0 download, so anyone could present it. A pack that keeps every default starts unchanged.

### Tenant path shapes

Both mounted by `utils.MountTenantDispatcher`:

```
/t/{org_handle}/cds/api/v1/...                     primary organization
/t/{primary_handle}/o/{org_id}/cds/api/v1/...      sub organization
```

Health and readiness are **un-tenanted**, on a root mux under `/cds/`:

```
GET /cds/api/v1/health    → 200 {"status":"healthy"}
GET /cds/api/v1/ready     → 200 {"status":"ready"} | 503 {"status":"not ready"}
```

> **`/ready` no longer returns the reason** (PR #420). The body is now status-only and the cause goes to the application log at WARN (`"Readiness check failed"`). An unauthenticated probe endpoint was reporting database connection errors to anyone who asked.

The dispatcher validates the handle against `^[A-Za-z0-9._-]{1,255}$` (and rejects `.` / `..`), resolves it through `organization.ResolveOrganization`, and sets four context keys: `TenantContextKey`, `PrimaryOrgHandleContextKey`, `OrgIDContextKey`, `OrgBasePathContextKey`. Addressing a sub organization **directly** as `/t/{sub_org_handle}/...` is refused with `CDS-17009 OrganizationPathNotSupported` (400). `ExtractOrgHandleFromPath` falls back to `carbon.super`.

### Registered endpoints (code-derived, all prefixed `/cds/api/v1`)

| Method | Path | Operation | Audit event |
|---|---|---|---|
| GET | `/profiles` | `profile:view` | — |
| POST | `/profiles` | `profile:create` | `profile.create` |
| POST | `/profiles/sync` ◆ | admin Basic | `profile.sync` |
| POST | `/profiles/link` | `profile:link` | `profile.link` |
| GET | `/profiles/{profileId}` | `profile:view` | — |
| PUT | `/profiles/{profileId}` | `profile:update` | `profile.update` |
| PATCH | `/profiles/{profileId}` | `profile:update` | `profile.update` |
| DELETE | `/profiles/{profileId}` | `profile:delete` | `profile.delete` |
| GET | `/profiles/{profileId}/consents` | **`profile_consent:view`** | — |
| PUT | `/profiles/{profileId}/consents` | **`profile_consent:update`** | `profile_consent.update` |
| GET | `/profile-schema` | `profile_schema:view` | — |
| POST | `/profile-schema/sync` ◆ | admin Basic | `profile_schema.sync` |
| POST | `/profile-schema/{scope}` | `profile_schema:create` | `profile_schema_attribute.create` |
| GET | `/profile-schema/{scope}` | `profile_schema:view` | — |
| GET | `/profile-schema/{scope}/{attrID}` | `profile_schema:view` | — |
| PUT | `/profile-schema/{scope}/{attrID}` | `profile_schema:update` | `profile_schema_attribute.update` |
| DELETE | `/profile-schema/{scope}/{attrID}` | `profile_schema:delete` | `profile_schema_attribute.delete` |
| POST/GET | `/profile-schema/{scope}/{attrID}/sharing-policies` † | `profile_schema:share_update` / `share_view` | `profile_schema_sharing_policy.create` |
| GET/PUT/DELETE | `…/sharing-policies/{policyId}` † | `share_view` / `share_update` | `…update` / `…delete` |
| GET/POST | `/consent-categories` | `consent_category:view` / `:create` | `consent_category.create` |
| GET/PUT/DELETE | `/consent-categories/{categoryId}` | `:view` / `:update` / `:delete` | `consent_category.update` / `.delete` |
| GET | `/unification-rules/options` | `unification_rules:view` | — |
| POST/GET | `/unification-rules` | `:create` / `:view` | `unification_rule.create` |
| GET/PATCH/DELETE | `/unification-rules/{ruleId}` | `:view` / `:update` / `:delete` | `unification_rule.update` / `.delete` |
| POST/GET | `/unification-rules/{ruleId}/sharing-policies` † | `share_update` / `share_view` | `unification_rule_sharing_policy.create` |
| GET/PUT/DELETE | `…/sharing-policies/{policyId}` † | `share_view` / `share_update` | `…update` / `…delete` |
| GET | `/config` | `admin_config:view` | — |
| PATCH | `/config` | **`admin_config:update` only** | `admin_config.update` |
| POST | `/config/sync` ◆ | admin Basic | **`admin_config.sync`** |
| GET | `/identity-resolution/review-tasks` | `identity_resolution:view` | — |
| POST | `/identity-resolution/review-tasks/{taskId}/resolve` | `identity_resolution:update` | `review_task.resolve` |
| POST | `/service-credentials/sync` ◆ | admin Basic | `service_credentials.sync` |
| POST | `/organizations/event-sync` ◆‡ | admin Basic | `organization.sync` |
| POST | `/organizations/sync` ‡ | `organization:update`, primary only | `organization_tree.sync` |
| GET | `/organizations/sync-status` ‡ | `organization:view`, primary only | — |
| POST/GET | `/organizations/access-policies` ‡ | `organization:update` / `:view` | `organization_access_policy.create` |
| GET/PUT/DELETE | `/organizations/access-policies/{orgPolicyId}` ‡ | `:view` / `:update` | `…update` / `…delete` |

◆ served on the sync listener when one is configured · † registered only when `organization_management.enabled` · ‡ the whole organization service is registered only when `organization_management.enabled`

**Changes to the route table in this range:**

- **Removed: `DELETE /profile-schema` and `DELETE /profile-schema/{scope}`** (PR #495, `17447108`). The endpoints that deleted the whole schema or a whole scope are gone, and the `profile_schema.delete` audit event with them. The service methods `DeleteProfileSchema` and `DeleteProfileSchemaAttributesByScope` still exist and still work (they are reachable from the IS schema sync path), but nothing routes to them. Deleting a schema attribute is now one attribute at a time — which is also what makes the purge job tractable.
- **Added: `POST /config/sync`** (PR #423), admin Basic, sync route. It carries **only** `cds_enabled`; no other setting can be changed through it.
- **`PATCH /config` is token-only.** It previously accepted admin Basic as a second scheme, because that was how IS pushed the enable flag. That path is now `POST /config/sync`, and `PATCH /config` requires `admin_config:update` and nothing else. `authnAdminConfigUpdate` is gone.
- `PUT /profiles/{profileId}` is now a typed, documented endpoint (§11); it existed before but decoded loosely.

### Profile `Location`

`utils.BuildProfileLocation(ctx, orgHandle, profileID)` builds an **absolute URL under the org path of the request**: `TrimSuffix(config.ServerURL,"/") + basePath + "/cds/api" + "/v1/profiles/" + profileID`, where `basePath` is the `OrgBasePathContextKey` of the request. Outside a request it falls back to `/t/{orgHandle}`. The `profiles.location` column still exists in the DDL but is **no longer written or read**.

---

## 6. Authentication, Authorization & Scopes

### Bearer token handling (`internal/system/authn/auth.go`)

`ValidateTokenForOrg(token, orgHandle, primaryHandle, pathOrgID)`; `expectedAudience = "iam-cds"`.

**JWT path:**

1. **`jwtClaims(token, primaryHandle)` — the signature is checked here.** If the configured IdP adapter implements `idp.SigningKeyPublisher`, `verifyJWT` parses the token with `jwt.WithValidMethods(allowedSigningMethods)` and resolves the key by the header's `kid` from the adapter's JWKS endpoint. A token with no `kid` is refused (*"the token header has no kid"*). If the adapter does **not** publish keys, the claims are read unverified exactly as before.
2. `validateClaims` — if `pathOrgID != ""` the `org_id` claim must equal it, otherwise the `org_handle` claim must equal the path handle; `exp` must exist and be in the future; `aud` must contain `iam-cds`.
3. The token is introspected and must come back `active: true`.

> **The headline security change of the range.** For every previous snapshot this document recorded that "the JWT signature is never verified locally" and that trust in a token was exactly trust in the introspection endpoint. That is no longer true. The comment in the code states the new property: *"When the identity provider publishes its signing keys, the signature is checked first, so a forged token never reaches introspection. Otherwise the claims are read without a check, and introspection alone decides whether the token is valid."*
>
> Two qualifications matter. First, **introspection is still required** — it is what detects a revoked token, which a signature cannot. The two checks answer different questions. Second, **the old behaviour is still reachable**: an adapter that does not implement `SigningKeyPublisher` falls back to unverified parsing. `WSO2ISAdapter` implements it, so the shipped configuration verifies.

`allowedSigningMethods` is asymmetric-only — `RS256/384/512`, `PS256/384/512`, `ES256/384/512`. The comment is explicit about what this excludes: *"A token that is not signed, or signed with a shared secret, is refused before any key is read."* That closes `alg: none` and HMAC confusion in one step.

**Opaque path**: introspection only; `active` must be true; the same `org_id`/`org_handle` match is applied to the introspection response; `client_id` must be present and must equal `constants.ConsoleApp = "CONSOLE"` — opaque tokens are accepted **only** for the Console. Failures return `CDS-Unauthorized` 401.

### The JWKS cache (`internal/system/authn/jwks.go`)

A new 328-line package-local cache, one `keySet` per JWKS endpoint.

| Constant | Value | Meaning |
|---|---|---|
| `DefaultJWKSEndpoint` | `/oauth2/jwks` | Path after `/t/{tenant}`; overridable by `auth_server.jwksEndpoint` |
| `JWKSCacheTTL` | 1 hour | How long keys are used before a refetch |
| `JWKSMinRefreshInterval` | 1 minute | Floor between two fetches of one endpoint |
| `JWKSFetchTimeout` | 5 seconds | Bounds one fetch |
| `initialJWKSSweepThreshold` | 1024 | Key sets at which unused sets are swept |

Behaviour worth knowing:

- Keys are refetched when older than the TTL **or when a token presents an unknown `kid`** — but at most once per `JWKSMinRefreshInterval`, so a flood of tokens with bogus key IDs cannot be turned into a flood of requests to IS. An unknown `kid` outside that window is `errUnknownKey`.
- Concurrent requests needing a fetch **wait on one fetch** (the `fetching chan struct{}`), not one each.
- **When a fetch fails, the last successfully fetched keys are used.** A brief IS outage does not invalidate every token.
- Supported key types are RSA and ECDSA (`crypto/ecdsa`, `crypto/rsa`, `elliptic`), with each key's published `alg` recorded.
- The cache is keyed by endpoint, and a request for any organization can add one, so it sweeps sets nobody has used once it grows past `sweepAt` (which rises with the cache). It is also **dropped wholesale when the runtime configuration is replaced** (`dropIfConfigChanged`).

`WSO2ISAdapter.JWKSEndpoint(primaryHandle)` resolves `auth_server.jwksEndpoint` (default `/oauth2/jwks`) under the primary organization's tenant path; `FetchJWKS(endpoint)` reads it. Keys are always the **primary** organization's — a sub organization's tokens are signed by its primary.

### Introspection — three ways

`introspect()` delegates: if `idp.GetAdapter()` implements `idp.TokenIntrospector` it calls `IntrospectToken(ctx, token, orgHandle, primaryHandle)`; otherwise `client.IdentityClient.IntrospectToken(token, primaryHandle)` — introspection at the primary organization.

`WSO2ISAdapter.IntrospectToken`: when `servicecreds.Enabled()`, it tries `servicecreds.Get` for `orgHandle`, then for `primaryHandle`, and calls `IntrospectTokenAsOrg(token, handle, clientID, clientSecret)`; otherwise the deployment-wide `IntrospectToken(token, primaryHandle)`.

`IdentityClient.IntrospectTokenAsOrg` posts to `/t/{orgHandle}` + `auth_server.introspectionEndpoint`, authenticating in one of two ways controlled by `idp.service_credentials.introspection_auth`:

| Value | Behaviour |
|---|---|
| `bearer_token` (**shipped default**) | Fetch and cache a client-credentials token with scope `internal_oauth2_introspect`; cache key `orgHandle\x00clientID`, `tokenExpirySkew = 60s`, `defaultTokenLifetime = 5m`. On a 401 the cached token is dropped and the call retried once |
| `client_secret_basic` | HTTP Basic with the org's client ID and secret |

An unknown value is rejected at start-up by `servicecreds.ValidateConfig`.

**One outbound client, not one per call** (PR #438, `412b2715`). `NewIdentityClient` used to build a fresh `http.Transport` — and therefore a fresh connection pool and TLS handshake — for every identity client it made. It now calls `sharedOutboundHTTPClient(cfg.TLS)`, which memoises one `*http.Client` per `outboundClientKey{tls, cdsHome}` under a mutex; a failure is not cached, and different TLS settings (after a config reload, or in tests) get their own client. `MaxIdleConnsPerHost` was raised to 100 from Go's default of 2, beside the existing `MaxIdleConns: 100`, `MaxConnsPerHost: 100`, `TLSHandshakeTimeout: 10s`, `IdleConnTimeout: 60s`.

### Scope checking (`internal/system/authz/authorization.go`)

`ValidatePermission(scopeStr, operation)` splits the token `scope` string on spaces and requires **all** scopes mapped to the operation under `auth_server.required_scopes`. `OperationFor(operation, pathOrgID)` prefixes `org:` when the request is on a sub-org path, so **an operation with no `org:` entry in the map is simply unavailable in a sub organization**. The scope-check log line is DEBUG and does not carry the scope string.

### Admin Basic authentication (`internal/system/security/middleware.go`)

`AuthnWithAdminCredentials` requires `Authorization: Basic <base64(user:pass)>` compared with `crypto/subtle.ConstantTimeCompare` against `auth_server.admin_username` / `admin_password`, and records the actor `{Type: service, ID: "admin_credentials"}`.

**It now refuses the public listener.** When `cfg.SyncSeparate()` and the request did not arrive through `security.SyncListener`, it returns 401 *"The admin credentials are accepted on the sync port only"* before even looking at the header. Its five users are the sync routes listed in §5.

`AuthnAndAuthz` / `AuthnAndAuthzPrimary` — the latter refuses any sub-org path with `CDS-17007` (400). `actorOf(claims)` derives the actor from `sub`, `client_id`/`azp`, `username`, `aut`. Usernames are never stored.

### Scope map (`config/repository/conf/deployment.yaml` → `auth_server.required_scopes`)

Primary-organization operations:

| Operation | Scope |
|---|---|
| `profile:create` / `:update` / `:view` / `:delete` / `:link` | `internal_cds_profile_create` / `_update` / `_view` / `_delete` / `_link` |
| **`profile_consent:view` / `:update`** | **`internal_cds_profile_consent_view` / `_update`** |
| `profile_schema:view` / `:create` / `:update` / `:delete` | `internal_cds_profile_schema_view` / `_create` / `_update` / `_delete` |
| `profile_schema:share_view` / `:share_update` | `internal_cds_profile_schema_share_view` / `_share_update` |
| `unification_rules:view` / `:create` / `:update` / `:delete` | `internal_cds_unification_rule_view` / `_create` / `_update` / `_delete` |
| `unification_rules:share_view` / `:share_update` | `internal_cds_unification_rule_share_view` / `_share_update` |
| `consent_category:view` / `:create` / `:update` / `:delete` | `internal_cds_consent_category_*` |
| `admin_config:view` / `:update` | `internal_cds_admin_config_view` / `_update` |
| `organization:view` / `:update` | `internal_cds_organization_view` / `_update` |
| `identity_resolution:view` / `:update` | `internal_cds_identity_resolution_view` / `_update` |

> **New in this range: profile consents have scopes of their own** (PR #455, `c37-consent-scopes`). `GET` and `PUT /profiles/{id}/consents` previously required `profile:view` and `profile:update` — the same scopes as reading and writing the profile's data. They now require `profile_consent:view` and `profile_consent:update`. An application that reads profiles no longer thereby reads, or rewrites, their consent records.

Sub-organization operations — **this is the complete set**; any operation absent here cannot be performed on an `/o/{org_id}` path:

`org:profile:create|update|view|delete|link`, **`org:profile_consent:view|update`**, `org:unification_rules:view`, `org:profile_schema:view`, `org:admin_config:view`, `org:consent_category:view`, `org:identity_resolution:view|update` → `internal_org_cds_*`.

So a sub organization has **full profile CRUD**, **full profile-consent read/write**, **read-only** schema / unification rules / consent categories / admin config, **read-write identity-resolution settings**, and **no sharing operations at all**.

---

## 7. Organizations & B2B (sub-organizations, sharing)

The model is unchanged from the previous snapshot. The work in this range was plumbing — caching through the new cache manager, and a `scope` vocabulary so that a change made in one organization can describe which organizations it reaches, for the job runner to resolve later (§18).

### The organization model (`internal/organization/model`)

`Organization{OrgID, OrgHandle, OrgName, ParentOrgID, PrimaryOrgID, Status, CreatedAt, UpdatedAt}` → JSON `org_id`, `org_handle`, `org_name`, `parent_org_id`, `primary_org_id`, `status`, `created_at`, `updated_at`. `IsPrimary()` is `OrgID == PrimaryOrgID`. Statuses: `ACTIVE`, `DISABLED`, `DELETED`. `Ancestor{Organization; Depth}` — a parent has depth 1. `Ref{ID, Handle}` is the edge-resolved pair threaded through handlers, services and workers.

### Change scopes — `internal/organization/scope` (new)

A types-only package, *"so that the job runner, which stores scopes, and the organization service, which resolves them in a tree, can share them without depending on each other."*

```go
type Scope struct {
    Self      bool                     `json:"self,omitempty"`
    ChildOrgs *sharingModel.ChildOrgs  `json:"child_orgs,omitempty"`
}
var (
    Self    = Scope{Self: true}
    Below   = Scope{ChildOrgs: &ChildOrgs{Mode: ChildOrgsModeAll}}
    Subtree = Scope{Self: true, ChildOrgs: &ChildOrgs{Mode: ChildOrgsModeAll}}
)
```

`ChildOrgs` deliberately reuses the shape of the sharing APIs, though a stored scope may name an organization at any depth below the initiator. `internal/organization/service/scope_resolution.go` resolves a `Request{InitiatorOrgID, Scope}` into concrete org IDs (`OrgsInScopes`).

### Tree sync

`SyncEvent{Event, OrgID}` with `ORG_CREATED`, `ORG_UPDATED`, `ORG_DELETED`. Tree-sync state lives in `cds_config` rows of the **primary** org under `tree_sync_state`, `tree_sync_started_at`, `tree_sync_finished_at`, `tree_synced_at`, `tree_sync_error`; states `NOT_SYNCED`, `SYNCING`, `SYNCED`, `FAILED`.

`StartTreeSync` ensures the primary is stored, refuses with `CDS-17012 TreeSyncRunning` (409) while `SYNCING`, marks `SYNCING`, and spawns the run; `treeSyncRuns` coalesces concurrent requests into at most one extra run. `runTreeSync` recovers panics and writes either `SYNCED` + `tree_synced_at` or `FAILED` + `tree_sync_error`; if the primary's admin config is missing or `CDSEnabled` is false at the end, it clears all five keys. `syncTree` upserts the built tree and marks `DELETED` any previously stored org not seen, skipping rows whose `UpdatedAt` is after the run started. `buildTree` orders parents before children (recursion guard 64), maps IdP `DISABLED` to `StatusDisabled`, and skips orgs whose parent chain does not reach the primary.

> **Oracle fix (PR #510).** Tree-sync status lost `started_at`, `finished_at` and `last_synced_at` on Oracle. `normalizeOracleValue` fell through to `timeFromValue` for every non-`[]byte` value, so a `VARCHAR2` column holding RFC 3339 text came back as a `time.Time`. It now consults the declared column type first (`isOracleTimeType`, matching `DATE`/`TIMESTAMP` including the `TimeStamp*DTY`/`*LTZ` driver spellings) and leaves text as text.

`HandleSyncEvent` ignores events (204) while the state is `NOT_SYNCED`; `CREATED`/`UPDATED` re-read the org from the IdP and upsert only if its parent is already stored; `DELETED` sets status `DELETED` only for a non-primary org in the same tree.

### Edge resolution and caching

`ResolveOrganization(ctx, handle)`: cache → table → negative cache for unknown handles → per-handle mutex → double-check → `EnsurePrimary`. A handle IS does not know yields `CDS-17006 Organization not found` (404). The two ref caches (by handle, by ID) and the unknown-handle negative cache are now **named caches of the cache manager** (`organization_refs`, `unknown_org_handles`), so their TTLs come from `deployment.yaml` rather than from constants; the shipped `organization_refs` TTL is 300s.

Recursive-CTE queries `GetOrganizationChain` / `GetOrganizationAncestors` are capped at `maxChainHops = 64`.

> **Oracle fix (PR #511).** A **cycle** in the stored parent chain made Oracle fail the ancestor query with `ORA-32044` ("cycle detected while executing recursive WITH query") rather than stopping at the hop limit, because Oracle detects cycles itself instead of simply running out of hops. A new shared `oracleChainOf` constant adds `CYCLE org_id, hops SET is_cycle TO 'Y' DEFAULT 'N'` to the CTE used by `CDS-ORG-07` and `CDS-ORG-09`, so a cycle ends at `maxChainHops` as on every other engine.

### What a sub organization may not do

`suborg.RejectWrite(ctx, orgID)` returns `CDS-17013 SubOrgWriteNotAllowed` (403): *"A child organization cannot change the profile schema, the unification rules, the consent categories, the sharing policies, or the configuration."* **A sub organization writes profiles and their consents, and nothing else.**

### Sharing

`resource_sharing_policy` + `resource_sharing_policy_target`. Stored target scopes: `ALL_CHILDREN`, `ORG`, `ORG_SUBTREE`. The API form is `child_orgs: {mode: "all"|"selected", orgs: [{org_id, reach: "org"|"subtree"}]}`.

Exactly **three** resource types are shareable: `SCHEMA_ATTRIBUTE`, `UNIFICATION_RULE`, and `ORGANIZATION_ACCESS` (resource id fixed `CDS`). Consent categories are primary-only writes read through `org:consent_category:view`; identity attributes are **inherited**, not shared (`CDS-17010 InheritedAttributeReadOnly`).

`GetSharedResources(ctx, resourceType, org)` returns nothing for a primary or inactive org; otherwise it loads the ancestors, requires an ancestor's `ORGANIZATION_ACCESS` policy to reach the org, matches each ancestor-owned policy with `policyReachesOrg`, and sorts by `OwnerDepth` then `ResourceID` — **nearest owner first, first writer wins per resource ID**.

Validation refuses: a missing `child_orgs`; a `mode` outside `all`/`selected`; a non-empty `orgs` with `all` or an empty one with `selected`; duplicate `org_id`; a `reach` outside `org`/`subtree`; a selected org that is unknown, not a **direct** child, or inactive. Only a primary may create/update/delete a policy. `UpdateOrgAccess` refuses switching `mode` between `all` and `selected`. Creating or updating org access requires a synced tree (`CDS-17011`, 400). At most one `ORGANIZATION_ACCESS` policy exists per primary, and **a sub org is CDD-enabled only when its primary has `cds_enabled` true *and* the org-access policy reaches it.**

> **Deleting an attribute now deletes its sharing policies** (PR #496). Policy deletion moved *inside* the attribute-delete transaction, so a failed policy delete rolls the attribute delete back. The policies removed now include the `UNIFICATION_RULE` policies of the rules on the deleted attributes, and policy targets are no longer left orphaned. Coverage extended to the scope-wide and whole-schema delete service methods, which previously deleted no policies at all. `DeleteProfileSchema` excludes identity attributes — *"The delete keeps the identity attributes, which the identity server owns."* The organization-access policy is deliberately left in place.

### Complex attributes follow their parent

`withSubAttributes` expands shared attribute IDs transitively through `SubAttributes`. `sharedAttributeGroup` builds parent + descendants, including a sub-attribute only when the parent's owner also owns it; `selectActiveSharedAttributes` activates or suppresses the whole group together. Application-data names are namespaced by app: `applicationIdentifier + "\x00" + attributeName`.

### Organization error codes

`CDS-15601` OrganizationStore · `CDS-15602` OrganizationSync · `CDS-15603` ShareStore · `CDS-17004` SharedNameConflict · `CDS-17006` OrganizationNotFound · `CDS-17007` SubOrgConfigNotAllowed · `CDS-17008` SharePolicyExists (409) · `CDS-17009` OrganizationPathNotSupported · `CDS-17010` InheritedAttributeReadOnly · `CDS-17011` OrganizationsNotSynced · `CDS-17012` TreeSyncRunning (409) · `CDS-17013` SubOrgWriteNotAllowed (403) · `CDS-17014` ShareBadRequest · `CDS-17015` SharedResourceReadOnly (403) · `CDS-17016` SharePolicyNotFound (404).

### Per-organization CORS

`cors.Middleware` always adds `Vary: Origin`; on an allowed origin it sets `Access-Control-Allow-Origin: <origin>`, `Allow-Methods: GET, POST, PUT, DELETE, OPTIONS, PATCH`, `Allow-Headers` echoing the request or `Content-Type, Authorization`, `Expose-Headers: Content-Length`, `Allow-Credentials: true`; `OPTIONS` always returns 200. `isOriginAllowed` checks the deployment-wide list first (`auth.cors_allowed_origins`), then the per-org list; a lookup error falls back to deployment-wide only.

Origins are cached **by org ID** through the `cors_origins` named cache (shipped TTL 30s) with an `atomic.Uint64` generation guard; unknown handles are negatively cached (`unknown_cors_handles`), because preflights arrive before authentication and must not cost a database read. A sub organization is answered with its primary's origins. Validation refuses empty entries, any `*`, a trailing slash, a non-http(s) scheme, a missing host, and any path, query, fragment or userinfo; the stored JSON array must fit `cds_config.value`, 500 characters. The shipped default is **only** `https://localhost:9443`.

---

## 8. Service Credentials & Secrets

Unchanged in substance this range. On-premises, CDD needs an OAuth client pair **per organization** to talk to IS, and the IdP pushes it rather than an operator configuring it.

`POST /cds/api/v1/service-credentials/sync`, admin Basic, **now on the sync listener**. Body `ServiceCredentialsSyncEvent{event, org_id, client_id, client_secret}` with `event = SERVICE_CREDENTIALS_UPDATED`; strict JSON decoding requires all four fields. The handler refuses a sub-org path (`CDS-17007`), refuses when the adapter is not a `ServiceCredentialsVerifier` or no encryption key is set (`CDS-16004`), then **verifies the pair before storing it**: it gets a token at the org's token endpoint with the pair and reads `/t/{handle}/api/server/v1/organizations/self` with that token; the returned org ID must equal the event's `org_id`. If CDD already knows the handle under a different ID → 400. If the org is unknown, it is stored first. Then `servicecreds.Save`; 204.

Storage: `org_service_credentials(org_id PK, client_id, client_secret, key_id VARCHAR(64))` — keyed by org ID, with the lookup joining `organizations` on handle because token and introspection calls name the org by handle. Secrets are sealed with **AES-256-GCM** (`internal/system/secrets/sealer.go`): a base64 32-byte key, a fresh nonce per seal, and `KeyID()` stored alongside so a key rotation is detectable — `ErrSealedUnderAnotherKey` is logged and treated as "not found", falling back to the configured pair rather than failing hard.

`Enabled()` is `idp.service_credentials.encryption_key != ""`. `ValidateConfig` at start-up rejects an unknown `introspection_auth`, a key set for an IdP that does not send credentials, and a key that cannot build a sealer. `CheckStore` verifies the table exists and otherwise tells the operator to create it from `repository/dbscripts/`.

### Shipped secrets posture

`distribution/pack/secrets.env` ships **with every value empty**, installed at `repository/conf/secrets.env` mode 600:

```
SERVICE_CREDENTIALS_ENCRYPTION_KEY=
AUTH_SERVER_ADMIN_PASSWORD=
DB_PASSWORD=
BROKER_PASSWORD=
```

`distribution/check-pack.sh` **fails the build** if any line carries a value — *"a value in it would be the same secret in every download of the release"*. There is no fallback client pair in a shipped `deployment.yaml`.

> With a sync listener, the blast radius of `AUTH_SERVER_ADMIN_PASSWORD` shrinks considerably: it is accepted on the sync port only (§5, §6), and with `sync.require_client_cert` it is accepted only from a caller holding a certificate the trust store verifies.

### `internal/system/certs` (new)

A small package that *"tells apart the certificates CDD is configured with"*. It holds the pinned SHA-256 fingerprint of Identity Server 7.3.0's default `wso2carbon` certificate (`2BA361A0…9712`), moved here from `internal/cli/certs.go`, plus `IsDefault(cert)`, `ParsePEM`, `ReadPEM` and `AllowsClientAuth(cert)` (key usage must permit signatures if set; extended key usage must include `ClientAuth` or `Any` if set). Consumers: the `cdd` start-up warning, the sync listener's trust-store checks (§5), and the outbound identity client, which now refuses to present a server certificate that cannot act as a client certificate.

---

## 9. Admin Config & Org Enablement

Per-organization key/value rows in `cds_config(config, value VARCHAR(500), org_id, PK(org_id, config))`.

| Key | Meaning | Default when absent |
|---|---|---|
| `cds_enabled` | The gate — every domain handler checks it | false |
| `initial_schema_sync_done` | First schema sync completed | false |
| `system_applications` | Apps exempt from consent filtering | empty |
| `cors_allowed_origins` | Per-org CORS origins (≤ 500 chars once stored) | empty |
| `auto_merge_enabled` | Unattended merging on/off | **true** |
| `auto_merge_threshold` | Score at or above which a pair merges unattended | **1.0** |
| `manual_review_threshold` | Score at or above which a pair is queued for review | **0.75** |
| `deterministic_match_decisive` | An agreeing deterministic rule is conclusive | **true** |
| `temporary_profile_retention_days` | TTL for temporary profiles | **90** |
| `temporary_profile_cleanup_interval_days` | How often the cleanup runs per org | **30** |
| `tree_sync_*` (5 keys) | Organization tree sync state | — |

### Two ways in, with different powers

- **`PATCH /config`** — token-only (`admin_config:update`), public listener. Changes any writable setting. Strict decoding (`DisallowUnknownFields`).
- **`POST /config/sync`** — admin Basic, sync listener. *"The identity provider sends the CDS enable config of a root organization with the admin credentials. Only `cds_enabled` can be sent, and the other settings do not change."* Audited as `admin_config.sync`.

This split is the point of PR #423. The IS integration needed exactly one setting; it previously got a second authentication scheme on the full-power endpoint to obtain it.

### Threshold validation (`validateThresholds`)

- `auto_merge_threshold` or `manual_review_threshold` outside **[0, 1]** → 400, with *"To stop automatic merging, set auto_merge_enabled to false."*
- `manual_review_threshold ≤ 0.3` → 400 (0.3 is `ScoreContradictionThreshold`, below which a score means *disagreement*).
- `manual_review_threshold > round(auto_merge_threshold − 0.01)` at `thresholdPrecision = 10000` → 400.

### Retention validation

`temporary_profile_retention_days` and `temporary_profile_cleanup_interval_days`: minimum 1, maximum `math.MaxInt32`; `maxMeaningfulRetentionDays = 36500` bounds the practical range. Both are pointers in the update request, so "not supplied" and "zero" are distinguishable; the response fills effective defaults.

### Stored value length

`cds_config.value` is 500 characters, and a value that does not fit is now a **400 rather than a 500** (PR #486; `constants.MaxConfigValueLength = 500`, measured with `utils.StoredLength`, §12).

### Sub organizations inherit

`GetAdminConfig` overlays the **primary organization's** `auto_merge_enabled`, `auto_merge_threshold`, `manual_review_threshold`, `deterministic_match_decisive`, the retention settings and the CORS origins onto a sub organization, and `LoadThresholds` resolves through `orgService.PrimaryOf` before reading. A sub org can *read* its config and *write* its identity-resolution settings, but `admin_config:update` has no `org:` form, so the enablement gate and system-app list are primary-only.

---

## 10. Applications & System Apps

`model.Application{app_id, org_id, client_id}`; table `applications(app_id PK, client_id, created_at, updated_at, org_id, UNIQUE(org_id, client_id))`.

**Identifier mode** — `application_identifier_type` in `deployment.yaml`, values `client_id` and `app_id`. The shipped configuration sets **`app_id`**, the IS application ID; an unset key still means `client_id`. The Console's `cds_application_identifier_type` must match.

- `ResolveAndRegisterApplication(ctx, appIdentifier, orgID)` validates against IS and upserts `applications` with the returned client ID. **SAML-only applications store a NULL `client_id`** so they do not collide on `UNIQUE(org_id, client_id)`.
- `ResolveAppIdentifierByClientID(ctx, orgID, clientID)` walks the org chain **nearest first**, so a sub org resolves an app shared from an ancestor.

**Caller resolution**: `getCallerClientIDFromRequest` reads the Bearer token — JWT claims parsed locally (now signature-verified, §6), opaque tokens introspected — and `extractAppIDFromClaims` takes `azp` then `client_id`. `resolveCaller` converts that to an app ID in `app_id` mode and returns `(callerAppIdentifier, isSystemApp)`. `IsSystemApplication` matches against the org's `system_applications` list; **an empty identifier or any error is "not a system app"** — the safe direction.

**Application-data reads**: nothing is returned unless `includeApplicationData=true`. A system app gets the requested app IDs (or all of them for none/`*`); any other caller gets **only its own bucket**, regardless of what it asks for.

> **Application-data writes are now enforced too** (`8ea1709c`). `POST /profiles`, `PUT` and `PATCH` call `checkApplicationDataWrite(caller, appData)`: a non-system application that sends `application_data` for any other application gets **403** — *"An application can write only its own application data, not the data of application: %s"*. A caller with no resolved application identifier is refused as well. Read isolation had been enforced for some time; write isolation had not.

---

## 11. Profiles

### Internal model (`internal/profile/model/profile.go`)

| Field | JSON | Type |
|---|---|---|
| ProfileID | `profile_id` | string |
| UserID | `user_id` | string |
| OrgID | `org_id` | string |
| CreatedAt / UpdatedAt | `created_at` / `updated_at` | time.Time |
| IdentityAttributes | `identity_attributes` | map[string]any |
| Traits | `traits` | map[string]any |
| ApplicationData | `application_data` | []ApplicationData |
| ProfileStatus | `profile_status` | *ProfileStatus |

`ProfileStatus`: `reference_profile_id`, `is_reference_profile`, `is_waiting_on_admin`, `is_waiting_on_user`, `delete_profile`, `list_profile`, `reference_reason`, `references`. `ApplicationData{application_id, app_specific_data}` with a custom `MarshalJSON` that flattens the app-specific data beside `application_id`.

### API projection (`profile_api.go`)

`ProfileResponse`: `profile_id`, `user_id`, `anonymous_profile_tracker`, `meta{created_at, updated_at, location}`, `identity_attributes`, `traits`, `application_data` (`map[appIdentifier]map[string]any`), `merged_to`, `merged_from`.
`ProfileListResponse`: the same minus `anonymous_profile_tracker`/`merged_to`, plus `match_score` and `score_breakdown`.
`ProfileListAPIResponse`: `{"pagination": …, "profiles": […]}`.

### Typed write requests — all three now strict

| Endpoint | Body type | Accepts |
|---|---|---|
| `POST /profiles` | `ProfileCreateRequest` | no `user_id` |
| `PUT /profiles/{id}` | **`ProfileUpdateRequest`** (new, PR #459) | `identity_attributes`, `traits`, `application_data` |
| `PATCH /profiles/{id}` | **`ProfilePatchRequest`** (new, PR #419) | the same three |

All three use `DisallowUnknownFields`, so any other key — `user_id` included — is a 400.

> **PR #419 closed a real hole.** `PATCH` previously decoded into `map[string]interface{}`, special-cased `user_id` with a 400, and **silently merged every other top-level field into the stored profile**. Undocumented keys became profile data. Now `applyPatch` applies only the three documented fields and carries `target.UserID` through unchanged.

**Identity attributes are read-only on a linked profile** (PR #431, `CDS-11018 "Identity attributes cannot be updated."`). On both `PUT` and `PATCH`, a non-empty `identity_attributes` on a profile with a `user_id` is rejected — *"The identity attributes of a profile linked to a user come from the identity provider."* An empty object changes nothing and is accepted. `ReplaceProfile` always keeps `target.UserID` and the stored identity attributes.

### Lifecycle

**Create** — `POST /profiles` (`profile:create`). A valid, **active** `cds_profile` cookie returns the existing profile with 200 instead of creating one. Otherwise: load the org schema, `ValidateProfileAgainstSchema`, mint a UUID, set `ProfileStatus{IsReferenceProfile: true, ListProfile: true}`, insert, re-read, enqueue for unification when the trigger is `SyncProfileOnUpdate` and either `user_id` is set or an attribute matches an active rule. 201 with the `Location` header.

**Patch / Replace** — for a child profile the master is read too and the write applies to the master's data. `PATCH` deep-merges into `traits`, `identity_attributes` and `application_data`; `PUT` replaces them.

> **Every response that carries a stored profile is now filtered the same way.** `GET`, `PUT`, `PATCH` and the existing-cookie branch of `POST /profiles` all go through `filterProfileForCaller` — pending-purge hiding (§18), application-data filtering, then consent filtering. `PUT` and `PATCH` responses no longer return more than `GET /profiles/{id}` would to the same caller.

**Enrich** — `UpsertAppDatum` merges per-app updates: `[]string`/`[]int` are appended without duplicates; `string`/`int`/`bool` overwrite; anything else overwrites with a warning.

**Delete** — 204. Identity-resolution state is dropped first (`DeleteBlockingKeys`, `DeleteRejectionPairsForProfile`), then the reference/child branch runs. A missing profile is a no-op. When a **child** is deleted while its master survives, `MoveRejectionsToMaster` now carries the child's rejections up to the master rather than dropping them (§15).

### Validation that moved from 500 to 400

`validateUserID` enforces `constants.MaxUserIDLength = 255` — *"user_id must not exceed 255 characters."* — on create and on every write under the lock. Integer values are checked against `constants.MaxSafeInteger = 1<<53 - 1` with `isSafeInteger(v) = v == math.Trunc(v) && math.Abs(v) <= MaxSafeInteger`, so a non-integral or out-of-range JSON number for an `integer` attribute is a 400 type mismatch rather than a 500 or a silent precision loss.

### Writes that leave a stored value alone (PRs #476, #477)

A schema change could strand values on a profile that the current schema no longer allows — an attribute deleted but not purged, a sub-attribute removed, a value type narrowed. Because `PATCH` resends the whole stored profile, **any** write to such a profile was rejected with a 400, even one that changed nothing about the offending value.

`ValidateProfileAgainstSchema(..., isUpdate=true)` now skips a value the write leaves as stored:

```go
func storedUnchanged(stored map[string]interface{}, key string, val interface{}) bool {
	old, ok := stored[key]
	return ok && valuesEqualForMutability(old, val)
}
```

applied to identity attributes, traits and (via `getAppDataValue`) application data, and extended into complex objects by #477. The documented rules: a new or changed value is still checked and refused; a read-only sub-attribute is skipped only when its whole object is unchanged; in a multi-valued object attribute, items are compared **by position**, so removing or reordering items makes a stored value count as new. #476 also fixed the comparison base — `writeUnderLock` validates against the actual write target (the master, for a merged profile), not the looked-up profile.

### Linking a profile to a user

**`POST /profiles/link`** (`profile:link`), body `{profile_id, user_id}`, both required:

1. CDS-enabled gate (`CDS-16001` otherwise).
2. Already linked to the same user → **200**, no change. To a different user → **409 `CDS-11017` ProfileAlreadyLinked**.
3. `FindProfileByUserID(userID)`:
   - **The user has a permanent profile**: `IdentityAttributes = WithoutAttributesOf(anonymous, permanent)` — the anonymous profile's identity attributes only **fill gaps** the permanent profile has no value for; traits and application data carry over as-is.
   - **The user has no permanent profile** (new, PR #481): the anonymous profile is *promoted*. CDD reads the user from the IdP **over SCIM** and sets the IdP's attributes over the profile's own. An unknown user is **404 `CDS-11019` "User not found."**; a user that cannot be read — IdP error, an adapter that is not a `UserClaimsFetcher`, or a **sub organization**, for which CDD cannot obtain a token — is **500 `CDS-15117` LinkUserUnverified**. The cause carries no user ID.
4. 200 `{profile_id, user_id}`.

> **The link race is closed** (PR #422). Linking goes through `ProfilesService.LinkProfile`, and inside `writeProfile`, after the write target is locked, the **stored** user is re-checked:
> ```go
> if target.UserID != "" && target.UserID != updatedProfile.UserID {
>     return ..., ProfileAlreadyLinked, http.StatusConflict
> }
> ```
> Two parallel links of one profile to different users now give one 200 and one 409 instead of last-write-wins. A merged profile is written to its master, so the check is on the master's user.

### SCIM user fetch (`internal/system/client/user_claims.go`, new)

`GetUserClaims(ctx, orgHandle, userID)` returns a user's claims keyed by **local claim URI**, values as strings with multi-valued claims comma-separated; `found=false` on HTTP 404. It takes a token with scopes `internal_claim_meta_view internal_user_mgt_view`, reads `GET /t/{orgHandle}/scim2/Users/{userID}`, then maps SCIM attributes to local claims using the org's claim dialects (`/api/server/v1/claim-dialects`, only dialects prefixed `urn:scim:` or `urn:ietf:`, skipping `urn:scim:schemas:core:1.0`). The **mappings** are cached for 5 minutes per org handle (`scim_claim_mappings`); the SCIM user itself is never cached. `groups`, `roles` and `role` are always dropped. Errors are scrubbed of the request URL, because it carries the user ID. New error `CDS-15116 GetUserClaimsFailed`; `CDS-15110 GetSCIMUserFailed` was removed.

### Which IdP claims become identity attributes (PR #462)

`idp.KeepsIdentityClaim(localClaimURI)` asks the adapter; an adapter that does not filter keeps everything. `WSO2ISAdapter.KeepsClaim` drops two groups:

- **Always**: the user ID and SCIM meta claims — `userid`, `created`, `modified`, `location`, `resourceType`, `metadata.version`. *"A profile holds them in `user_id` and `meta`."* They were previously duplicated into `identity_attributes`.
- **Unless `idp.include_identity_claims: true`**: everything under `http://wso2.org/claims/identity/`, *"which hold the state of the account, such as whether it is locked and when the user last logged in."* The shipped default is `false`.

### Typed claim values on sync (PR #490)

IS sends claim values as text. `TypedIdentityClaims` looks each claim up in the org schema and converts to the attribute's declared type for `integer`, `decimal` and `boolean`; an empty value becomes nil, *"as the identity server sends one for a cleared claim"*, and a cleared claim deletes the attribute. Anything else passes through unchanged for schema validation to accept or refuse. Before this, a numeric identity attribute synced from IS was stored as a string.

### Cookies

`cds_profile`. Statements `CDS-CKI-01…08`. A cookie resolves a request to its profile **only when `is_active`**.

> **The cookie is now always `Secure` and `SameSite=Lax`** (PR #414). It was `SameSite=None` with `Secure` suppressed on localhost. `SameSite=None` meant the cookie was sent on every cross-site request, and the localhost exception meant a development deployment set a tracking cookie over plain HTTP. `Lax` still covers top-level navigation, which is what the sign-in flow needs.

Deactivation happens on `SESSION_TERMINATE` and `SESSION_EXPIRE`: *"A session that ended by logout or by timing out leaves the cookie of the browser behind. Deactivate it, so that what happens next in that browser is not added to the profile of this user."* Guards: the user ID must be non-empty; a blank or missing cookie is skipped; the cookie must belong to the resolved profile or to one of its `merged_from` profiles. The update uses the **cookie's own `cookie_id`**, not the master profile ID. A deactivated cookie stays in the browser — CDD deactivates only its own record and sends no `Set-Cookie`.

### Temporary profiles

A temporary profile is one with no `user_id`. Settings are per-org (`temporary_profile_retention_days` 90, `temporary_profile_cleanup_interval_days` 30; batch 500, max 1000). The worker ticks **hourly** and runs for an org only when that org's interval has elapsed (`isDue`, one minute of slack; an org seen for the first time waits a full interval). `maxTemporaryCleanupBatchesPerOrg = 200`. A sub org follows its primary's settings.

The expiry query (`CDS-PRF-22`) selects profiles of the org with `updated_at < cutoff`, `user_id IS NULL OR user_id = ''`, `profile_status = 'REFERENCE_PROFILE'`, **no child referencing them**, ordered by `updated_at`, `LIMIT … FOR UPDATE`. Deletion runs in one transaction: rejection pairs → review tasks by candidate → profiles → profile references.

> The API field is still `anonymous_profile_tracker` and the audit actor type is still `anonymous`; only the retention machinery was renamed. `docs/concepts/profiles.md` now writes "temporary (anonymous)", which reconciles the two.

### Listing, pagination, filtering, projection

Cursor pagination: `page_size` (default 5, max 200, 0 is a legal empty page per RFC 9865, negative or non-numeric is a 400) and `cursor`, a base64url of `createdAt|profileID|direction`. The response carries `count`, `page_size`, `next_cursor`, `previous_cursor`.

Filters: `filter=` and `fuzzyFilter=`, each split on `" and "`, of the form `field op value` with `eq`, `co`, `sw`. `threshold` applies to fuzzy and hybrid. Four paths: fuzzy only, fuzzy + deterministic (hybrid, intersected in the database), deterministic only, neither.

> **Filters now reach inside complex attributes and across applications** (PR #507). The key after the scope was previously used as a **single** JSON key, so a nested field could not be addressed at all.
>
> - **Dotted paths**: `traits.address.city eq Colombo`, `identity_attributes.emails.work sw a`, `application_data.<app>.prefs.color eq blue`. `filterKeyPath(key)` splits on `.`; the application-data JSON path becomes `["app_specific_data", …path]`.
> - **Any application**: `application_data.*.prefs.color` matches any application's data (`AnyApplication = "*"`, `AnyApplicationFilterPrefix = "application_data.*."`). `application_data.<key>` with no application segment keeps its old any-application meaning.
> - `*` is the **only** character allowed outside `FilterRegex = ^[a-zA-Z0-9._-]+$`; `WithoutAnyApplication` strips the segment before the regex check, and keys starting or ending with `.` or containing `..` are still refused. A rejected key is echoed back in its original spelling.
> - For a non-system caller, `ScopeFiltersToCaller` rewrites **both** `application_data.<key>` and `application_data.*.<key>` to the caller's own app ID, *"so that the term cannot select a profile by another application's data"*.

Projection: `attributes=` is parsed into `scope → [fields]`, a bare scope meaning `*`. Application data: `includeApplicationData=true` plus `application_identifier=a,b` or `*`.

---

## 12. Profile Schema

### Attribute model (`ProfileSchemaAttribute`)

`org_id`, `attribute_id`, `attribute_name` (required), `scope`, `display_name`, `value_type` (required), `merge_strategy` (required), `mutability`, `application_identifier`, `multi_valued`, `canonical_values[{value,label}]`, `sub_attributes[{attribute_id,attribute_name}]`, `scim_dialect`, and the read-only `origin` — `OWNED` | `SHARED` | `INHERITED`.

| Dimension | Allowed values |
|---|---|
| Scopes (path/storage) | `identity_attributes`, `traits`, `application_data` |
| Scopes (consent-facing) | `identityAttributes`, `traits`, `applicationData` |
| Value types | `string`, `integer`, `decimal`, `boolean`, `date_time`, `date`, `complex`, `epoch` |
| Mutability | `readWrite`, `readOnly`, `writeOnly`, `immutable`, `writeOnce` (`computed` is defined but **not** allowed) |
| Merge strategies | **only `combine` and `overwrite`** are accepted; `latest`, `oldest` and `ignore` exist as constants, and `ignore` is honoured by the merger, but validation refuses them on input |

**Core schema** (built-in, not modifiable): `profile_id` string/immutable, `user_id` string/writeOnce, `meta.created_at` date_time/readOnly, `meta.updated_at` date_time/readOnly, `meta.location` string/readOnly.

### Write validation

Name must be `<scope>.<name>`; **maximum 255 characters** (`MaxAttributeNameLength`, a 400 — *"Attribute name must not exceed 255 characters."*); maximum depth 4; `application_data` requires an `application_identifier`, validated against IS; `sub_attributes` only with `value_type: complex`, and `complex` requires at least one; each sub-attribute must be prefixed by the parent name plus a dot, be exactly one level deeper, exist by ID with a matching name, and carry the same `application_identifier` as the parent; display name length- and character-restricted, auto-derived when empty. Duplicate names are a 409 — except in `application_data`, where the same name may exist under different app identifiers. Sub-org writes are refused. **`POST /profile-schema/identity_attributes` is refused outright**: identity attributes come from the IdP.

**A name whose values are still being purged is refused with 409 `CDS-13007`** — *"The values of a deleted attribute of this name are still being removed. Try again once they are removed."* (§18). This applies on create and on rename.

`PUT /profile-schema/{scope}/{attrID}` now decodes into a typed `ProfileSchemaAttributeUpdate` (all pointer fields) with `DisallowUnknownFields` and returns a proper `InvalidAttribute` 400 body instead of a bare `http.Error`. It requires non-empty `attribute_name`, `value_type`, `merge_strategy` and `mutability`, rejects `application_identifier` on a non-`application_data` attribute, returns 404 when the attribute is not in the path scope, and 400 for an empty body.

### Delete

Only one delete route remains: `DELETE /profile-schema/{scope}/{attrID}` (§5).

- **An identity attribute cannot be deleted** (PR #467): 400, *"Cannot delete attribute '%s' as it is an identity attribute. Manage it in the identity provider."* The check runs **before** the scope check, so it holds even when the attribute is addressed through another scope's path.
- An attribute that exists but belongs to **another scope** than the path is a **no-op 204** — *"An attribute of another scope does not exist in this scope, so the delete is a no-op (idempotent)."*
- The delete now also removes the attribute's **values** from every profile in the subtree, via a background job (§18); deletes the **sharing policies** of the attribute and of the unification rules on it, inside the same transaction (§7); invalidates the owned-schema cache for the org and the whole rule cache.

### The owned-schema cache (PR #388)

`GetProfileSchemaAttributesForOrg` is cached in the `profile_schema` named cache, keyed by **org ID alone**, TTL `constants.ProfileSchemaCacheTTL = 30s`. What is cached is the set of attributes an organization **owns** — not the effective schema with inherited and shared attributes, and not per-scope or per-ID queries. `orgID == ""` bypasses it.

Every write in `profile_schema_store.go` invalidates it with `defer invalidateOwnedSchema(ctx, orgID)` under `context.WithoutCancel`: `AddProfileSchemaAttributesForScope`, `DeleteProfileSchemaAttributeByID`, `DeleteProfileSchemaAttributes`, `PatchProfileSchemaAttributesForScope`, `DeleteProfileSchema`, `UpsertIdentityAttributes`. `deleteAndPurge` invalidates **again after the transaction commits**, because *"the store dropped the cached schema before the transaction committed, and a read in between can have cached the attributes again"*. The purge worker invalidates twice more, for the deleting org and the org it is currently walking, since the delete may have happened on another node.

Being node-local, a schema change made on one node is visible on the others after at most the TTL.

### Identity-attribute source

`identitysource.Of(ctx, orgID)` returns the org that holds the identity attributes — the **primary** when the org is a sub org and `IdentityAttributeSourceHandle` says so (it does, for WSO2 IS); otherwise the org itself. `IsInherited(ctx, orgID)` returns `(sourceID, source != orgID)`. This is what makes a sub org's identity attributes read-only and what makes its mandatory consent category resolve against the primary.

### Column-width validation (`internal/system/utils/stored_length.go`, new)

`StoredLength(s)` counts **UTF-16 code units** — *"as SQL Server counts NVARCHAR(n). The other supported databases count characters, which are never more."* Counting the stricter way everywhere means one limit holds on every engine.

| Constant | Value | Column |
|---|---|---|
| `MaxAttributeNameLength` | 255 | `profile_schema.attribute_name` |
| `MaxRuleNameLength` | 255 | `unification_rules.rule_name` |
| `MaxConsentCategoryNameLength` | 255 | `consent_categories.category_name` |
| `MaxUserIDLength` | 255 | `profiles.user_id` |
| `MaxConfigValueLength` | 500 | `cds_config.value` |
| `MaxBlockingKeyAttributeNameLength` | 128 | `blocking_keys.attribute_name` |
| `MaxBlockingKeyValueLength` | 512 | `blocking_keys.key_value` |

Every one of these was a **500 before this range** — the driver rejected the oversized value and the error surfaced as a server fault. They are now 400s with a message naming the limit. Rule `priority` is likewise bounded to int32 (`MinRulePriority`/`MaxRulePriority`).

---

## 13. Consent Management

### Model

`ConsentCategory{category_name, category_identifier, org_id, purpose, destinations, attributes, is_mandatory}`; `ConsentAttribute{scope, attribute_name, attribute_id, application_identifier}` — `scope` and `attribute_id` are **derived**, not supplied. Allowed purposes: `profiling`, `personalization`, `destination`. `category_name` is limited to 255 characters (400).

`resolveAttributeScopes` requires every `attribute_name` to exist in the org schema, infers the scope from the name prefix, and takes `attribute_id` from the schema row.

> **An `applicationData` attribute is now resolved by name *and* application identifier** (`0637ded0`), through the new `GetApplicationDataAttribute(attributeName, applicationIdentifier, orgID)` — *"applications name their attributes independently, so a name alone does not identify one."* `application_identifier` is required for `applicationData` attributes (400 `CDS-14001`), and the not-found message names both. The old lookup matched by name only and then compared the stored identifier, so two applications sharing an attribute name resolved to whichever row the name query happened to return.

**The CDS-enabled gate now covers the consent category API** (PR #421): all five `consent-categories` handlers return **400 `CDS-16001`** when CDD is off for the organization (or an org-access policy does not reach the sub organization), checked after org resolution and before the body is read. The review-task API gained the same gate.

### Mandatory "Identity Data"

Seeded per org: name `Identity Data`, purpose `profiling`, `is_mandatory = true`. **Its attributes are not stored.** `resolveMandatoryAttributes` resolves them live from `profile_schema` for scope `identity_attributes` at read time, so a schema sync automatically changes what the category covers. Mandatory categories cannot be updated or deleted (403), and `UpdateProfileConsents` refuses any record naming a mandatory category or a category not defined in the org. Mandatory IDs are looked up against `identitysource.Of`.

### Per-profile records

`GET /profiles/{profileId}/consents` → `[]ConsentRecord{category_identifier, is_consented, consented_at}`; `PUT` takes the same, filling `consented_at` with now when zero. Both now require the dedicated `profile_consent:*` scopes (§6).

### Consent-filtered reads

`GetAllProfiles` calls `resolveCaller`; when the caller is not a system app it:

1. **Rewrites the filters to the caller** (`ScopeFiltersToCaller`), including the `application_data.*.` form (§11).
2. Reads `consentCategoryId` (repeated or comma-separated).
3. **Drops a profile entirely when any filter term tests an attribute the caller could not read on it** (`filtersVisible`; `user_id` and `profile_id` are always visible) — so the listing can never select a profile by a value it would not return.
4. Applies `filterForRegularApp` to application data and `applyConsent` to attributes on the survivors.

> **Consent over application data is now per application *and* per data group** (PR #506). The consent attribute key changed from `"<scope>::<innerKey>::<attr>"` to **`"<scope>::<appId>::<dataGroup>"`**, and `allowedApplicationDataKeys` became `allowedApplicationDataGroups` returning `map[appID]map[group]bool`. The comment states the intended semantics: *"The profile keys it by application (outer key) and then by data group (inner key); a consented attribute releases one data group of one application."*
>
> The bug this fixes is worth stating plainly: consent granted over **one** application's data group previously released that inner key under **every** application in the profile. A user who consented to app A's `events` was releasing app B's `events` as well. `filterFieldVisible` had the same flaw and is fixed alongside.

> **A filtered listing now pushes consent into the SQL** (`8e1f98de`). Previously profiles the caller could not read were dropped *after* the query, so pages came back shorter than `page_size`. `ListingConsent(...) [][]string` feeds `scripts.ConsentedToCondition`, and *"pages and their cursors cover only the profiles left in"*. A term no category grants — one on another application's data, say — produces a group with no categories, which matches no profile. `fuzzyFilter` searches can still return fewer than `page_size`.

Allowed-key formats: `"<scope>::<topLevelAttr>"`, `"<scope>::<appId>::<attrKey>"`, `"<scope>::<appId>"`. With an empty allowed set only `profile_id`, `user_id`, `meta`, `merged_to` and `merged_from` survive.

### Tables

`consent_categories(id SERIAL PK, category_name, category_identifier VARCHAR(36) UNIQUE, purpose, destinations, is_mandatory, org_id)` · `consent_category_attributes(id SERIAL PK, category_id FK→category_identifier CASCADE, scope, attribute_name, attribute_id FK→profile_schema CASCADE, application_identifier DEFAULT '', UNIQUE(category_id, scope, attribute_name, application_identifier))` · `profile_consents(id SERIAL PK, profile_id FK CASCADE, category_id FK CASCADE, consent_status, consented_at, UNIQUE(profile_id, category_id))`.

---

## 14. Unification Rules

### Rule structure

`rule_id`, `org_id`, `rule_name`, `property_name`, `property_id`, `priority`, `is_active`, `attribute_type`, `unification_method`, `match_strength`, `mismatch_strength`, `created_at`, `updated_at`, plus the read-only `origin` (`OWNED`/`SHARED`), `state`, and an unserialized `Rank`.

**The rule name is read-only after creation.** `UnificationRuleUpdateRequest` carries only `priority`, `is_active`, `attribute_type`, `unification_method`, `match_strength`, `mismatch_strength`, all as pointers, and the PATCH decoder uses `DisallowUnknownFields`. The reason is referential: **a merge records the rule name as its reason**, and a rename would leave child profiles naming a rule that no longer exists under that name. The name is limited to 255 characters (400).

| attribute_type | Default match | Default mismatch |
|---|---|---|
| `UNIQUE_ID` | HIGH | HIGH |
| `EMAIL` | HIGH | LOW |
| `PHONE` | HIGH | LOW |
| `PRIMITIVE_EXACT` | HIGH | MEDIUM |
| `FUZZY_STRING` | MEDIUM | LOW |
| `NAME` | LOW | MEDIUM |
| `LOCATION` | LOW | LOW |
| `DATE` | LOW | HIGH |

`unification_method` is `deterministic` or `fuzzy`; fuzzy-capable types are `FUZZY_STRING`, `NAME`, `EMAIL`, `PHONE`, `LOCATION`. The `match_strength`/`mismatch_strength` columns are nullable **with no default**: NULL means "derive from `attribute_type`".

### Validation

Body strictly decoded; CDD must be enabled; an empty method defaults to `deterministic`; an empty type defaults to `PRIMITIVE_EXACT` **except** under a fuzzy method, where it is required. A fuzzy rule on a server with `fuzzy_matching_enabled: false` is a **400, never a silent downgrade**. A supplied strength with `allow_evidence_strength_override` off is a 400. Service-level: sub-org writes refused; `user_id`/`identity_attributes.user_id` refused (the system rule owns it); `application_data.*` refused; the property must exist in the effective schema and must not be `complex`; a local rule may not use a property an active **shared** rule already uses; a duplicate `priority` is refused on PATCH.

> **Creating or activating a rule no longer fires a backfill from the handler.** It records a reconcile job instead (§18). The handler comment now reads: *"The rule service reports the change, and the reindexer matches the index to the rule."*

### Options endpoint

`GET /unification-rules/options` → `{"attribute_types":[{value,label,allowed_methods:[{value,label}]}]}`. Labels are UI-facing: *Exact Match (Strictly identical)*, *General Text (Tolerates typos)*, *Person / Company Name*, *Email Address*, *Phone Number*, *Location / Address*, *Date (e.g. Date of Birth)*, *Unique Identifier*; methods *Deterministic (Exact)*, *Fuzzy (Typo tolerant)*, *Fuzzy (Phonetic / Typo tolerant)* for NAME, *Fuzzy (Format tolerant)* for PHONE. With `fuzzy_matching_enabled` off, every fuzzy entry is filtered out. **Evidence strengths are deliberately not offered.**

### Shared rules and the rule cache

`GetUnificationRules(ctx, orgID)` returns shared rules first (farthest owner depth first, then priority), then the org's own by priority, assigning `Rank` across the whole list. `resolveSharedRuleStates` marks a shared rule `CONFLICTED` when an owned or higher-precedence shared rule already uses its property, and `INACTIVE_MISSING_ATTRIBUTE` when the org sees no compatible attribute. `ActiveSortedByPriority` skips inactive rules and any whose state is set and not `ACTIVE`. `AsExactMatching` coerces every method to deterministic when fuzzy matching is off — **affecting both scoring and blocking-key generation**.

Rule sets live in the `unification_rules` named cache (shipped TTL 30s).

> **A schema delete now clears it** (PR #508). The database cascades `unification_rules` rows when the attribute they are on is deleted, so the cached rule sets went stale and kept matching on a rule that no longer existed. `deleteAndPurge` calls the new exported `urStore.InvalidateRulesCache(ctx)` — *"for a write that deletes rules outside this store."* It clears **every** organization's cached rule set, not only the affected one.

---

## 15. How Profile Unification Works

> **Nothing in the scoring or merge engine changed in this range.** `scorer.go`, `matcher.go`, the thresholds, the verdict classification, the caps, the rarity demotion, the merge cases and the rejection-reconsideration margin all carry a licence-header diff and nothing else. This section is carried forward, with the four genuine changes — blocking-key hashing, the candidate-scan bound, identity-attribute merge precedence, and how rejections survive a merge — marked.

### Overview

```
profile written ──► queue ──► worker pool (N=5, or 1 on SQLite)
                                  │
                                  ├─ system rule: user_id match ──────────────► merge
                                  │
                                  └─ ResolveProfileAsync
                                       ├─ 1. index: upsert blocking keys
                                       ├─ 2. block:  candidates by key, narrowest first
                                       ├─ 3. compare: every rule, per attribute type
                                       ├─ 4. score:   priority waterfall + caps
                                       └─ 5. decide:  AUTO_MERGE | MANUAL_REVIEW | UNIQUE
```

### Normalizers (`engine/normalization`)

`NormalizeName` · `TokenSortName` · `NormalizeEmail` (lowercase, strip trailing domain dot, strip `+tag`, strip dots in the local part for gmail/googlemail) · `NormalizePhone` (digits) · `NormalizeDate` (six formats → `2006.01.02`; the ambiguous `01/02/2006` is deliberately excluded) · `NormalizeForType` · `IsUninformative` (placeholder values, role mailboxes, `example.com`-class domains, sentinel dates, phones under 7 digits, names under 2 runes).

`PhoneReadings` enumerates (country code, national significant number) readings against an ITU-T E.164 calling-code table, handling `00` prefixes and trunk zeros, longest code first, minimum national length 7. `SamePhoneNumber` requires identical national numbers and non-contradicting country codes.

### Algorithms (`engine/algorithms`)

Jaro-Winkler (prefix ≤ 4, p = 0.1) · Levenshtein distance and similarity · Jaccard · `Tokenize` · `ExpandAddressAbbreviations` · Double Metaphone (truncated to 4) and `PhoneticSimilarity` (1.0 primary, 0.9 alternate) · MinHash/LSH: signature size 8, 4 bands × 2 rows, minimum length 4, SplitMix64-decorrelated coefficients.

### Step 1 — the system rule

Before any configured rule: a profile with a `user_id` is merged with the oldest reference profile carrying the same `user_id`, reason `system:user_id_match`. Two **permanent** profiles with **different** `user_id` values are never merged — account merging belongs to IS. (The refusal is now logged at WARN without the user IDs.)

### Step 2 — blocking

`ExactBlockingKey` derives the key exactly as the matcher reduces values (and is reused for rarity counts). `GenerateBlockingKeys` always emits the exact key; a **fuzzy-matched fuzzy-capable** rule additionally emits LSH bands (EMAIL, NAME, LOCATION, FUZZY_STRING), Double Metaphone primary + alternate (NAME), or a 7-digit suffix key (PHONE). `FindCandidatesByIndex` groups keys by (attribute, kind) and looks each group up separately **narrowest first** — Exact → Suffix → LSH → Phonetic — capped at `MaxCandidatesPerRule = 100` per lookup, deduplicating IDs.

> **A key too long for its column is now stored as a digest.** `ExactBlockingKey` was split into `normalizeForBlocking` + `storableKey`; when `utils.StoredLength(key) > MaxBlockingKeyValueLength (512)`, the key becomes `"sha256:" + hex(sha256(key))`. The comment gives the reason this is safe: *"Candidates are scored on their values, not their keys, so only the lookup sees the digest."* Normalisation itself is unchanged.

> **The candidate scan is bounded** (PR #452). `SELECT DISTINCT profile_id … LIMIT n` made the database read **every** row of the matching keys — thousands for a crowded value — only for CDD to discard all but 100. An inner limit of `len(keyValues) * (MaxCandidatesPerRule + 1)` now bounds the rows read before `DISTINCT` applies, with the outer limit unchanged. The result is provably identical because `(key, profile)` is unique. `distinctValues(keyValues)` also removes repeated key values before the query. `MaxCandidatesPerRule` itself is unchanged at 100.

Storage: `blocking_keys(profile_id, attribute_name, key_value, org_id)` with PK `(org_id, attribute_name, key_value, profile_id)` ordered to match the lookup. On PostgreSQL it is hash-partitioned 8 ways on `org_id` and 4 ways on `key_value` — 32 leaf partitions.

### Step 3 — comparison

`MatchAttribute` returns `(score, verdict)`; empty or uninformative on either side yields `UNKNOWN`, which excludes the rule from scoring entirely. Per type: `matchName` (raw equality → token-sorted equality → weakest per-token similarity, with an ambiguous-part floor of 0.75 when exactly one part differs but shares its initial, and a floor of 0.9 on an exact phonetic match), `matchEmail`, `matchPhone` (subscriber-number comparison over the enumerated readings), `matchDate`, `matchID`, `matchLocation`, `matchFuzzyString`, `matchExact`. A deterministic rule runs in strict mode and scores 0.0 on anything but an identical pair.

### Step 4 — scoring: a priority waterfall, not an average

Every applicable rule is evaluated in its own mode; multi-valued attributes take the best element pair. `ClassifyVerdict`: score ≥ the manual-review threshold → AGREE; ≤ `ScoreContradictionThreshold = 0.3` → DISAGREE; otherwise INCONCLUSIVE.

The **first agreeing rule in priority order is the primary, and its score is the result**. There is no averaging. Two shortcuts are conclusive: a `UNIQUE_ID` primary at 1.0, and — when `deterministic_match_decisive` is on — *any* agreeing deterministic rule, scanned across all rules rather than just the primary.

Otherwise four caps can pull the score down to `auto_merge_threshold − 0.01`:

| Cap | Condition |
|---|---|
| `DISCRIMINATING_MISMATCH` | another rule DISAGREEs with `mismatch_strength: HIGH` |
| `CONFLICTING_EVIDENCE` | `len(contradicting) * 2 > applicableCount − 1` |
| `WEAK_SOLE_EVIDENCE` | fewer than 2 agreeing rules, and the primary is neither `match_strength: HIGH` nor rank-0-with-non-LOW |
| `COMMON_VALUE` | the matched value is shared by ≥ 50 profiles (rarity lookup, cached 10 minutes, `value_rarity`) |

`Score` is post-cap and decides; `Similarity` is the clamped primary score (or the best applicable score when nothing agreed) and is what gets **recorded** on a review task or a rejection.

### Step 5 — decision

`DefaultThresholds`: `AutoMergeEnabled: true`, **`AutoMerge: 1.0`**, `ManualReview: 0.75`, `DeterministicMatchDecisive: true`. Only a perfect score merges unattended; everything between 0.75 and 1.0 becomes a review task.

Reasons recorded on a held pair: `BELOW_AUTO_MERGE_THRESHOLD`, `DISCRIMINATING_MISMATCH`, `CONFLICTING_EVIDENCE`, `WEAK_SOLE_EVIDENCE`, `COMMON_VALUE`, `AUTO_MERGE_DISABLED`, `REJECTION_RECONSIDERED`, `AUTO_MERGE_FAILED`. Each `RuleOutcome` carries the rule's identity, its score (absent when UNKNOWN), its verdict and whether it was primary.

### Rejections

`rejection_pairs` is separate from `review_tasks` on purpose: a rejection is a durable statement about a *pair*, outliving both the task and any re-evaluation. `ShouldReconsider` returns true when the new similarity is at least 0.05 above the recorded one, or when a rule agrees now that did not before. A reconsidered rejection goes back **for review, never straight to a merge** — an administrator's "no" is not overturned by the machine.

> **Rejections are no longer moved when a profile is merged; they are read through the master** (PR #491). `RepointRejectionPairs` and its query are gone. `IRGetRejectionsForProfile` is now a three-branch `UNION ALL` that joins `profile_reference` for both sides and also picks up the rejections of the profile's **children**, so a rejection recorded against a profile that has since been merged away is still found through whichever master each side now belongs to.
>
> Three consequences:
> - Multiple rejections that now resolve to the same master are **combined**. `Rejection.Combine` takes `MatchScore = max(...)` and each property's breakdown at its strongest, so that *"only evidence stronger than either of them, or a rule that agreed in neither, reopens it."*
> - A pair whose two sides now belong to the **same master** is dropped — *"a merge of the two overrides it."*
> - After a merge, the worker loads the master's rejections and applies them to the remaining candidates **before** raising review tasks. On an error it re-enqueues the master rather than raising tasks it might not be entitled to raise. A rejected pair therefore stays out of review when either side is merged.
>
> `MoveRejectionsToMaster(ctx, orgID, childID, masterID)` is the one case that still moves them: a child **deleted** while its master survives. It keeps the `rejected_by` of the stronger side, combines the evidence, then drops the child's rows.

### Parallel unification and merge safety

| Mechanism | Behaviour |
|---|---|
| Worker pool | Queued profiles are unified in parallel; `profileJobs` claims per `orgID/profileID`, coalescing at most one re-run |
| Transaction on the context | `RunInTransaction` puts the transaction on the context, and every store call made with that context joins it |
| Fixed lock order | `LockProfileReferences` locks `profile_reference` rows `FOR UPDATE`, **sorted by profile ID** — what prevents deadlock between two workers merging the same pair from opposite directions |
| Task withdrawal | A review task whose profile was merged after it was raised is withdrawn (status `CANCELLED`, `resolved_by SYSTEM`), 409 `IRCannotMerge` is returned, and the profiles are requeued |
| Single resolution | `LockPendingReviewTask` resolves a task once under its own lock (`ReviewTaskNotPendingError`); a task is raised under `LockReferenceProfiles` so a merged profile never gets one |
| Abort on transient errors | A transient database error in the candidate lookup or the frequency count aborts and retries rather than scoring on partial data |
| `writeUnderLock` | Read, lock the write target's reference row, re-read under the lock, write, commit, then enqueue — retried 3 times with `attempt × 50ms` backoff |

A stale merge yields `ErrMergeStale` and both profiles are handed to `RequeueAsMasters`. Retry delays for a failed unification: 500ms, 1s, 2s, 4s, 8s, 15s (≈30s total) with up to 50% jitter; still failing, the profile goes to the back of the queue.

> **Requeue storm fixed** (PR #449). A merge used to requeue **every** profile named by the review tasks it cancelled — around 35 jobs per merge with realistic data. Those raised the same tasks, which the next merge cancelled and queued again. The commit message states the outcome: *"Under load, the queue did not drain."* Only the **new master** is requeued now; its own evaluation re-finds the others.

### The merge itself

| Case | Result |
|---|---|
| Both permanent, different `user_id` | **Not mergeable** (nil master, nil error) |
| Permanent + temporary | The permanent profile is master; the temporary becomes a child; existing children are re-parented |
| Both permanent same `user_id`, or both temporary, existing master already has children | Merge into the existing master |
| Only the incoming profile has children | It keeps them and takes the other as a child |
| Both temporary, neither has children | A **brand-new neutral master** with a fresh UUID, empty `user_id`, `IsReferenceProfile: true`, `ListProfile: false`, referencing both |

Data merging walks traits and identity attributes by dotted path against the effective schema and applies the attribute's `merge_strategy`: `overwrite` (incoming unless empty), `ignore` (existing wins when non-nil), `combine` (deep merge for non-multivalued complex; unique union per value type otherwise). An unknown strategy takes the incoming value. `user_id` and `created_at` come from the existing profile; `updated_at` is now.

> **Two changes to what a merge produces:**
> - **Identity attributes follow the user, not the merge strategy** (PR #431). `mergeIdentityAttributes` — when exactly one of the two profiles is linked to a user, **that profile's identity attributes win whatever the attribute's merge strategy says**, and the anonymous profile's values only fill gaps (`fillMissingAttributes`, recursing into nested objects and treating empty values as gaps). Both-linked or both-anonymous still goes through the normal `mergeNamespaceMap`. This is the merge-time counterpart of `CDS-11018`: the identity provider owns a linked profile's identity attributes, so a merge must not let an anonymous profile overwrite them.
> - **Undefined values are dropped** (`withoutUndefinedValues`). Values of attributes the schema no longer defines are stripped from traits, identity attributes and each app's data as part of the merge, so a merge does not carry deleted-attribute values forward into the master.

**Merge attribution**: the stored reason starts as `auto_merge` / `review_merge` / `manual_merge` / `system:user_id_match`, but both the worker and the review service replace it with `PrimaryRuleName(...)` when one is found, mirroring the scorer's own order. The audit record `profile.merge` carries `merged_profile_ids` and `reason`, and its target is the **surviving master**.

### Review tasks

`GET /identity-resolution/review-tasks` (optional `profile_id`) · `POST /identity-resolution/review-tasks/{taskId}/resolve` with `{"decision":"APPROVED"|"REJECTED","notes":"…"}`. Both are now behind the CDS-enabled gate (PR #421).

`ReviewTask` JSON: `id`, `incoming_profile_id`, `candidate_profile_id`, `status`, `score_breakdown`, `explanation`, `created_at`, `resolved_at`, `resolved_by`, `notes`. `match_score` and `org_id` are **not** serialized. Statuses `PENDING`, `APPROVED`, `REJECTED`, `CANCELLED`.

Resolution: 404 on a missing or other-org task; 409 when not pending; 409 when either profile has since been merged; 409 on two permanent profiles with different user IDs. **Approve** → merge, task `APPROVED`, sibling tasks cancelled, profiles requeued — all in one transaction. **Reject** → one transaction locking both profile references and then the task, inserting a `rejection_pairs` row with the **similarity** and the breakdown, then status `REJECTED`. `resolved_by` comes from the caller identity, else `MERGE_BY_ADMIN`. A mirrored PENDING task is flipped rather than duplicated.

> **Indexed by candidate** (PR #442). Review-task queries are of the form `(incoming_profile_id IN (…) OR candidate_profile_id IN (…))`. PostgreSQL, MySQL and SQLite had no index starting with `candidate_profile_id`, so the second half of the OR could not use one and the cost grew with the number of review tasks. `idx_review_tasks_candidate (candidate_profile_id, status)` was added to all five scripts and to `test/setup/schema.sql`, and `test/schema/index_test.go` asserts every script has it.

### Synchronous search

`GET /profiles?fuzzyFilter=...&threshold=...` runs the same comparators against the blocking index as a query, returning `match_score` and `score_breakdown` per profile. The hybrid path intersects fuzzy and deterministic conditions in the database. Results are consent-filtered for non-system callers (§13) and pending-purge values are hidden (§18).

---

## 16. IS Sync & Schema Sync

All sync endpoints move to the sync listener when one is configured (§5).

### Profile sync — `POST /cds/api/v1/profiles/sync`

Admin Basic. Body `ProfileSync{userId, profileCookie, profileId, event, claims, orgHandle}` — **camelCase, unlike the rest of the API**. `orgHandle` must be present, the org must be known to CDD, and CDD must be enabled for it.

| Event | Effect |
|---|---|
| `POST_ADD_USER` | Adopt the cookie's profile unless it is already linked to another user; attach `user_id` |
| `POST_DELETE_USER_WITH_ID` | Profile lifecycle on user deletion |
| `POST_SET_USER_CLAIM_VALUE_WITH_ID` | Single claim update |
| `POST_SET_USER_CLAIM_VALUES_WITH_ID` | Bulk claim update |
| `SESSION_TERMINATE` | Deactivate the profile cookie |
| `SESSION_EXPIRE` | Deactivate the profile cookie |

Claim values are typed against the schema before being stored, and a cleared claim deletes the attribute (§11). Which claims become identity attributes is decided by the IdP adapter (§11): the user ID and SCIM meta claims never do, and `http://wso2.org/claims/identity/*` only with `idp.include_identity_claims: true`.

**Several linking edge cases were made explicit in this range:**

- `POST_ADD_USER` with a cookie that is unknown, inactive, whose profile does not exist, or whose profile belongs to **another** user: CDD creates a **separate** profile for the new user rather than linking. A `LinkProfile` that returns `ProfileAlreadyLinked` falls back to the same path.
- Authentication success, anonymous profile, user has **no** permanent profile: CDD fetches the user over SCIM and makes the anonymous profile permanent with those attributes. **If the fetch fails it logs a warning and leaves the profile temporary — the sync call still succeeds** (*"The next sign-in or claim update tries again."*).
- Authentication success, anonymous profile, user **has** a permanent profile: the anonymous identity attributes are reduced with `WithoutAttributesOf` and only fill gaps; a concurrent `ProfileAlreadyLinked` is swallowed with a warning (`isLinkedByAnotherRequest`).
- A claim-update event for a user with no profile: the event carries only the changed claims, so CDD fetches the full user over SCIM, overlays the changed claims and creates the profile. If the user cannot be fetched it creates nothing and answers **404 `ProfileNotFound`**.

`auditTargetOf(profile)` returns `MergedTo.ProfileID` when set, so a sync that lands on a merged-away profile is **audited against the surviving master**.

### Schema sync — `POST /cds/api/v1/profile-schema/sync`

Admin Basic. Body `ProfileSchemaSync{orgHandle, event}`. Accepted events: `POST_ADD_EXTERNAL_CLAIM`, `POST_UPDATE_EXTERNAL_CLAIM`, `POST_DELETE_EXTERNAL_CLAIM`, `POST_UPDATE_LOCAL_CLAIM`, `POST_DELETE_LOCAL_CLAIM`; anything else returns `{"message":"Unknown sync event."}`.

The service refuses an org that **inherits** its identity attributes (`InheritedAttributeReadOnly`, 400, naming the source org), otherwise fetches claims from IS, preserves existing attribute IDs and upserts.

> **A schema sync now purges what IS has dropped.** `UpsertIdentityAttributes` reads `GetStaleIdentityClaimNames` before deleting the stale rows and records an attribute purge for them (§18). It also **cancels** pending purges for attributes IS reports again — *"it owns their values and sends them anew"* — which is the only cancellation path in the purge feature.

The `synced_org` detail was dropped from the schema-sync audit record.

### Admin config sync — `POST /cds/api/v1/config/sync`

New (§5, §9). Admin Basic, sync listener, carries only `cds_enabled`, audited as `admin_config.sync`.

---

## 17. Datasources, Database Schema & Queue

### Five engines

| Type | Driver | Notes |
|---|---|---|
| `postgres` | `lib/pq` v1.10.9 | The reference dialect: every statement is authored in PostgreSQL with `$n` placeholders |
| `sqlite` | `modernc.org/sqlite` v1.53.0 | The **inbuilt** database; `DefaultType` when `datasource.type` is empty |
| `mysql` | `go-sql-driver/mysql` v1.10.1 | Statement overrides |
| `mssql` | `microsoft/go-mssqldb` v1.10.0 | Statement overrides |
| `oracle` | `sijms/go-ora/v2` v2.9.0 | Statement overrides; **21c and 23ai only** |

`go.mod` and `go.sum` have **no commits and no diff** in this range: no driver moved.

**Query layer.** `model.DBQuery{ID, Query, Overrides}` — `Query` is the PostgreSQL text and the fallback for any dialect without an override. IDs are `CDS-<DOMAIN>-<NN>` and permanent: `APP, SCH, UNR, PRF, CON, CKI, CFG, SVC, IDR, SYS`, plus **`JOB`** (the background-job runner) and **`APG`** (the attribute purge) in this range. The registry gained `IRGetBlockingKeyAttributes`, 14 `*BackgroundJob*` entries and 8 attribute-purge entries, and lost `UpdateProfileSchemaAttributeFields` and `IRRepointRejectionPairs`.

**Placeholder rebinding** (`rebind.go`): `$n` → `?` with reordered args (MySQL), `@pN` (SQL Server), `:1…` with reordered args and the trailing `;` stripped (Oracle). The rewriter skips quoted strings and comments, and errors on an unused argument or an argument-less placeholder.

**Runtime dialect fragments**: `LikeOperator`, `JSONEqCondition`, `JSONLikeCondition`, `KeysetCondition`, `RowLimit`, `EncodeStringArray`, and new in this range **`ConsentedToCondition(dbType, profileColumn, statusArgID, categoryArgIDs)`** (all five engines; `"1 = 0"` for an empty category list), which is what lets a filtered listing push consent into SQL (§13). JSON keys are validated against `FilterRegex` before interpolation.

### Engine-specific fixes in this range

**SQL Server — application-data deadlocks** (PR #484). Concurrent writes to *different* profiles were deadlocking on `application_data`. Three statements are now pinned to the `unique_profile_app` index with `FORCESEEK` — `CDS-PRF-04` (read by profile), `CDS-PRF-06` (read by profile and app) and `CDS-PRF-12` (the `MERGE` upsert, now `WITH (HOLDLOCK, FORCESEEK …)`) — because *"FORCESEEK keeps concurrent writes of different profiles off each other's rows."* A guard test parses `mssql.sql` and asserts every `FORCESEEK (<index> (<cols>))` names a real index whose key starts with those columns.

Separately, `GetProfileWithOptions` **no longer discards the error of the application-data read**. A deadlock there rolled the transaction back unnoticed, and the next statement failed with "server does not have an active transaction" — which is not a retryable error, so the request became a 500 instead of a retry.

**SQL Server — blocking-key deadlocks** (PR #432). The previous range had already moved off `MERGE … WITH (HOLDLOCK)` to `INSERT … SELECT DISTINCT … WHERE NOT EXISTS` with a duplicate-key retry loop. That is now gone too: the primary key carries `WITH (IGNORE_DUP_KEY = ON)` and `CDS-IDR-05` is a plain `INSERT … VALUES`. The engine skips the duplicate row silently.

> **This is why `internal/system/database/duplicate.go` was deleted.** `IsDuplicateKey` existed only to drive that retry loop; with the loop, `execBlockingKeyInsert` and `blockingKeyInsertAttempts = 3` all removed, it had no callers. Nothing replaced it in Go — the work moved into the DDL. A new `CDS-IDR-01` override deletes a profile's keys through `idx_blocking_keys_org_id_profile` with `FORCESEEK` and `ROWLOCK`.

**SQL Server — JSON null in filters** (PR #469). A profile whose `traits` or `identity_attributes` was an empty map is stored as the text `null`, and SQL Server's JSON functions **raise an error** on it, so any filter touching such a profile failed. `JSONEqCondition` and `JSONLikeCondition` split their shared MSSQL/Oracle case, and MSSQL now wraps the column: `NULLIF(%s, N'null')` — *"reads an empty map, stored as the text null, as NULL, because SQL Server's JSON functions raise an error on it."* `mssqlLookupStatement` does the same.

**Oracle** — the time-column and parent-cycle fixes are described in §7, where their effect shows.

**Oracle specifics (unchanged).** JSON documents bind as `goora.Blob` and the DSN carries `LOB FETCH=STREAM`, because the driver's default `INLINE` silently truncates a LOB at 32 KB. `traits`, `identity_attributes` and `application_data` are the native `JSON` column type, which is why 19c is unsupported. Strings over 32,000 bytes bind as `goora.Clob`; bools become 0/1; every numeric column reports type `NUMBER`. Because Oracle stores `''` as NULL, ten columns are read back as `""`.

**Batching.** `MaxRowsPerStatement(dbType, paramsPerRow)`: **Oracle → 1**, SQL Server → `min(1000, 2100/paramsPerRow)`, everything else unbounded.

**Error classification.** `IsTransient` covers `driver.ErrBadConn`, `mysql.ErrInvalidConn`, any `net.Error`, SQLite `SQLITE_BUSY`/`SQLITE_LOCKED`, PostgreSQL `40001, 40P01, 55P03, 57P01, 57P03` and class `08`, MySQL `1205, 1213`, SQL Server `1205, 1222`, Oracle `54, 60, 8177, 30006`.

**Pooling.** One `*sql.DB` per datasource in package vars, guarded by a mutex, with a `closed` flag so post-shutdown requests get `ErrDatabaseClosed`. Server defaults: `max_open_conns 100`, `max_idle_conns 25`, `conn_max_lifetime 30m`, `conn_max_idle_time 5m`, `connect_timeout 10s`. SQLite: path `repository/database/cds.db`, `max_open_conns 4`, pragmas `foreign_keys(1)`, `journal_mode(WAL)`, `busy_timeout(5000)`, `_txlock=immediate`, UTC. `resolveServerPoolSettings` refuses a negative value or `max_idle_conns > max_open_conns` and reports every problem in one message. `sslmode` uses PostgreSQL's names everywhere.

**Start-up**: `EnsureDatabase` creates the directory and applies the embedded schema for SQLite; for a server datasource it opens the pool, so an unreachable host fails the start. `openServerPool` pings within the connect timeout and closes the handle on failure.

### Database schema

| Table | Columns |
|---|---|
| `profiles` | `profile_id` PK(36), `user_id`, `created_at`, `updated_at`, `location` *(unused)*, `origin_country` *(unused)*, `list_profile`, `delete_profile`, `traits` JSONB, `identity_attributes` JSONB, `org_id` |
| `profile_reference` | `profile_id` PK, `profile_status`, `reference_profile_id`, `reference_reason`, `org_id`, `reference_profile_org_id` |
| `application_data` | `app_data_id` SERIAL PK, `profile_id` FK CASCADE, `app_id`, `application_data` JSONB, UNIQUE(profile_id, app_id) |
| `applications` | `app_id` PK, `client_id`, `created_at`, `updated_at`, `org_id`, UNIQUE(org_id, client_id) |
| `profile_schema` | `attribute_id` PK, `scope`, `attribute_name`, `display_name`, `value_type`, `merge_strategy`, `application_identifier`, `mutability`, `multi_valued`, `canonical_values` JSONB, `sub_attributes` JSONB, `scim_dialect`, `org_id` |
| `unification_rules` | `rule_id` PK, `rule_name`, `property_name`, `property_id` FK CASCADE, `priority`, `is_active`, `attribute_type` def `PRIMITIVE_EXACT`, `unification_method` def `deterministic`, `match_strength`, `mismatch_strength` *(no default — NULL means derive)*, `created_at`, `updated_at`, `org_id` |
| `consent_categories` / `consent_category_attributes` / `profile_consents` | §13 |
| `profile_cookies` | `cookie_id` PK, `profile_id` FK CASCADE, `is_active` def true |
| `cds_config` | `config`, `value`(500), `org_id`, PK(org_id, config) |
| `org_service_credentials` | `org_id` PK, `client_id`, `client_secret`, `key_id`(64) |
| `organizations` | `org_id` PK, `org_handle` UNIQUE, `org_name`, `parent_org_id`, `primary_org_id`, `status`, `created_at`, `updated_at` |
| `resource_sharing_policy` | `policy_id` PK, `resource_type`, `resource_id`, `owning_org_id`, `initiating_org_id`, UNIQUE(resource_type, resource_id, initiating_org_id) |
| `resource_sharing_policy_target` | `policy_id` FK CASCADE, `target_scope`, `target_org_id`, PK(all three) |
| `blocking_keys` | `profile_id` FK CASCADE, `attribute_name`(128), `key_value`(512), `org_id`, PK(org_id, attribute_name, key_value, profile_id); PostgreSQL: 32 hash partitions; **SQL Server: `IGNORE_DUP_KEY = ON`** |
| `review_tasks` | `id` PK, `incoming_profile_id` FK, `candidate_profile_id` FK, `match_score` DECIMAL(5,4), `status` def PENDING, `match_reason`, `score_breakdown` JSONB, `created_at`, `resolved_at`, `resolved_by`, `resolution_notes`, `org_id`, UNIQUE(incoming, candidate); **+ `idx_review_tasks_candidate (candidate_profile_id, status)`** |
| `rejection_pairs` | `id` PK, `profile_id_1`, `profile_id_2` *(lower ID first)*, `match_score`, `score_breakdown`, `rejected_by`, `rejected_at`, `org_id`, UNIQUE(pair) |
| **`background_jobs`** | **New.** `job_id` VARCHAR(36) UNIQUE, `job_type` VARCHAR(64), `job_seq` INT IDENTITY **PK**, `primary_org_id`, `initiator_org_id`, `status` VARCHAR(16) def `pending`, `payload` TEXT, `progress` TEXT, `attempts` INT def 0, `last_error` VARCHAR(1024), `not_before`, `lease_owner`, `lease_until`, `created_at`, `updated_at`; **+ `idx_background_jobs_lane (job_type, primary_org_id, status, job_seq)`** |
| `profile_unification_modes` / `profile_unification_triggers` | PostgreSQL and SQLite only; still unused by any API |

PostgreSQL-only index features: the `pg_trgm` extension with `idx_profiles_user_id_trgm`, and GIN indexes on `traits`, `identity_attributes` and `application_data->'app_specific_data'`.

### Upgrading from an earlier release

`dbscripts/migrations/` was deleted in the previous range and has not returned: **there is still no in-repo upgrade path**, and a deployment that has not yet migrated must complete the migration **on a v0.7.x release, using that release's scripts**, before upgrading.

> **New for this range:** an existing database has no `background_jobs` table, and nothing creates it automatically on a server datasource. Until an operator adds it from this release's `dbscripts/`, background jobs do not run — which means **deleting a schema attribute leaves its values on every profile**, exactly as before. CDD warns once (§18) and otherwise behaves as the previous release did. An inbuilt-SQLite deployment gets the table from the embedded schema on first start.

### Message queue

`ProfileUnificationQueue` and `SchemaSyncQueue`. Contract: `Start` returns immediately; a handler returning an error means the item was **not** processed and a broker-backed provider leaves it unacknowledged for redelivery; `Close` must return within its context.

**In-memory** (`memory`, the shipped default): a buffered channel of 1,000; `Enqueue` is non-blocking and drops with an error when full; `max(workers,1)` goroutines with panic recovery per consumer and per message; **nothing is redelivered**.

**ActiveMQ** (STOMP, `go-stomp/stomp/v3`): a managed connection with a generation counter and exponential reconnect backoff (2s → 60s, ×2), heartbeats off. Messages are sent **persistent**. The profile consumer subscribes with `AckClientIndividual` and `activemq.prefetchSize` set to the worker count, so there are never more unacknowledged messages than workers; the schema-sync consumer uses `AckAuto`.

> **Sending and consuming now use separate connections** (PR #445). They shared one, so a consumer stall or a reconnect on the consuming side also blocked enqueues.

**Adding a provider**: implement the interface, register in the package's `init()` via `RegisterProfileQueueProvider` / `RegisterSchemaSyncQueueProvider`, and blank-import the package.

---

## 18. Background Jobs, Caching & the Attribute Purge

New in this range. Three things arrived together because the first needed the second and the third needed both: deleting a schema attribute had to delete its data; that work outlives the request; so the product acquired a durable job runner.

### Why it exists

Until this range, deleting a schema attribute removed only its schema row. Its values stayed on every profile that held one — invisible to the schema, still in the database, still returned by reads. The package documentation states the whole feature in one paragraph:

> *"Deleting an attribute removes only its schema row. Its values stay on every profile that holds one, so the delete records an attribute purge, a background job (internal/system/jobs), and the job removes the values, a batch of profiles at a time. Until the job is done, the values are hidden from reads, and an attribute of the same name cannot be created, so that the old values never come back under a new attribute."*

A second, older bug pointed the same way. PR #454 found that a rule change fired its index backfill **under the request's context** — which ends when the handler returns — so *"every job failed at its first query with `context canceled`."* Work that outlives a request needs somewhere to live that is not a goroutine.

### The job runner — `internal/system/jobs`

A job is a row of `background_jobs`. Every node runs the same runner and they coordinate through the table.

| Constant | Value | Meaning |
|---|---|---|
| `Check` | 30s | How often a node looks for work |
| `Lease` | 2m | How long a node holds a job without renewing |
| `MaxAttempts` | 10 | Failed runs before a job stops as `failed` |
| `firstRetryDelay` → `maxRetryDelay` | 30s → 30m | Doubling backoff between attempts |
| `MaxBatch` | 100 | Jobs of one lane taken by one run |
| `DoneRetention` | `2 × Check` (60s) | How long a `done` job is kept |
| `maxErrorLength` | 1024 | Bounds `last_error` to its column |

Statuses are `pending`, `running`, `failed`, `done`. A job is **claimed under a lease**, so one node at a time works on it and another takes over when the lease ends. Progress is stored as it goes, so a run that stops **resumes where it stopped**.

Each job type's handler declares whether its jobs run in parallel or in order (`Ordered() bool`). An ordered type forms **one lane per tree**: the runner starts at the lane's oldest pending job and takes the pending jobs after it into the same run as a batch. A job recorded *during* the run stays pending and starts the next batch.

`DoneRetention` is `2 × Check` for a specific reason: each node reads the jobs once per check, so after twice that every node has seen the job end and dropped what it kept in memory for it. The attribute purge relies on exactly this — it holds the attribute name until no node hides its values any more.

Two job types are registered:

| Type | Handler | Ordered? |
|---|---|---|
| `attribute_purge` (action `purge_attribute_values`) | `internal/system/workers/attribute_purge_worker.go` | No — purges of different attributes are independent |
| `blocking_index_reconcile` (actions `reconcile_blocking_keys`, `rebuild_blocking_keys`) | `internal/unification_rules/reindex` | **Yes** — index operations on one tree must not race |

**When the table is missing.** `jobs.Available(ctx)` probes for it outside any transaction (*"on PostgreSQL, a failed statement aborts the transaction it runs in"*), re-checking every `recheckMissingTable = 30s` until found, then never again — so jobs start soon after an operator creates the table, with no restart. Until then CDD warns once:

> *"The background_jobs table is missing, so background jobs do not run, and the values of deleted schema attributes stay on the profiles. Create it from the dbscripts of this release."*

and every path degrades to the previous release's behaviour: a delete records no purge and leaves the values, nothing is hidden from reads, and a name can be reused immediately. The rule reindex keeps one fallback — a change to an org's **own** rules reconciles in memory under a package mutex, *"as it did before the jobs"* — while a change that reaches other organizations records nothing.

### The attribute purge — `internal/profile_schema/purge`

**Recorded** in the same database transaction as the delete, then `jobs.Wake()`. Two triggers:

- `DELETE /profile-schema/{scope}/{attrID}` → `deleteAndPurge`.
- The IS schema sync, for identity attributes IS no longer reports (§16).

Scope is `scope.Subtree` — the deleting org and every org below it — and each delete gets **its own** job: *"A purge never merges into another: each delete has its own."*

**What it does**, per organization in the subtree:

- 500 profiles per batch (`attributePurgeBatchSize`), a 50ms pause between steps *"so that a purge never crowds out other work"*, progress saved per batch, a progress log every 100,000 profiles.
- Removes the dotted path from `profiles.traits` or `profiles.identity_attributes`, or from `application_data.app_specific_data` for the task's application only. `remove` recurses into nested objects **and into each object of an array**.
- Deletes the identity-resolution blocking keys of each purged attribute (`DeleteBlockingKeysByAttribute`), once per org before the batches.
- **An organization that itself defines an attribute of the same name — its own, or one shared to it — keeps its values and is skipped for that name.**
- Each changed profile is rewritten in **its own transaction under the profile's reference lock**, the same lock the writes and merges take, so the purge never overwrites a concurrent change.

**Cancellation** is used only for identity attributes IS reports again, *"it owns their values and sends them anew"*. Cancelled names are removed from the job's `attribute_names`; if none remain the row is deleted. A running purge notices mid-flight: every per-profile transaction re-reads the task under the job lock and returns `ErrTaskStopped` if the job is gone or no name is left — *"the cancel waits for the profile in progress, and no profile loses a value once the cancel has committed."* A `done` job is never cancelled.

### Hiding values while a purge is pending

Between the delete and the end of the job, the values are still in the database. They are hidden from every read.

Each node keeps an in-memory map of org → pending attributes, **replaced on every runner check** from the pending, running and failed jobs. So a delete on one node reaches other nodes' reads within one `Check` (30s). An org whose schema cannot be read hides **every** attribute of the purge — *"hiding a value for a while is safer than showing one that is being removed."*

`HidePendingPurges(orgID, profile)` deep-copies and strips. It is applied in `filterProfileForCaller` (so `GET`, `PUT`, `PATCH` and the cookie branch of `POST /profiles`), in fuzzy search results, and in listings.

**Filters are handled separately, and more bluntly.** If any `filter` or `fuzzyFilter` term tests a pending attribute, `GET /profiles` returns **200 with an empty result** rather than matching on hidden values. `application_data.<key>` and `application_data.*.<key>` are treated as testing that attribute of every application.

**Name reuse is blocked.** Creating or renaming an attribute to a name with a pending purge is **409 `CDS-13007`** — *"The values of a deleted attribute of this name are still being removed."* `IsPending` counts jobs that are pending, failed, **or done within `DoneRetention`**, so the name stays blocked for about a minute after the purge finishes, until no node hides the old values any more.

> **Two operational consequences worth stating.** A purge that exhausts `MaxAttempts` ends `failed` — and a failed job **keeps hiding the values and keeps blocking the name, indefinitely**. That is the safe direction (never show a value that is being removed) but it is not self-healing, and `background_jobs.last_error` is the only place the reason is recorded. Second, on a database with no `background_jobs` table none of this happens at all: the delete behaves exactly as it did in the previous release.

### The blocking-index reconcile — `internal/unification_rules/reindex`

The second job type, and the replacement for the backfill goroutines that used to run from the rule handler.

`reindex.Start()` registers the job type and **five change hooks** — one on the rule service, and four more only when `organization_management.enabled`: sub-org status change, org-access change, sharing-policy change, schema change. Each hook maps the change to a `scope.Scope`:

| Change | Scope |
|---|---|
| A rule changed | `Self`, or `Subtree` when the rule is shared |
| A sub organization's status changed | `Self` |
| Org access or a sharing policy changed | `Below` |
| The schema changed | `Below` |

`planOrg` compares the attributes that actually have blocking keys (`GetBlockingKeyAttributes`, a new store call) against the attributes the active rules need, and produces a `Plan{Remove, Rebuild, Add}`. An **inactive** organization gets an empty desired set — all its keys are removed. `activeRules` reproduces the resolution worker's own defaults and applies `AsExactMatching` when fuzzy matching is off, so the index matches what the matcher will actually do.

Resume is careful about a specific trap. `jobs.WalkOrgs` walks organizations sorted **in Go, not by database collation**, and saves the next org after each one. Within an org, `OrgState{Redo []string}` records attributes whose indexing had started, because *"a backfill that stops leaves some keys of its attribute, which look like a complete index"* — a resumed run re-indexes those rather than trusting them. Every step is idempotent.

The enqueue itself runs **synchronously inside the request** under a 10-second timeout, *"so a server that stops after the request lost no change"*; on failure it retries up to 3 times with a doubling one-minute delay, and then logs that *"the tree is not reconciled until its next change."*

A separate, smaller mechanism handles the in-process index work that remains: `internal/system/workers/index_jobs.go` runs index jobs under a lifecycle of their own rather than the request context, serialised **per (orgID, attributeName)** so that an off-then-on toggle of a rule cannot have the removal delete the backfill's keys, and drops a waiting job on shutdown.

---

## 19. Logging, Audit & Observability

Three streams, distinguished by the `log_type` field: **`app`**, **`access`**, **`audit`**.

### Framework

`slog`-based, with an `atomic.Pointer[handlerRef]` and a `slog.LevelVar` so `Configure` replaces the handler for every derived logger, and an `RWMutex` keeping a write out of a just-closed file. Formats `text` and `json`; timestamps `2006-01-02T15:04:05.000Z` in UTC. **With no destination enabled, a stream falls back to the console** — a configuration mistake cannot silence logging.

Field keys: `log_type`, `component`, `correlation_id`, `org`, `error`, `profile_id`, `user_id`. `log.Mask` keeps only the first and last rune; a value of ≤3 runes is masked entirely. `log.MaskedString(key, value)` is the helper for personal data *"when the record must show that a value was present."*

`rollingfile`: rotates daily and at `max_size_mb` (default 10, 20 backups); the active file keeps its name — **now `cdd.log`** (PR #471) — and rotated files become `cdd-2026-12-01.1.log`; directory mode 0750, file mode 0640; one `Write` is one record, never split across files.

`validateLogConfig` refuses `log.outputs.file.name` at the top level, refuses a path rather than a bare file name in a type's `file.name`, and **refuses any audit format other than `json`**.

### Access log

Fields: `method`, `path`, `protocol`, `status`, `bytes`, `duration_ms`, `client_ip`, `user_agent`, plus `error_code` when one was recorded. `/v1/health` and `/v1/ready` are skipped unless the status is ≥ 400. `client_ip` is the **TCP peer**, deliberately not a forwarded header.

### Audit log

`SchemaVersion = 1`. One JSON line per record: `log_type`, `schema_version`, `id` (UUID), `time`, `event`, `action`, `correlation_id`, `org{handle,id}`, `actor{type,id}`, `target{type,id}`, `outcome{result,reason,status}`, `client{ip,user_agent}`, `details`.

`result` ∈ `succeeded | denied | failed`; reasons `unauthenticated` (401), `forbidden` (403), an error code, `server_error` (≥500), `client_error`. IDs are cut at 128 characters, detail strings at 256; HTML escaping is off and the record is written in one `Write`.

**Only operations that change data are audited.** Actions: `create`, `update`, `delete`, `sync`, `link`, `merge`, `resolve`. **32 events over 14 target types** — `profile`, `profile_consent`, `profile_schema`, `profile_schema_attribute`, `profile_schema_sharing_policy`, `unification_rule`, `unification_rule_sharing_policy`, `consent_category`, `admin_config`, `review_task`, `organization`, `organization_tree`, `organization_access_policy`, `service_credentials`.

**Changes in this range:**

- **`client_id` was removed from the audit actor** (PR #473). The record now carries `actor{type, id}` only. Combined with the username exclusion already in place, a user actor is identified by the token `sub` alone.
- **The client block is recorded only for a public TCP peer** (`f83d667f`, via the new `httpmw.PublicAddress`). A private, loopback, carrier-NAT or otherwise special-purpose peer *"is a proxy, an ingress, or a load balancer, not the client"*, so recording it was recording infrastructure as if it were a person. The user agent is recorded only together with the address. `httpmw` holds 15 special-purpose v4/v6 prefixes for the test.
- **The organization is named by ID when CDD knows it**, and by handle only when it does not — for example a request to a handle CDD has never seen. `audit.OrgIDOf` is a hook set by the server, so the audit package still imports no domain package.
- `profile_schema.delete` is gone with the bulk-delete endpoints; **`admin_config.sync`** is new.
- The `synced_org` detail was dropped from the schema-sync record.
- Audit recording is gated on `shouldRecord()`, read under the current configuration's lock.

### What is deliberately not logged

- **Profile attribute values** — no attribute values in audit records, and PR #418 extended the same discipline to the application log: user IDs, cookie values and attribute values are kept out of the profile and consent handlers' records above DEBUG.
- **User names** — the audit actor carries `sub`, never a username; `reqctx` does not store one.
- **Client identifiers of the actor** — removed this range.
- **Token scope strings** — the scope check is DEBUG and names only the operation.
- **Private client addresses** — not recorded at all, rather than recorded misleadingly.
- Tokens and request bodies never appear in an audit record.
- The SCIM user fetch scrubs the request URL from its errors, because the URL carries the user ID.

The package documentation remains explicit that records still carry IDs, client IP and user agent, which **can identify a person** — so the audit log is personal data and should be handled as such.

---

## 20. Deployment, Packaging & Configuration

### The on-premises pack

`cmd/cdd/main.go` is `os.Exit(cli.Main(os.Args[1:]))`. **`cli.commands()` still returns exactly one command: `start`.** `cdd help`, `-h`, `--help` and no arguments print usage and exit 0; an unknown command exits 2.

**`cdd start` takes exactly one flag, `--debug`**, whose help reads: *"log at DEBUG level. `--debug PORT` also runs CDD under Delve, listening on 127.0.0.1:PORT for a debugger to attach; needs dlv on PATH"*. Bare `--debug` sets `LOG_LEVEL=DEBUG` before secrets are loaded, so the file cannot override it. No positional arguments are accepted. There is deliberately no `stop`, `status` or background mode.

> **Running a pack under a debugger** (PR #458, `internal/cli/delve.go` + `delve_run.go`, with `docs/guides/debugging.md`). `--debug <port>` re-execs CDD under Delve: `dlv exec <exe> --headless --listen=<addr> --api-version=2 --accept-multiclient --continue -- <startArgs>`. The port is refused if something already listens on it, and the listener binds to **loopback only**. `resolveDelve` looks for `dlv` on `PATH`, then `<CDD_HOME>/tools/dlv`, then `GOBIN`/`GOPATH/bin`, and finally `go install github.com/go-delve/delve/cmd/dlv@v1.27.2` into `<CDD_HOME>/tools`. `delve_run.go` supervises Delve as a child, polling `RPCServer.State`, stopping it with `Detach{Kill:true}`, forwarding `SIGINT`/`SIGTERM`/`SIGHUP` and killing it if it will not exit. `bin/start.sh --debug 2345` and `bin\start.bat --debug 2345` are documented in the pack.

`home()` resolves `CDD_HOME`, then the pack root derived from the executable (`<home>/bin/cdd` → `<home>`, symlinks resolved), then the working directory if it holds `repository/conf/deployment.yaml`. The address is checked before anything else — without the check *"the process that cannot bind exits, while whatever already holds the port answers the readiness probe, and the start looks like it worked."* `repository/conf/secrets.env` is then loaded into the environment (an already-set variable wins), the certificate is checked, and `server.Run` is called.

**The default certificate.** `distribution/default-cert.sh` extracts Identity Server 7.3.0's `wso2carbon` pair from the pinned `product-is` v7.3.0 keystore, and now also writes `client_trust_store.pem` (a copy of `server.crt`, mode 644) for the sync port. `internal/system/certs` pins the fingerprint `2BA361A0…9712` and CDD warns once at start: *"CDD is using the default certificate the pack ships with. Its private key is in every Identity Server 7.3.0 download: replace it before this deployment carries real traffic."*

**Pack naming changed** (PR #472). The Makefile now splits `PRODUCT_NAME ?= choreo-cdd` from `RUNTIME_NAME = cdd`:

| | before | after |
|---|---|---|
| zip | `cdd-<os>-<arch>-<version>.zip` | **`choreo-cdd-<os>-<arch>-<version>.zip`** |
| folder inside the zip | `cdd-<os>-<arch>-<version>/` | **`choreo-cdd-<version>/`** — no platform |
| runtime binary | `bin/cdd` / `bin/cdd.exe` | unchanged |
| `updates/product.txt` | `cdd-<os>-<arch>-<version>` | `choreo-cdd-<os>-<arch>-<version>` — still names the platform |

Because every platform now shares one root folder name, `_dist_one` stages each platform under its own work directory before zipping. `check-pack.sh` derives the root by stripping the platform from the pack name, and gained a new failure for *"entries outside $root/"*. The install snippet in the release notes shortened accordingly (`cd /opt/choreo-cdd-<version>`).

**Pack layout**:

```
bin/cdd[.exe]  bin/start.sh  bin/start.bat
repository/conf/deployment.yaml
repository/conf/secrets.env          (mode 600, every value empty)
repository/database/
repository/dbscripts/*.sql
repository/resources/security/{README.md, server.crt, server.key, trust_store.pem, client_trust_store.pem}
updates/product.txt
version.txt  LICENSE.txt  README.md   (the pack's own, @VERSION@ substituted)
```

`distribution/pack-config.sh` rewrites **only the packed** `deployment.yaml`: `datasource.type: "sqlite"` (block-scoped so `message_queue.type` is untouched) and `tls.cert_dir: "repository/resources/security"`, asserting both afterwards — so **an extracted pack starts on the inbuilt database with no external dependency**. `distribution/check-pack.sh` runs on every PR and on release, verifying the required paths (now including `client_trust_store.pem`), the platform entry points, the SQLite default, that `secrets.env` carries no value, that the README has no unfilled `@VERSION@`, and that `updates/product.txt` matches the pack name.

The pack README documents the Identity Server's `[customer_data_service]` block, now with **`sync_url = "https://localhost:8901"`** beside `server_url`.

### The Helm chart — deploying on Kubernetes

> **New in this range** (PR #485, `cc42af8f`, ten files under `install/helm/`). This is the second supported way to run CDS. The pack above is an operator extracting a zip onto a host; the chart is CDS as a Kubernetes workload. Nothing in the Go source distinguishes the two — the chart's only lever is the `deployment.yaml` it renders and the environment it injects.

`install/helm/` was **removed in an earlier range and is now back**, rebuilt from scratch. Treat any memory of the old chart as void.

| Path | What it holds |
|---|---|
| `Chart.yaml` | `name: customer-data-service`, `version: 1.0.1`, `appVersion: "1.0.0"`, `apiVersion: v1` |
| `values.yaml` | Every setting, under `cloud.deployment.cds`, `cloud.service` and `cloud.ingress` |
| `conf/deployment.yaml` | The CDS `deployment.yaml` as a Helm template, rendered from the values |
| `templates/cds-deployment.yaml` | The Deployment |
| `templates/config-map.yaml` | `cds-config`, holding the rendered `deployment.yaml` |
| `templates/secret.yaml` | `cds-env-secret`, the eleven credentials as environment variables |
| `templates/service.yaml` | `cds-service`, ClusterIP, public port and sync port |
| `templates/ingress.yaml` | Two Ingress objects — health/readiness, and the organization APIs |
| `templates/hpa.yaml` | The HorizontalPodAutoscaler |
| `templates/pdb.yaml` | The PodDisruptionBudget, rendered only when `replicas > 1` |
| `README.md` | Install, prerequisites, the sync port, `helm lint` / `helm template` |

**Note the two version numbers.** `Chart.yaml` carries `version: 1.0.1` (the chart's own revision, bumped by its release workflow) and `appVersion: "1.0.0"` (the CDS release it deploys). The container tag defaults to `appVersion`, so the chart and the product version intentionally drift apart.

#### How configuration reaches the process

Three paths, and it matters which is which:

1. **`conf/deployment.yaml` → ConfigMap → file.** The chart renders `conf/deployment.yaml` through `tpl` into the `cds-config` ConfigMap, which is mounted with `subPath: deployment.yaml` at `/app/repository/conf/deployment.yaml`, read-only. Because it is a `subPath` mount of a complete file, **it replaces the shipped configuration wholly** — any key the chart does not render falls back to the Go built-in default, not to the value in `config/repository/conf/deployment.yaml`.
2. **`secrets` → Secret → environment.** `templates/secret.yaml` writes eleven keys into `cds-env-secret`, pulled in with `envFrom`. The rendered `deployment.yaml` refers to them as `${AUTH_SERVER_CLIENT_ID}`, `${DB_PASSWORD}`, `${SERVICE_CREDENTIALS_ENCRYPTION_KEY}` and so on, so the credentials never appear in the ConfigMap.
3. **TLS material → a secret the chart does not create.** The pod mounts `customer-data-service-keys`, which **must already exist in the release namespace**, keyed by the filenames `cloud.deployment.cds.tls` names. `client_trust_store` is mounted only when `config.sync.requireClientCert` is true.

Both the ConfigMap and the Secret are hashed into pod annotations (`checksum.cds.conf`, `checksum.cds.secret`), so a configuration change rolls the pods rather than leaving them running on stale values.

**Every key the chart renders was checked against the `yaml` tags in `internal/system/config/config.go` and `internal/cli/runtime.go`. They all resolve**, with one exception:

> **`tls.client_cert` is dead config.** `values.yaml` ships `client_cert: "wso2carbontls.cer"` and `conf/deployment.yaml` renders it. The key binds to `TLSConfig.IdentityServerPublicKey`, which is **declared in the struct and read by nothing in the tree**. The previous range deliberately removed this key from the shipped `deployment.yaml` (§20, "Configuration changes"); the chart reintroduces it. It is harmless — but the file it names is never mounted into the pod, so anyone who concludes from `values.yaml` that the chart does client-certificate authentication to the Identity Server will be wrong twice over.

#### Where the chart's defaults differ from the pack's

This table is the practical value of the chart. Everything in it is a deliberate container-shaped choice, not an oversight:

| Key | Pack ships | Chart ships | Why |
|---|---|---|---|
| `addr.host` | `127.0.0.1` | **`0.0.0.0`** | The kubelet's probes and the service reach the pod from outside its loopback |
| `addr.port` / `sync.addr.port` | `8900` / `8901` | `8900` / `8901` (`containerPort`, `syncPort`) | Unchanged |
| `datasource.type` | `postgres` (pack rewrites to `sqlite`) | **`postgres`, and only postgres** | SQLite is not shared storage; the README says more than one replica requires PostgreSQL |
| `datasource.sslmode` | `disable` | **`require`** | |
| `datasource.postgres.*` | commented out | **`max_open_conns: 100`, `max_idle_conns: 25`, lifetime 1800s, idle 300s, connect timeout 10s** | Per-pod pool bounds, which the pack leaves to the operator |
| `tls.cert_dir` | `/etc/certs` (pack rewrites to `repository/resources/security`) | **`/app/repository/certs`** | The mount point of the TLS secret |
| `identity_resolution.unification_workers` | commented out | **`5`** | |
| `log` | console + file, file off; access and audit on | **console only** — `log.outputs.console.format` and `log.app.level` are the only keys rendered | The container runs `readOnlyRootFilesystem: true`; there is nowhere to write a log file |
| `cache` | the four named caches | the same four, passed through with `toYaml` | |
| `message_queue.type` | `memory` | **`memory`** — with `replicas: 2` | See the risk in §22 |
| `idp.include_identity_claims` | `false`, explicit | **not rendered at all** | Falls to the Go zero value, `false` — same behaviour, but the chart gives no way to turn it on without editing `conf/deployment.yaml` |

> **The logging default is correct, and worth understanding rather than "fixing".** `log.outputs.console.enabled`, `log.access.enabled` and `log.audit.enabled` are all `*bool` in `LogConfig`, so an absent key means *the built-in default*, not *false*: console on, file off, access on, audit on. The chart's three-line `log` block therefore yields all three streams on the console in the configured format — which is exactly what a container wants, and which is why **the audit log is not silently lost** on Kubernetes despite the chart never mentioning it. Anyone tempted to add `audit.enabled: true` to the chart should know it would change nothing.

#### The Deployment

`replicas: 2` by default. Rolling update, `maxSurge: 1`, `maxUnavailable: 0`, `minReadySeconds: 30`, `progressDeadlineSeconds: 300`. `terminationGracePeriodSeconds: 30` is set deliberately **above** `config.shutdown.gracePeriodSeconds: 25`, so the application finishes its own graceful shutdown (§19) before SIGKILL — the values file says so in a comment, and the relationship is the only one in the chart that must not be inverted.

Security context, which is unusually complete for a WSO2 chart: `runAsUser: 10001`, `runAsGroup: 10001`, `runAsNonRoot`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities: drop: [all]`, `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false`. `appArmorProfile` is left **empty on purpose**, with the reason in the values file: a node without AppArmor rejects such a pod and the deployment then spins creating new ones, so it is opt-in for clusters where every node runs it.

Scheduling: a *preferred* (not required) pod anti-affinity on `topology.kubernetes.io/zone`, weight 100.

Probes are HTTPS against the public container port — `/cds/api/v1/health` for liveness, `/cds/api/v1/ready` for readiness, both `initialDelaySeconds: 20`, `periodSeconds: 10`. The readiness probe carries `timeoutSeconds: 5` with a comment explaining why it is set at all: the readiness query runs inside the probe request, so the probe timeout is its only bound, and Kubernetes would otherwise default it to one second.

Resources: requests **equal** limits at `256Mi` / `250m`, which places the pod in the Guaranteed QoS class.

The image is assembled as `{dockerRegistry}/{imageName}` and then **pulled by digest when `digest` is set and by tag otherwise**, the tag defaulting to `Chart.AppVersion`. `imageName` defaults to `wso2/customer-data-directory` and is `required` — a template error, not a silent empty image, if it is cleared.

#### Service, ingress and the sync port

The service exposes two ports: `servlet-https` (8900) and `sync-https` (8901). **No ingress routes to the sync port**, which is the whole point of the listener split the previous range introduced (§5, §6): the four machine-to-machine sync endpoints are reachable only from inside the cluster. The chart's README gives the Identity Server side of it:

```toml
[customer_data_service]
sync_url = "https://cds-service.<namespace>.svc:8901"
```

Two Ingress objects, both NGINX, both `backend-protocol: HTTPS` and `force-ssl-redirect`:

- **`cds-health`** — exact paths `/cds/api/v1/health` and `/cds/api/v1/ready`.
- **`cds-tenant`** — the regex path `/t/.*/cds/api/v1/.*`, `pathType: ImplementationSpecific`.

Note what this does and does not expose. The organization-scoped API shape is routed; **the `/o/{org_id}` sub-organization path shape (§5, §7) is not matched by either rule.** A B2B deployment that relies on sub-organization routing through this ingress will need a third rule.

Rate limiting is off by default and, when enabled, emits an NGINX `limit_req` `configuration-snippet` annotation. The README is unusually careful here, and correctly so: the chart does **not** create the `limit_req_zone`, the controller rejects snippet annotations unless `allow-snippet-annotations` is on, and from ingress-nginx 1.12 it also rejects them unless `annotations-risk-level` is `Critical`. Three separate preconditions, none of them the chart's to satisfy.

#### Autoscaling

The HPA targets 75% on **both** CPU and memory, `minReplicas` tied to `cloud.deployment.cds.replicas` (2) and `maxReplicas: 3`. The PDB renders only above one replica and sets `minAvailable: "50%"`.

> **Memory-based autoscaling against a Guaranteed pod deserves a second look.** Requests equal limits at 256Mi, and the in-memory caches (§18) and, by default, the in-memory queue all live inside that 256Mi. A cache filling up is normal steady-state behaviour, not load — but it raises memory utilization, which is a scale-up signal here. Scaling out on it adds pods with cold caches rather than relieving anything. Nothing in the range suggests this was measured; §22 already records that the cache and worker paths are unbenchmarked.

#### Releasing the chart

`.github/workflows/helm-chart-releaser.yml` runs on pushes to `main` that touch the chart, and on `workflow_dispatch`. It guards against its own commit — `if: github.event_name != 'push' || !startsWith(github.event.head_commit.message, 'Update Chart version to - ')` — which is what `eb778209`, the current HEAD, is. `.github/workflows/utils/helm-release-builder.sh` does the work, and a second job updates the chart version in the dev environment repository, refusing to write unless the target deployment file names `wso2/identity-customer-data-service`.

Chart releases are tagged on a line of their own, and `update-deployment-versions.yml` was amended in this range to keep them out of the product's: its `git describe` gained `--exclude '*-helm'`, so a chart tag can no longer be mistaken for the newest product tag. That one-character-class change is **the only edit in the range to a file that existed before it**, apart from `version.txt` and `codecov.yml`.

### The Wayfinder sample

> **New in this range** (PR #525, `2e652a6d`, 38 files under `samples/apps/wayfinder-sample/`). The first runnable end-to-end demonstration of CDD in the repository, and the only place in the tree where the product's core promise — a guest becomes a known customer without losing what they did as a guest — is shown rather than described.

Wayfinder is a small travel site: an **Express backend** and a **React/Vite frontend**, Node.js 22.12 or later. Visitors browse destinations and save trips as guests; when they sign in with WSO2 Identity Server, CDD unifies the guest profile with the account profile and the saved trips survive the transition. It also exercises consent, recommendations, a separately-consented newsletter and — behind a flag — fuzzy email matching and the review queue.

**The architectural point the sample makes is that the backend holds everything.** Every token and client secret stays server-side; the browser never sees a CDD credential. `backend/src/cdd.js` is a client-credentials CDD client with a cached token, single-flight refresh, one 401 retry on a stale token, and a 10-second timeout per call.

#### What it exercises, and whether it matches the code

Every path and payload below was checked against the route registrations in `internal/system/services/` and the models in `internal/*/model/`. **All of them match the Go source at HEAD.**

| Sample call | Registered at | Shape |
|---|---|---|
| `POST /profiles` (empty body) | `profile_service.go` | Creates the temporary (guest) profile |
| `GET /profiles/{id}` ± `consentCategoryId` | `profile_service.go` | Consent-filtered read (§13) |
| `PATCH /profiles/{id}?consentCategoryId=` | `profile_service.go` | |
| `GET /profiles?filter=user_id eq {id}` | `profile_service.go` | Then re-filters client-side on exact `user_id` |
| `POST /profiles/link` `{profile_id, user_id}` | `profile_service.go:49`, audit-wrapped `audit.ProfileLink` | Matches `profile_api.go:29-30` |
| `GET` / `PUT /profiles/{id}/consents` | `profile_service.go:57-58` | Array of `{category_identifier, is_consented}` — matches `profile.go:73,75` |
| `GET /consent-categories` | `consent_service.go:45` | |
| `GET /identity-resolution/review-tasks` | `identity_resolution_service.go:45` | |
| `POST /identity-resolution/review-tasks/{id}/resolve` `{decision, notes}` | `identity_resolution_service.go:46` | Matches `review_task.go:51-52` |

Two details in the sample are worth reading as documentation of CDD's semantics, because they encode behaviour this document states elsewhere in prose:

- **`setConsent` reads the whole consent list, merges, and writes it back under a per-profile lock** — with the comment *"CDD replaces the whole consent list, so merge with what is there to keep other categories intact."* `PUT /profiles/{id}/consents` is a replace, not a merge (§13). The sample's `withLock` serializes overlapping read-modify-write calls for one server process, and says so — it is not a distributed lock.
- **Error bodies are discarded except for the code** — *"Error bodies can contain another profile's data, so keep only the code."* That is the correct reading of §11's merge-case errors.

The runtime application requests seven scopes (`internal_cds_profile_create|view|update|link`, `internal_cds_profile_consent_view|update`, `internal_cds_consent_category_view`); the review path uses a **separate machine-to-machine application** with three (`internal_cds_identity_resolution_view|update`, `internal_cds_profile_view`). Two applications rather than one, so the review credentials cannot act on profiles.

#### Setup, and what it touches

`npm run setup` registers the applications and CDD resources the sample needs against a live Identity Server, using exported admin credentials, and writes them to `backend/.env`. It is idempotent and, in its own words, *"changes only resources it created"* — with two declared exceptions, both reversed by `npm run cleanup`:

- `--enable-self-signup` flips an **organization-wide** setting.
- `--fuzzy-matching` adds a fuzzy rule on the email address (unless the org already has one), two more applications, and the **Review administrator** / **Review viewer** roles.

Fuzzy matching additionally requires `identity_resolution.fuzzy_matching_enabled: true` in CDD's own `deployment.yaml` — which both the pack and the chart ship as `true` (§20, §22). Setup **refuses `--fuzzy-matching` unless the app and CDD are both on localhost**, with the reason stated plainly: email matching can merge real profiles. Cleanup removes the applications, roles, API resource and matching rule, turns the flag off, and *lists but does not delete* users, profiles, profile attributes and consent categories.

The default base URLs are `https://localhost:9443` (IS) and `https://localhost:8900` (CDD), overridable with `IS_BASE_URL` / `CDD_BASE_URL`, and the organization path used is `/t/carbon.super/cds/api/v1`. `NODE_EXTRA_CA_CERTS` is documented for the pack's self-signed default certificate — and the CDD client turns a certificate failure into the actionable message *"The certificate of CDD is not trusted. Set NODE_EXTRA_CA_CERTS and restart."* rather than a stack trace.

The **Developer view** in the header shows every CDD call the backend made, with method, path, status and latency, and the profile as CDD returned it. For anyone learning the API this is a better artifact than the OpenAPI spec, which §22 notes has drifted.

#### Releasing a sample

`.github/workflows/app-samples-release.yml` is `workflow_dispatch` only. `distribution/package-app-sample.sh` reads the version from the sample's own `package.json` (refusing anything but `X.Y.Z` without leading zeros), archives the folder from git at HEAD, adds `LICENSE`, **rewrites the README's repository-relative links to absolute GitHub URLs** so they survive extraction, and zips it as `sample-app-wayfinder-<version>.zip`. The sample is at `0.1.0`. `codecov.yml` gained `samples/**` to its ignore list, so sample code does not move the coverage targets.

> The sample links out to `docs/guides/on-prem-installation.md` and `docs/concepts/profiles.md#cookies-and-session-tracking`; both exist and the anchor resolves. **The link is one-way** — nothing under `docs/` points back at the sample. §22.

### Build and release

`make build` → `go build -o target/.build/cds ./cmd/server` (the compile check and what the Dockerfile copies).
`make dist` → one pack per platform: `linux/amd64`, `linux/arm64`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`, all `CGO_ENABLED=0` cross-compiles of `./cmd/cdd`, each zipped with `.sha256` and `.md5`. No Makefile target was added or removed in this range.

| Workflow | Purpose |
|---|---|
| `pr-builder.yml` | Go 1.26.10. Jobs: `build` (build, `make check-licenses`, `make dist`, `check-pack.sh`, release-notes preview), **`license-headers`** (new), `lint` (golangci-lint v2.14.0, `--new-from-rev` the PR base), `test` (PostgreSQL integration), `sqlite-test` (unit coverage + codecov, then SQLite integration), `mq-test` |
| `release.yml` | `workflow_dispatch`: `version`/`bump_type`, `prerelease` (**default true**), `change_list`, `run_testgrid`. Resolves and validates `vX.Y.Z[-PRERELEASE]`, refuses an existing tag, writes `version.txt`, builds, tags, generates the change list, publishes with the artifacts |
| `testgrid.yml` | One tickbox per database — `postgres`, `sqlite`, `mysql`, `mssql2022`, `mssql2019`, `mssql2017`, `oracle21c`, `oracle23ai`, all default true — plus a validated test-name filter; `fail-fast: false`, 30-minute timeout |
| `dependency-validation.yml` | Validates `go.mod`/`go.sum` against `wso2/engineering-governance`; comments APPROVED/UNAPPROVED and **blocks** |
| `helm-chart-releaser.yml` *(new)* | Pushes to `main` touching `install/helm/**`, plus `workflow_dispatch`. Skips its own `Update Chart version to - ` commits; runs `utils/helm-release-builder.sh`; a second job writes the chart version into the dev environments, refusing a deployment file that does not name `wso2/identity-customer-data-service` |
| `app-samples-release.yml` *(new)* | `workflow_dispatch` only. Builds a sample with Node, packages it with `distribution/package-app-sample.sh`, uploads the artifact, ensures the release tag and publishes a GitHub release — `Wayfinder sample v<version>` |
| `pr-labels.yml`, `update-deployment-versions.yml` | Label propagation; CI tag bump. **`update-deployment-versions.yml` changed in this range**: its `git describe` gained `--exclude '*-helm'`, so a Helm chart tag is no longer mistaken for the newest product tag |

Two workflows were **added** in this range (`helm-chart-releaser.yml`, `app-samples-release.yml`) and `update-deployment-versions.yml` had one line changed. No job was added, removed or renamed inside any pre-existing workflow.

**Two different licence checks, easily confused:**

- **`make check-licenses`** — unchanged. A *third-party inventory* check: `distribution/check-licenses.sh` runs `go list -deps` per platform for `./cmd/cdd` and diffs `path@version` against the `module` lines of `LICENSE.txt`, failing in both directions. Runs in `build` as "Check the third-party licenses".
- **The `license-headers` job** — new. An inline job in `pr-builder.yml` checking that each file a PR **adds or changes** carries the Choreo Labs header, matched against `^Copyright \(c\) ([0-9]{4}|\(([0-9]{4})-([0-9]{4})\)), Choreo Labs LLC\. \(https://choreolabs\.com\)\.$` plus an expected body. It covers `*.go`, `*.sh`, `*.bat`, `*.yml`, `*.yaml`, `*.sql`, `Dockerfile` and `Makefile`, skips `/testdata/`, and handles `/* */`, `#`, `--` and `rem` comment markers. The convention: a file created this year carries `2026`; one created earlier and changed since carries a parenthesised range, `(2025-2026)`.

> The header check took three PRs to settle: #440 added a standalone workflow plus a script, #443 deleted both and folded the check into PR Builder, #466 re-created the workflow and then folded it in again. At HEAD there is no `license-headers.yml` and no `scripts/` directory — the logic is inline in `pr-builder.yml`.

Codecov: project and `backend-unit` targets 60%, patch 80%, ignoring `test/**`, `**/*_test.go`, `internal/cli/**`, `api/**`, `docs/**`, `dbscripts/**`, and now `samples/**` — added in this range so the sample's JavaScript cannot move the Go coverage targets.

### Tests

`test/integration` (testcontainers), `test/activemq_integration`, `test/schema`, `test/setup` (containers for PostgreSQL, MySQL, SQL Server, Oracle, ActiveMQ, plus the new `org_tree.go` and `signing_key.go` fixtures), plus package unit tests. `CDS_TEST_DB` selects the engine (`postgres` default). **PostgreSQL builds from `test/setup/schema.sql`, while MySQL, SQL Server and Oracle apply the operator scripts directly.**

Guard tests worth knowing:

- **Schema parity** compares `postgres.sql`, `sqlite.sql` and `test/setup/schema.sql` for identical `CREATE TABLE` sets and for unresolved merge-conflict markers. It still does **not** cover `mysql.sql`, `mssql.sql` or `oracle.sql`.
- **Index presence** (`test/schema/index_test.go`, new) asserts every engine script has `idx_review_tasks_candidate`.
- **Query registry completeness** parses the package AST for `newQuery` declarations and asserts `AllQueries()` lists exactly those.
- **SQL Server seek hints** (new) parses `mssql.sql` and asserts every `FORCESEEK` names a real index whose key starts with the named columns.

New integration tests in the range: `application_data_concurrent_write_test.go` (2 apps × 200 profiles × 16 writers), `profile_filter_empty_map_test.go`, `rejection_after_merge_test.go`.

### `deployment.yaml` — the shipped configuration

| Section | Shipped values |
|---|---|
| `log` | console on (`text`), file off (`json`, `repository/logs`, 10 MB, 20 backups); `app.level: ${LOG_LEVEL}`, **`cdd.log`**; `access.enabled: true`, `http_access.log`; `audit.enabled: true`, `audit.log` (always JSON) |
| `auth.cors_allowed_origins` | **only** `https://localhost:9443` |
| `addr` / `server_url` | `127.0.0.1:8900` / `https://localhost:8900` |
| **`sync`** | **`addr: 127.0.0.1:8901`; `require_client_cert: false`; `client_trust_store: "client_trust_store.pem"`** |
| `application_identifier_type` | **`app_id`** |
| `idp` | `type: wso2is`; **`include_identity_claims: false`**; `service_credentials.encryption_key: ${SERVICE_CREDENTIALS_ENCRYPTION_KEY}`; `introspection_auth: bearer_token` |
| `organization_management.enabled` | **`true`** |
| `auth_server` | `localhost:9443`, `adu_is_hostname`, `cookieDomain: localhost`, `/oauth2/introspect`, `/oauth2/token`, **`jwksEndpoint: /oauth2/jwks`**, `admin_username: admin`, `admin_password: ${AUTH_SERVER_ADMIN_PASSWORD}`, `isSystemAppGrantEnabled: false`, then `required_scopes` (54 operations, primary and `org:` forms together) |
| **`cache`** | **`enabled: true`, `type: inmemory`; `profile_schema` 30s, `unification_rules` 30s, `organization_refs` 300s, `cors_origins` 30s** |
| `cleanup.cookie` | `enabled: true`, `interval: 86400`, `batch_size: 500` |
| `shutdown` | `grace_period_seconds: 25` |
| `message_queue` | `type: memory`; broker address empty; `/queue/cds-profile-unification`, `/queue/cds-schema-sync` |
| `datasource` | `type: postgres`, `localhost:5432`, `cds_db`, `sslmode: disable`, with commented pool blocks for all five engines |
| `tls` | **`mtls_enabled: false`**, `cert_dir: /etc/certs`, `server.crt`, `server.key`, `trust_store.pem` |
| `identity_resolution` | `allow_evidence_strength_override: false`; `fuzzy_matching_enabled: true`; `# unification_workers: 5` (commented) |

**Configuration changes in this range:**

- **A `sync:` block was added**, shipping with a configured `sync.addr` of `127.0.0.1:8901` and `require_client_cert: false`. A fresh deployment therefore gets a **separate sync listener by default**, and the Identity Server must be pointed at it with `sync_url`. An existing `deployment.yaml` with no `sync` block keeps serving the sync endpoints on `addr` — the asymmetry is deliberate, and the start-up guidance says which mode is in effect.
- **`auth_server.jwksEndpoint`** was added (`/oauth2/jwks`), feeding the new signature verification (§6).
- **`idp.include_identity_claims: false`** was added — the IS account-state claims are no longer stored as identity attributes unless asked for (§11).
- **The `cache:` block is back and is now read** (§4). It was removed one range ago as a key the server ignored; this is a different block with different keys, and a bad value now fails the start.
- **Two new scope families**, `profile_consent:view|update` and their `org:` forms (§6).
- **`tls.mtls_enabled` now ships `false`** and `tls.client_cert` was removed. `server_cert` is what CDD presents as a client certificate when calling the Identity Server, and `trust_store` is the Identity Server certificates CDD trusts *besides the system CAs*.
- `log.outputs.file.name` is **`cdd.log`**.
- Every file carries the Choreo Labs licence header.

### Local development

`scripts/local-setup/` is gone. `docs/guides/local-development.md` was rewritten around building the binary into a pack layout directly — `go build -o ../cdd-local/choreo-cdd-<version>/bin/cdd ./cmd/cdd` — which removes the last place that still used `CDS_HOME` and the binary name `cds` for a pack.

---

## 21. Real-World Scenarios

> *Illustrative, drawn from requirements material and re-validated against current merge semantics. Carried forward.*

### Scenario A: Guest → Registered Shopper (Identity Stitching)

```
Before login (guest)
  [P_tmp_1] temporary
     ├─ profile_id = pid-abc
     ├─ user_id    = (none)
     ├─ traits: interest = shoes
     └─ application_data.web: cart_items = [A12, B44]

After login (stitched)
  [P_perm_U1] permanent / master
     ├─ user_id    = U1
     ├─ identity_attributes: email, mobile, name
     ├─ traits: interest = shoes
     ├─ application_data.web: cart_items = [A12, B44]
     └─ merged_from: [{ profile_id: pid-abc, reason: "system:user_id_match" }]
```

Schema needed: `application_data.web.cart_items` → `multi_valued: true`, `merge_strategy: combine`; `identity_attributes.email` → `combine` or `overwrite`; `traits.interest` → `combine`.

> `latest` is not a usable strategy — use `overwrite`.

Two refinements from this range apply to this scenario:

- **If U1 has no permanent profile yet**, the temporary profile is *promoted* rather than merged: CDD reads U1 from IS over SCIM and sets those attributes on the existing profile, keeping its traits and application data. This is the path `POST /profiles/link` and the authentication-success sync now share (§11).
- **The merge no longer lets the guest profile overwrite U1's identity attributes.** When exactly one side is linked to a user, that side's identity attributes win regardless of `merge_strategy`, and the guest's only fill gaps. `email` set on the guest profile before sign-in will be kept only if U1 has none.

When that session later ends — by logout (`SESSION_TERMINATE`) or by timing out (`SESSION_EXPIRE`) — the cookie is deactivated, so subsequent anonymous activity in that browser starts a fresh temporary profile rather than accruing to U1. The cookie is now `Secure` and `SameSite=Lax` in every environment.

### Scenario B: Multi-Channel Unification (Retail)

Four profiles: P1 web guest (`mobile=x`, `email=y`, `cart_items=[A12]`); P2 web guest later (`mobile=x`, `cart_items=[B44]`); P3 mobile app logged in (`user_id=U1`, `email=y`, `wishlist=[W9]`); P4 loyalty POS (`loyalty_id=L77`, `mobile=x`, `points=1200`). Rules by priority: userId (system) → mobile → email → loyalty ID.

```
Master (P3, the only permanent profile)
├─ user_id = U1
├─ identity_attributes: { email: y, mobile: x }
├─ traits: { interest: shoes }
├─ application_data:
│    ├─ web:     { cart_items: [A12, B44] }
│    ├─ mobile:  { wishlist: [W9] }
│    └─ loyalty: { loyalty_id: L77, points: 1200 }
└─ merged_from: [P1, P2, P4]
```

Merging is pairwise and asynchronous, so the profiles converge over several worker passes and only one rule fires per pass. With the worker pool those passes run concurrently, which is why each merge locks both profile reference rows in a fixed order and why a stale pair is requeued rather than merged.

Two things this range changed about the path to that master:

- **If an administrator had rejected P1↔P4**, that rejection now survives the merge: it is read through whichever master each side belongs to, so once P4 is merged into P3 the pair does not come back for review. Multiple rejections resolving to the same master are combined at their strongest evidence.
- **The convergence is quieter.** Each merge used to requeue every profile named by the review tasks it cancelled, which raised them again; now only the new master is requeued.

### Scenario C: Personalized Onboarding (SaaS signup funnel)

1. Visitor lands from a search → `POST /profiles` creates a guest profile, cookie set
2. Context captured as traits (referrer, keywords, device)
3. Browsing updates `traits` with an interest tag
4. Newsletter signup writes `identity_attributes.email` onto the guest profile
5. Sign-up fires `POST_ADD_USER` with the cookie → `user_id` attached, prior preferences retained

Filtered export, e.g. `?filter=identity_attributes.region eq China and traits.signupFor eq AI`. Filters can now also reach inside complex attributes and across applications — `?filter=traits.address.city eq Colombo`, `?filter=application_data.*.plan eq pro` — though for a caller that is not a system application the any-application form is rewritten to the caller's own application, and a filter term on an attribute the caller cannot read still removes the profile from the result set entirely (§13).

### Scenario D: Large Enterprise (Hotel Chain)

Three siloed systems: loyalty (personal email), booking (corporate email), on-site spa & dining (phone, unauthenticated). **C1** as the central master data authority, **A2** unification rules merging across them without changing the legacy systems, **D** exposing the unified profile through consent-filtered APIs.

With B2B support, a fourth shape is expressible: the chain as a **primary organization** with each property as a **sub organization** — properties write their own profiles and consents, inherit the chain's identity attributes, and receive the chain's schema attributes and unification rules through sharing policies, while the chain alone controls the schema, the consent categories and which properties are enabled.

Two operational notes now attach to that shape. When the chain deletes a schema attribute, the purge walks **the whole subtree** — every property's profiles — except any property that defines an attribute of the same name itself. And when the chain changes a shared unification rule, the index reconcile is recorded for the subtree as an **ordered** job, so the properties' blocking indexes are rebuilt one lane at a time rather than all at once from a request goroutine.

---

## 22. MVP, Roadmap & Documentation Gaps

### Implemented today

- **Profile management** — create, cursor-paginated list with filters (now including nested and any-application paths) and attribute projection, get, typed `PUT` and `PATCH`, delete, explicit `POST /profiles/link` with a race-safe stored-user re-check.
- **Temporary profile lifecycle** — per-org TTL and cleanup interval, an hourly worker with per-org due checks, batched transactional deletion.
- **Profile schema management** — per-scope attribute CRUD, typed validation, canonical values, complex sub-attributes, inherited identity attributes, **column-width and integer-range validation as 400s**, and **a delete that removes the attribute's values, its blocking keys and its sharing policies**.
- **Unification rules** — CRUD with an immutable name, priority uniqueness, typed attributes, per-rule method, derived evidence strengths, an options endpoint, sharing to sub organizations, and a **durable index reconcile** replacing in-request backfills.
- **Profile unification** — a parallel worker pool, transactional merges locking both profiles in a fixed order, review-task withdrawal and cancellation on merge, transient-error retry with jitter, five merge cases, schema-driven attribute merging with **identity attributes following the linked user**.
- **Probabilistic identity resolution** — partitioned blocking index with **digested over-long keys** and a **bounded candidate scan**, per-type comparators, priority-waterfall scorer with caps and rarity demotion, per-org thresholds, review queue with durable rejections **read through the current master**.
- **Synchronous resolution** — `fuzzyFilter` and a hybrid mode intersecting fuzzy and exact conditions in the database.
- **Consent management** — categories, mandatory Identity Data resolved live from the schema, per-profile records **behind their own scopes**, consent-filtered list and search **pushed into SQL**, consent over application data keyed **per application and data group**, system-app bypass.
- **B2B organizations** — organization store and background tree sync, `/o/{org_id}` path shape, org-access policies gating enablement, sharing of schema attributes and unification rules, inherited identity attributes, per-org CORS, `org:` scope family, sub-org write guard, and a **`scope` vocabulary** for describing a change's reach.
- **Service credentials** — per-organization client pairs pushed by the IdP, verified before storage, sealed with AES-256-GCM under a rotatable key.
- **Authentication** *(hardened)* — **local JWT signature verification against a cached JWKS**, asymmetric algorithms only, introspection retained for revocation; opaque tokens Console-only.
- **A sync listener** *(new)* — the five machine-to-machine endpoints on a port of their own, optional mutual TLS, admin credentials refused on the public port.
- **Background jobs** *(new)* — a leased, resumable, retrying job runner with ordered and parallel lanes, and two job types: the attribute purge and the blocking-index reconcile.
- **Configurable in-memory caches** *(new)* — eight named caches with per-cache TTL and size, generation-guarded, copy-on-read.
- **Logging and audit** — three configurable streams, rolling `cdd.log`, a versioned JSON audit schema over 14 target types, with attribute values, usernames, actor client IDs, scope strings and private client addresses deliberately excluded.
- **Five datasources** — one query registry with per-dialect overrides, placeholder rebinding, per-engine type normalization, transient-error classification, and a round of SQL Server and Oracle correctness fixes.
- **On-premises distribution** — `cdd` executable, five platform packs (now `choreo-cdd-*`), inbuilt database by default, shipped default certificate with a warning, empty `secrets.env` enforced at build time, **a documented Delve debugging path**.
- **IS integration** — user lifecycle and session events, typed claim sync, SCIM user fetch for promotion, event-driven schema sync, `POST /config/sync` for the enable flag.
- **Kubernetes distribution** *(new)* — a Helm chart under `install/helm`: deployment, service, two ingresses, ConfigMap, secret, HPA and PDB, with a hardened pod security context, a sync port the ingress does not route to, and its own release tag line (§20).
- **A runnable sample** *(new)* — the Wayfinder app under `samples/apps/wayfinder-sample`: guest-to-account unification, consent, recommendations, newsletter, and an optional fuzzy-matching and review-queue path, with an idempotent setup script and a packaged release workflow (§20).

### Partially built / scaffolded

- **Approval workflow for unification** — `WAIT_ON_ADMIN` / `WAIT_ON_USER`, `profile_unification_modes` and `profile_unification_triggers` still exist with nothing driving them and no API. Still unreconciled.
- **Evidence-strength overrides** — fully implemented behind `allow_evidence_strength_override`, which ships off.
- **Tuning constants** — `ScoreContradictionThreshold`, `RejectionReconsiderMargin`, `RarityCommonMinProfiles`, `NamePhoneticExactJWMin`, `PhoneSuffixBlockingLength`, `MinAgreeingRulesForAutoMerge`, and now the job-runner constants (`Check`, `Lease`, `MaxAttempts`, `MaxBatch`) and the purge constants (`attributePurgeBatchSize`, `attributePurgePause`) all remain **compile-time constants**.
- **Merge strategies** — `ignore` is honoured by the merger but refused by validation; `latest` and `oldest` are constants only.
- `computed` mutability — defined, not allowed.
- `profiles.origin_country` and `profiles.location` — columns exist, unused.
- **Sub-organization CORS** — a sub org is answered with its primary's origins; it cannot configure its own.
- **Bulk schema delete** — `DeleteProfileSchema` and `DeleteProfileSchemaAttributesByScope` still exist as service methods with no route. Dead to the API, live to the IS sync path.
- **Schema parity across engines** — the parity test covers PostgreSQL and SQLite only; MySQL, SQL Server and Oracle scripts are exercised only by TestGrid runs and the new index test.

### Roadmap

> *Intent — carried forward unchanged.*

- Profile unification approval workflow
- Data import and export
- Event ingestion to build profiles (profile enrichment from interactions)
- User segmentation (filter/export profiles by properties)
- Identity graph visualization
- MCP server for CDS
- Customer journey orchestration
- AI context support
- Verifiable Credential support

### Open items and risks

| Item | Status at `eb778209` |
|---|---|
| **JWT signatures are not verified locally** | **Closed.** Verified against the primary organization's JWKS, asymmetric algorithms only, with introspection retained for revocation. The unverified path survives only for an adapter that does not publish keys |
| **`background_jobs` must be created by hand on an existing database** | **New risk.** Nothing creates it on a server datasource. Until it exists, a schema-attribute delete silently leaves its values on every profile — the previous behaviour, but now the *unexpected* one. A single WARN is the only signal |
| **A failed purge hides values and blocks the name indefinitely** | **New risk.** After `MaxAttempts = 10` a purge job ends `failed` and stays in the pending set, so its attribute's values stay hidden and its name stays unusable. Recoverable only by inspecting `background_jobs.last_error` and intervening in the table |
| **No in-repo upgrade path** | Unchanged. A pre-v0.7.5 deployment must migrate on a v0.7.x release first (§17) |
| **No index-health signal** | Unchanged in kind, improved in practice. The reconcile job now compares the indexed attributes against the active rules and repairs the difference, and its progress is durable — but there is still no API or metric that says whether an organization's index is current |
| **In-memory queue has no redelivery** | Unchanged for the default `memory` provider; ActiveMQ has persistence, bounded prefetch and now separate send/consume connections |
| **The chart ships two replicas on the in-memory queue** | **New risk, and the sharpest thing in this range.** `values.yaml` defaults `message_queue.type: "memory"` with `replicas: 2` and an HPA to 3. The in-memory queue has no persistence and no redelivery (row above), and it is *per pod* — so queued unification work is lost when a pod is evicted, rolled or scaled in, and `maxUnavailable: 0` does not help because the loss is inside the terminating pod. Nothing in the chart, its README or its values comments says to set `activemq` for a real deployment, though the ActiveMQ credentials are plumbed through the secret ready for it |
| **Caches are node-local** | **New consideration.** A schema, rule, org-ref or CORS change takes up to the configured TTL to reach other nodes, and a pending purge takes up to one 30s runner check. The configuration comment says to shorten TTLs or disable the caches for multi-node deployments |
| Authentication CDS → IS | `isSystemAppGrantEnabled` still defaults false; per-org service credentials are the on-premises answer |
| Console UI | Editable profiles, account→profile linking, consent screens |
| Performance benchmarking | The candidate-scan bound and the application-data seek hints were driven by observed pathologies, not by a benchmark suite. The parallel worker path and the job runner remain unbenchmarked end to end |
| Pricing model | Open |

### Where the repo's own docs now lag the code

> Flagged, not fixed. These are the repo's files, not this document's.
>
> **Nothing closed in this range** — not one file under `docs/`, and not one line of `api/customer-data-service.yaml`, changed between `68513165` and `eb778209`. Every gap listed below was already open at the previous snapshot, and **two new ones opened at the top of the table**, both of the same kind: a deliverable shipped with no entry in the documentation index.
>
> **Closed in the *previous* range, retained here for context:** Oracle is now listed in `docs/README.md` and `on-prem-installation.md`; `is-sync.md` and `schema-sync.md` carry the full `/t/{org-handle}/cds/api/v1/...` paths; `schema-sync.md` documents the `orgHandle` wire key; `docs/concepts/profiles.md` reconciles "temporary (anonymous)"; `local-development.md` was rewritten around `bin/cdd` and the pack layout; `logging.md` names `cdd.log`. The sync listener is documented in `docs/README.md` and `on-prem-installation.md`. Two pages were added: `docs/concepts/background-jobs.md` and `docs/guides/debugging.md`. The OpenAPI spec kept pace structurally — 30 paths matching the 30 registered route shapes, with the removed bulk schema deletes taken out alongside the code (PRs #397, #495).

| File | What it says | What the code does |
|---|---|---|
| `docs/README.md`, `docs/guides/on-prem-installation.md` | **Nothing at all about Kubernetes or Helm.** The word "helm", "kubernetes" and "k8s" appear nowhere under `docs/`, nor in the root `README.md` | `install/helm/` is a complete, released chart and the second supported way to run CDS (§20). Its only documentation is `install/helm/README.md`, which nothing links to. The installation guide presents extracting the zip as *the* installation |
| `docs/README.md` | **Nothing at all about the samples.** "sample" appears nowhere under `docs/` or in the root `README.md` | `samples/apps/wayfinder-sample/` is a released, versioned demonstration app with its own release workflow (§20). Its README links *into* `docs/guides/on-prem-installation.md` and `docs/concepts/profiles.md`; neither links back, so a reader starting at the documentation index never learns it exists |
| `api/customer-data-service.yaml:19` | `title: Custodian API` | The product is CDD / Customer Data Directory; nothing else in the tree uses "Custodian" |
| `api/customer-data-service.yaml:31` | `version: 0.0.1` | `version.txt` is `v1.0.0` — the product reached GA and the spec still says `0.0.1` |
| `api/customer-data-service.yaml:39` | server default `localhost:8080` | `addr.port: 8900`, `server_url: https://localhost:8900` |
| `api/customer-data-service.yaml` (various) | "Customer Data Service", "CDS is not enabled for the organization" | The runtime returns `CDD is not enabled for organization: …` |
| `api/customer-data-service.yaml` | "anonymous profile" throughout (`:187`, `:289`, `:2123`, `:2179`) | Code, config and docs say **temporary**; only `anonymous_profile_tracker` and the `anonymous` actor type keep the old word |
| `api/customer-data-service.yaml` | The sharing-policy and organization paths are documented unconditionally | All 11 organization paths and both sharing-policy groups are registered **only** when `organization_management.enabled` |
| `api/customer-data-service.yaml` | Nothing marks which operations the sync listener serves | Five operations move to `sync.addr` when one is configured, and the admin credentials are refused on the public port. A reader of the spec cannot tell which port to call |
| `docs/concepts/organizations.md:168` | "the `scopes` section of `deployment.yaml`" | The section is `auth_server.required_scopes` |
| `docs/guides/logging.md:30` | "Relative to `CDS_HOME` unless absolute" | True of the container binary; a **pack** relocates by `CDD_HOME`, which the doc never mentions |
| `README.md:2` | "Lightweight, extensible **Customer Data Server**" | The product is Customer Data **Directory** |
| `README.md:34,39` | "Create a **dev.env** under `conf/repository/config/`" with `AUTH_SERVER_CLIENT_SECRET=` | The path is inverted (`config/repository/conf/`), and that variable no longer exists — the four real secrets are `SERVICE_CREDENTIALS_ENCRYPTION_KEY`, `AUTH_SERVER_ADMIN_PASSWORD`, `DB_PASSWORD`, `BROKER_PASSWORD` |
| `README.md:60-76` | Scope list | Still missing `profile:link`, both `profile_schema:share_*`, both `unification_rules:share_*`, `admin_config:*`, `organization:*`, `identity_resolution:*`, the whole `org:*` family — and now also both `profile_consent:*` scopes |
| `README.md:91` | "when calling CDM APIs" | Stray "CDM" |
| `README.md:359` | "See On-Prem Installation for **both onboarding paths**" | There is one path: extract the zip |
| `docs/` (index) | No page covers the `cache:` block | Eight named caches are configurable, node-local, and change multi-node behaviour. Only `deployment.yaml`'s own comments describe them |
| `docs/` (index) | No page covers `sync.require_client_cert` or `sync.client_trust_store` | `on-prem-installation.md` documents `sync.addr` and `sync_url`, but not the mutual-TLS option, its trust-store rules, or the refusal of a trust store that still holds the default certificate |
| `docs/` (index) | No page covers the release process | `docs/process/releasing.md` was deleted and nothing replaced it; the release flow exists only in `release.yml` and `distribution/*.sh` |
| `docs/` (index) | No page covers packaging, `make dist`, `check-pack.sh`, TestGrid or the update service | Still undocumented outside the Makefile and workflow comments |
| `docs/guides/on-prem-installation.md` | No mention of `background_jobs` | An upgraded database needs the table created by hand or schema deletes silently leave their values (§17, §18) |
| `.github/workflows/update-deployment-versions.yml:83-86` | "Skip if helm tag" | Defensive residue — the repo can no longer produce a Helm tag |

---

*Reconciled against `wso2/identity-customer-data-service` `main` @ `68513165` (`v1.0.0-RC1`, 2026-12-07), commit range `bd929ba..68513165` — 241 commits, 80 merged pull requests, 2026-11-19 → 2026-12-07. Sections 1, 3, 21 and the roadmap portion of 22 carry forward internal requirements material; everything else is derived from the source tree. Previous snapshot: `archive/cds-context-v1.0.0-alpha.md`.*
