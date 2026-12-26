# ADR-001. AWS-only service mapping for the omi fork

- Status: Proposed
- Date: 2026-11-23
- Deciders: fork owner (sauhsoj), on kanban initiative `task-1795234744-1fd1cb759127900eddba81-76dd`
- Owner: omi-aws initiative implementation cards
- Review by: 2027-02-23, or when the first implementation card lands, whichever is first

This ADR applies to the `jsamuel1/omi` fork only. Upstream BasedHardware/omi
keeps its GCP stack. It is the design input for the implementation cards that
port the MVP loop (sign-in, device and firmware, live transcription,
conversations, memories, chat) to AWS. The route-by-route census is in
[MVP-API-SURFACE.md](MVP-API-SURFACE.md). Line references are to the
`origin/main` tree at `a04153d180`. Anything not verified against code, docs or
the AWS account is marked `UNVERIFIED`.

## Context

- **Target.** Account `717494614307` (profile `sauhsoj+ct-pihole-Admin`), region
  `ap-southeast-2`, public host `omi.home.sauhsoj.wtf` in Route53 zone
  `Z01865332JZ618N8XF2YM`. That zone has no `omi` records today. One user at
  launch, so cost floors matter more than throughput.
- **Identity.** The existing Cognito user pool is `ap-southeast-4_jA7oAYYrp`
  ("home-portal-users", Melbourne), with hosted UI at `auth.home.sauhsoj.wtf`. It
  is defined in `~/src/sauhsoj-account-portal/lib/constructs/cognito.ts`. The
  initiative brief named `ap-southeast-2_PBPhR6ziD`. That pool is "pihole-auth",
  a different pool, and the owner confirmed the Melbourne pool on 2026-11-23.
- **Firestore is the whole data layer.** 270 production files import
  `google.cloud.firestore`, and `backend/database/` holds 361 modules. Measured
  usage: 460 `firestore.transactional`, 102 `Increment`, 101 `DELETE_FIELD`,
  73 `FieldFilter`, 15 `ArrayUnion`, 8 `SERVER_TIMESTAMP`, 33 `.count().get(`,
  8 `.sum(` aggregations, `collection_group` in 21 files, and `AsyncClient(` in 38
  places (`database/conversations.py`, `database/knowledge_graph.py`).
  `firestore.indexes.json` declares 271 composite indexes and 31 field overrides.
  No `on_snapshot` listener sits on the MVP path.
- **Ports and cells are partial.** `database/ports/` covers `action_items`,
  `folders`, `goals`, `people` and `workstreams`. `database/cells/` is a Postgres
  CellStore (`CELLS_PG_DSN`, migrations `0001_cells.sql` to
  `0004_task_workflow_typed.sql`). Neither covers users, conversations, memories,
  messages or chat sessions, which are the MVP collections.
- **Postgres already runs in production.** CellStore and the jobstore
  (`JOBSTORE_PG_HOST`/`_DATABASE`/`_USER`, `database/jobstore/dual_store.py:722`)
  use psycopg 3.2.10.
- **Auth is Firebase ID tokens.** `utils/other/endpoints.py::verify_token` (line
  143) calls `firebase_admin.auth.verify_id_token`. `dependencies.py:72` does the
  same. Firebase exception and verify references appear 25 times across 8 files.
  `main.py:86-104` and `pusher/main.py:36-39` call
  `firebase_admin.initialize_app` at import.

## Decision

### Service mapping

One chosen AWS replacement per dependency on the MVP path. "Ports/cells" says
whether `database/ports/` or `database/cells/` already provides the seam.

| GCP / third-party dependency | AWS replacement (chosen) | Rejected alternative (reason) | Swap seam | Ports/cells |
| --- | --- | --- | --- | --- |
| Firestore (document store, transactions, queries, aggregations) | Aurora Serverless v2 PostgreSQL 16, accessed through a Firestore GAPIC-surface adapter over `jsonb` tables | DynamoDB (100-item transaction cap, no interactive read-then-write transactions, an adjustable default quota of 20 GSIs per table against 271 indexes, 400 KB items) | `database/_client.py::_build_firestore_client` (line 212) builds `firestore.Client` with an injected `_firestore_api` | No. Ports/cells cover 5 non-MVP domains only |
| Firebase Auth (ID token verify) | Cognito access token, verified with PyJWT 2.15.1 `PyJWKClient` against the pool JWKS, with failures raised as provider-neutral types (see "Verification failures") | Cognito ID token (carries no `client_id` claim and is meant for the client, not resource servers) | `utils/other/endpoints.py::verify_token` (143), `_verify_ws_auth` (390), `dependencies.py::get_current_user_id` (64), and the other boundaries under "Every direct auth boundary"; new `utils/other/auth_tokens.py` | No |
| Firebase Admin user lookup | `cognito-idp:AdminGetUser(Username=sub)` behind a normalizing adapter that returns the Firebase `UserRecord` attribute shape (see "User lookup adapter") | `ListUsers` with a `sub` filter (needs a second permission, returns a list to page and disambiguate) | `database/auth.py::_firebase_get_user` (line 13), plus the raw `auth.get_user` sites listed in "User lookup adapter" | No |
| Firebase custom-token sign-in (`/v1/auth/*`, Google and Apple) | Cut. Cognito hosted UI with PKCE replaces it | Federating Google and Apple IdPs into the pool now (the pool has COGNITO as its only IdP, and the owner admin-creates users) | `routers/auth.py` stops being called by the client | No |
| GCS buckets | S3, one bucket per `BUCKET_*` env var, behind a new `S3StorageClient` that carries generation and metageneration itself (see "Object storage: S3 identity, fences and erasure guards") | One shared bucket with prefixes (breaks per-bucket lifecycle and IAM scoping that the env-var split already implies) | `utils/other/local_storage.py::create_storage_client` (line 348), plus direct `google.cloud.storage` importers listed below. Provider checks on erasure paths: `utils/other/storage.py` `_uses_real_gcs_bucket` (160) and `get_canonical_audio_bucket` (2653) | No |
| Cloud Tasks (durable listen-finalization dispatch) | A new `LISTEN_FINALIZATION_DISPATCH_MODE=in_process` mode: a bounded asyncio dispatcher in the backend container runs the existing worker handler. The durable job rows and the existing startup and periodic reconcilers are the recovery owner (see "Durable finalization") | SQS plus an in-task consumer (extra queue, DLQ and IAM, but the consumer dies with the same task, so it protects nothing the durable rows do not). Inline pusher dispatch (disables every durable recovery path). Step Functions (a workflow engine for a single wake message). Lambda workers (15-minute limit is below the 1500 s dispatch deadline plus retries) | `utils/cloud_tasks.py` `is_listen_finalization_dispatch_enabled` (328), `is_listen_finalization_dispatch_configured` (341), `is_listen_finalization_tasks_configured` (346), `enqueue_listen_finalization_job` (649); `routers/conversation_finalization.py::run_listen_finalization_job` (106) | No |
| Memorystore / Redis Cloud | ElastiCache for Valkey, node-based, `cache.t4g.micro`, cluster mode disabled | ElastiCache Serverless (cluster-mode only; the code uses 19 `r.eval`, 12 `register_script`, 6 pipelines and 2 `mget`, which risk CROSSSLOT) | `database/redis_connection.py` gains `redis_tls_kwargs()` and a `REDIS_DB_TLS` switch, and every production constructor routes through it (see "Valkey: TLS on every client") | No |
| Soniox / Modulate streaming STT | Amazon Transcribe streaming over a raw SigV4 WebSocket on Python 3.11, as a new `transcribe` provider and `TranscribeStreamingSocket(STTSocket)` | Self-hosted Parakeet on GPU (GPU cost floor for one user) | The closed STT policy seams listed under "STT: seam contract" | No |
| OpenAI / OpenRouter / Anthropic LLMs | Amazon Bedrock through `langchain-aws` `ChatBedrockConverse`, `au.` inference profiles | Bedrock's OpenAI-compatible endpoint (serves gpt-oss only, no Claude) | `utils/llm/providers.py` (new `get_or_create_bedrock_llm`), `utils/llm/clients.py::get_llm` (762, explicit `bedrock` dispatch before the managed gateway branch at 915), `utils/llm/request_options.py` (new, bind-time options), `utils/llm/model_config.py` (new `aws` `MODEL_QOS` profile). Direct gateway callsites are ported or cut in "LLM: Bedrock through `langchain-aws`" | No |
| OpenAI embeddings | Bedrock `amazon.titan-embed-text-v2:0` (1024-dim) via `BedrockEmbeddings`, behind a Titan input fitter that retries on Titan's own over-token rejection. No embedding call is made while the vector index is cut (see "Embeddings: Titan input bound and the cut index") | Cohere Embed on Bedrock (no gain at this scale, one more model to approve) | `utils/llm/clients.py::_OpenAIEmbeddingsProxy` (356) and `generate_embedding` (1076); `utils/conversations/process_conversation.py::save_structured_vector` (2175) | No |
| OpenAI Files (chat attachments) | S3 `BUCKET_CHAT_FILES` for the bytes, sent to Bedrock Converse as image and document content blocks, with upload admission narrowed to what Converse accepts (see "Attach contract") | Keeping OpenAI Files (not an AWS service, and a second LLM vendor for one feature) | `utils/other/chat_file.py` `FileChatTool.upload` (262), `upload_video`, `_ask_files_stream` (397), `_ask_files` (462), `download_owned_chat_file` (115); `models/chat.py` `chat_file_is_document` | No |
| Gemini / ElevenLabs TTS (`/v2/tts/synthesize`) | Cut for MVP. Amazon Polly later | Polly now (the client already falls back to the system voice) | `routers/tts.py` | No |
| Pinecone (conversation vectors) | Cut for MVP. pgvector on the same Aurora cluster later | OpenSearch Serverless (OCU minimum is a standing cost for one user) | `database/vector_db.py` (`PINECONE_API_KEY`/`PINECONE_INDEX_NAME` at 144-155) | No |
| Typesense (conversation search) | Cut for MVP. Postgres full-text search later | OpenSearch managed domain (standing instance cost) | `utils/conversations/search.py::search_conversations` (342) | No |
| Google Maps Static API (`GET /v1/static-map`, `utils/static_map.py:343`, `GOOGLE_MAPS_API_KEY`) | Cut for MVP via `OMI_DISABLED_ROUTERS=static_map`. Amazon Location Service static maps later | Keeping the Google key (a GCP credential in an AWS-only port) | `routers/static_map.py`, `utils/static_map.py::fetch_static_map` | No |
| Firebase Cloud Messaging push | Cut for MVP via `OMI_DISABLED_ROUTES` (see "Cut switches"), with the app's notification service made local-only (see "Client: Firebase retirement"). SNS mobile push to APNs later | Amazon Pinpoint (end of support 2026-10-30) | `POST /v1/users/fcm-token` (`routers/notifications.py:35`), `utils/notifications.py`; client `services/notifications/notification_service.dart` | No |
| GitHub Releases (firmware manifest) | Kept as is. Not GCP | S3 mirror of firmware binaries (duplicates a public source that already has a Redis LKG cache) | `utils/github_releases.py` | n/a |
| Secret Manager / env files | AWS Secrets Manager, injected as ECS task secrets | SSM Parameter Store SecureString (no managed rotation for the RDS secret) | ECS task definition `secrets` | n/a |
| GKE / Cloud Run hosting | ECS Fargate behind an ALB | App Runner (no WebSocket support) | Container image from `backend/Dockerfile` and `backend/pusher/Dockerfile` | n/a |
| Base image `gcr.io/based-hardware-dev/python:3.11-slim-forky` (`backend/Dockerfile:1`, `backend/pusher/Dockerfile:1`) | `public.ecr.aws/docker/library/python:3.11-slim`, passed as the existing `PYTHON_BASE_IMAGE` build arg | Mirroring the GCR image into ECR (keeps a private upstream image the fork cannot rebuild) | `PYTHON_BASE_IMAGE` build arg | n/a |
| Cloud KMS | Not on the MVP path. `utils/other/space_keys.py` serves the object lake only | n/a | n/a | n/a |

Direct `google.cloud.storage` importers that must route through the storage
client: `utils/batch_pipeline/record_gap_fill.py`, `utils/batch_pipeline/artifacts.py`,
`utils/other/audio_chunks.py`, `routers/listen/parity_pack_export.py`.

### Document store: Aurora Serverless v2 PostgreSQL, not DynamoDB

The decision rests on how the code uses Firestore, not on the data volume.

- **Transactions.** 460 `@firestore.transactional` functions read, decide and
  then write. DynamoDB `TransactWriteItems` is write-only with condition
  expressions, capped at 100 items, so each of those functions would need
  redesign. Postgres runs them as ordinary `SERIALIZABLE` or `SELECT ... FOR
  UPDATE` transactions.
- **Queries and indexes.** 271 composite indexes, `collection_group` queries in
  21 files, and `.count()`/`.sum()` aggregations map to B-tree and expression
  indexes on `jsonb` plus SQL aggregates. DynamoDB allows 20 GSIs per table by
  default. AWS Support can raise that quota
  ([secondary index quotas](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html#limits-secondary-indexes)),
  but the 271 indexes would still need redesign around DynamoDB key schemas.
  DynamoDB has no server-side sum. Its `Query` with `Select=COUNT` counts one
  page at a time and consumes the same read capacity as reading the matching
  items
  ([Query `Select`](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html#DDB-Query-request-Select)).
- **Existing SQL.** CellStore and the jobstore already run on Postgres through
  psycopg 3.2.10, so one engine serves all three.
- **Cost mechanism.** Aurora Serverless v2 bills ACU-hours plus storage and I/O.
  A minimum capacity of 0 ACU enables auto-pause (`SecondsUntilAutoPause`
  300-86400). Resume takes about 15 s, or 30 s or more after more than 24 h
  paused ([auto-pause docs](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)).
  The backend runs the durable-finalization reconcilers every 60 s
  (`main.py:278`, `_periodic_listen_finalization_reconcile`, 60 s with quiet
  finalization on), and the port depends on them for recovery (see "Durable
  finalization"). Each tick reads Aurora, so the cluster never reaches the
  300 s minimum auto-pause idle period. Auto-pause is therefore not a cost
  lever for this design: run at a 0.5 ACU minimum and measure. Pricing:
  [Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/). DynamoDB
  on-demand would be cheaper at idle, which does not outweigh the rewrite.

**Adapter shape.** Keep the real `google-cloud-firestore` SDK classes and
replace only the transport. The adapter implements the GAPIC RPCs the SDK calls
on `client._firestore_api`: `batch_get_documents`, `run_query`,
`run_aggregation_query`, `commit` (with field transforms and preconditions),
`begin_transaction`, `rollback`, `list_documents` and `list_collection_ids`.
`tests/unit/fixtures/offline_firestore_sdk.py` already proves this injection
pattern. Keeping the SDK classes keeps the class-level patches working:
`batch_privacy_write_fence.install_write_fence`, `memory_change_head.install_write_heads`,
`list_projection`, `firestore_write_probe` and `firestore_document_probe`.

**Transaction order: every read before the first write.** Firestore's rule
for a transaction is that all reads come before any write, and the retained
SDK enforces it on the client. `Transaction` buffers each staged write in
`_write_pbs` until `commit`, and every transactional read asks
`_helpers.get_transaction_id(transaction)` for the id it sends, which raises
`ReadAfterWriteError` when `_write_pbs` is not empty
(google-cloud-firestore 2.20.0, `firestore_v1/_helpers.py:988-1015`). Document
reads reach it through `Transaction.get_all`, which delegates to
`Client.get_all` (`transaction.py:152-173`) and `BaseClient._prep_get_all`
(`base_client.py:433-452`); query reads reach it through
`BaseQuery._prep_stream` (`base_query.py:1058`). So a read after a staged write
raises before any GAPIC call, and the adapter never receives it. What the SDK
cannot catch is a transaction body that only ever runs against a permissive
fake. Every transaction this ADR adds or changes is therefore written in two
phases inside one `@firestore.transactional` attempt: a read phase that reads
every document, query and descendant range the decision needs, then a write
phase that only stages writes. A read the write phase depends on moves into
the read phase, and a delete of a document that may be absent needs no read,
because deleting an absent document is a no-op. The port's one non-SDK read,
`transaction_descendants` ("Cascade conversation delete"), calls
`_helpers.get_transaction_id(transaction)` itself for the id it binds to, so it
inherits the same guard.

Each such transaction gets a unit test that runs its body through the pinned
SDK: a real `google.cloud.firestore_v1.Client` (anonymous credentials, a
fixed project) whose `_firestore_api_internal` is an in-memory GAPIC stub, the
same injection the production adapter uses and
`tests/unit/fixtures/offline_firestore_sdk.py` shows. The fixture holds more
than one item of each kind the body reads, so an interleaved loop fails on
its second item, and a mutation control moves one read after the first
staged write and expects the SDK's `ReadAfterWriteError`. The stub's
`batch_get_documents` streams its responses in the reverse of the requested
order, as Firestore may answer a BatchGet in any order, so a body that pairs
snapshots with requests by position fails: every body keys `get_all` results
by `snapshot.reference.path`. The repository's
`tests/unit/fixtures/strict_firestore_transaction.py` cannot run these bodies:
its `StrictFirestoreTransaction.get` and `get_all` raise
`UnsupportedFirestoreOperationError` (391-395), and `StrictFirestore.get_all`
serves only the `folder_id` projection (433-449). It stays the guard for the
transactions it already covers. The retry path uses the same stub: an
`Aborted` injected on the first `commit` makes the decorator rerun the whole
read phase, and the second attempt commits.

Table layout: one `documents` table keyed by full document path (`path text
COLLATE "C"`, so a path prefix is a byte-order key range), with
`collection_path`, `parent_path`, `collection_id`, `data jsonb`, `create_time` and
`update_time` columns. Composite indexes become expression indexes on the
`data` paths that `firestore.indexes.json` lists. `AsyncClient` gets the same
transport through its async GAPIC stub.

**Error types.** The adapter raises `google.api_core.exceptions` types
(`NotFound`, `AlreadyExists`, `FailedPrecondition`, `Aborted`,
`DeadlineExceeded`, `ServiceUnavailable`), never `psycopg` errors. Nine modules
catch `GoogleAPICallError` and map it to a retry or a 503:
`database/action_items.py`, `database/batch_pipeline_reads.py`,
`database/batch_privacy_write_fence.py`, `database/chat_first_delivery_attempts.py`,
`routers/conversation_tasks.py` (the MVP task-presence route),
`utils/batch_pipeline/merge.py`, `utils/conversations/processing_retry.py`,
`utils/sync/failure_reason.py` and `utils/sync/pipeline.py`. A Postgres error
that escaped as its own type would turn those retries into 500s. The adapter
maps serialization failures to `Aborted` and statement timeouts to
`DeadlineExceeded`.

Rejected adapter alternatives:

- A duck-typed fake client: the SDK class patches above would stop applying.
- A per-domain rewrite onto `database/ports/`: correct long term, but it touches
  all 361 database modules before the MVP can run.
- The Firestore emulator: not durable and not an AWS service.

The `omi_flags` project store stays unset. `store_target()` then returns `None`
and flags resolve to defaults.

### Auth: Cognito access token, `uid = sub`

**Token shape** (pool `ap-southeast-4_jA7oAYYrp`):

| Claim | Access token | ID token |
| --- | --- | --- |
| `iss` | `https://cognito-idp.ap-southeast-4.amazonaws.com/ap-southeast-4_jA7oAYYrp` | same |
| `token_use` | `access` | `id` |
| client identifier | `client_id` | `aud` |
| `sub` | user UUID | user UUID |
| `scope` | `openid email profile` | absent |
| `email`, `cognito:username` | `username` only | present |
| `alg` | RS256 | RS256 |

JWKS: `https://cognito-idp.ap-southeast-4.amazonaws.com/ap-southeast-4_jA7oAYYrp/.well-known/jwks.json`.
OAuth endpoints are on `https://auth.home.sauhsoj.wtf/oauth2/{authorize,token,revoke}`
and `/logout`. The pool supports S256 PKCE.

**Backend verification.** The client sends the access token as
`Authorization: Bearer <token>`, which `app/lib/backend/http/shared.dart`
already does for the Firebase token. `verify_token` checks, in order: RS256
signature against the cached JWKS, `iss` equals the pool issuer,
`token_use == "access"`, `client_id` in an allowlist env var
(`COGNITO_ALLOWED_CLIENT_IDS`), and `exp`. It returns `sub` as the uid. The same
function backs `_verify_ws_auth`, so `/v4/listen` gets the change for free.
`main.py` and `pusher/main.py` must skip `firebase_admin.initialize_app`.

**Verification failures.** Today's callers catch Firebase exception classes:
`InvalidIdTokenError` at `utils/other/endpoints.py:227`, `:292` and `:360`,
`(InvalidIdTokenError, CertificateFetchError)` in `_verify_ws_auth` (407), and
`InvalidIdTokenError` in `routers/transcribe.py:281`. PyJWT raises its own
family, so a bare swap would turn every rejected token on those HTTP routes
into a 500. The verifier therefore never lets a PyJWT or `PyJWKClient`
exception escape. It raises one of three provider-neutral types from a new
`utils/other/auth_tokens.py`, and two mapping functions in the same module
turn them into the transport answer:

| Type | Meaning | Raised for (PyJWT 2.15.1) |
| --- | --- | --- |
| `AuthCredentialExpired(AuthCredentialError)` | The client sent a well-formed token past `exp`. It should refresh | `jwt.ExpiredSignatureError` |
| `AuthCredentialInvalid(AuthCredentialError)` | The client sent a token this service will never accept | every other `jwt.InvalidTokenError` subclass (`DecodeError`, `InvalidSignatureError`, `InvalidIssuerError`, `InvalidAudienceError`, `InvalidAlgorithmError`, `ImmatureSignatureError`, `InvalidIssuedAtError`, `MissingRequiredClaimError`), a header `alg` other than RS256, `token_use != "access"`, a `client_id` outside the allowlist, and a `kid` that is still unknown after a JWKS refresh |
| `AuthProviderUnavailable` (not an `AuthCredentialError`) | The server could not evaluate the token | `jwt.PyJWKClientError` (including `PyJWKClientConnectionError`) and `jwt.PyJWKSetError` from fetching the key set, and an unknown `kid` while a refresh is suppressed by the cooldown below |

The split between "unknown kid" and "key set unavailable" cannot come from
`PyJWKClient.get_signing_key_from_jwt`: it raises the same plain
`PyJWKClientError` for a `kid` with no match and for a JWKS endpoint that
returned a non-object. The verifier does the lookup itself instead:
`jwt.get_unverified_header` (a `DecodeError` is invalid), then
`client.get_signing_keys()` inside a `try` that maps every `PyJWTError` to
`AuthProviderUnavailable`, then the static `PyJWKClient.match_kid`. On no
match it calls `get_signing_keys(refresh=True)` at most once per 30 s (a
module-level monotonic timestamp under a lock). A `kid` still unknown after a
successful refresh is `AuthCredentialInvalid`. A `kid` unknown during the
cooldown is `AuthProviderUnavailable`, because the server has not checked the
current key set. The client is built with `timeout=5` and `lifespan=300`, so a
hung JWKS endpoint holds a worker for 5 s, not PyJWKClient's default 30 s.

Any other exception from the verifier is a bug and propagates. HTTP callers
answer 500 for it, and WebSocket callers close with 1011.

`http_auth_exception(error)` and `ws_auth_close(error)` are the only mapping:

| Failure | HTTP | WebSocket close | Log level |
| --- | --- | --- | --- |
| `AuthCredentialInvalid` | 401 `Invalid authorization token` | 1008 | warning |
| `AuthCredentialExpired` | 401 `Invalid authorization token` | 4001 | warning |
| `AuthProviderUnavailable` | 503 `{"code": "auth_provider_unavailable", "retryable": true}`, `Retry-After: 1` | 1013 | error |
| `ExecutorSaturatedError` around the verify call | 503, `Retry-After: 1` (`dependencies.py:73-78`, `endpoints.py::_executor_saturated_http_exception`, 70) | 1013 (`run_critical_ws`, 79) | unchanged |
| Unexpected exception | 500 | 1011 | error |

The client already treats these correctly. On HTTP, only a 401 triggers
refresh and replay (`app/lib/backend/http/shared.dart:380`), so a 503 never
signs the user out. On the socket, 4001 refreshes the token and reconnects
(`services/capture/capture_controller.dart:3470`), 1008 is terminal
(`services/capture/capture_live_recovery.dart:57`), and 1013 and 1011 are
not in that terminal set, so live recovery retries them with backoff. Today
`_get_ws_auth_close` (446) maps Google's `CertificateFetchError` to 4001,
which makes the client refresh a token that was never the problem. It also
sniffs `'expired'` and `'certificate'` in exception text. Both go: the close
code comes from the type alone. Close 4004 (relogin) keeps its constant but
has no auth producer, because offline verification cannot see revocation
(accepted gap below).

**Every direct auth boundary.** Each site below calls the verifier and maps
its failures through the two functions, so no caller names a provider
exception:

| Boundary | Callers | Port |
| --- | --- | --- |
| `utils/other/endpoints.py::get_current_user_uid` (271), `get_current_user_uid_no_byok_validation` (334), `get_current_user_uid_for_deletion_status` (199), and `get_current_user_uid_readonly` (257) through the last | every authenticated MVP HTTP row (census, "Shared auth chain") | `except AuthCredentialError, AuthProviderUnavailable` → `raise http_auth_exception(e)`, replacing the three `except InvalidIdTokenError` clauses |
| `dependencies.py::get_current_user_id` (64) | `routers/api_key_management.py`, `routers/mcp.py` (not reached by the app) | `run_blocking(critical_executor, verify_token, ...)`. Saturation keeps its 503. The verifier's types go through `http_auth_exception`. The bare `except Exception` → 401 (79-81) goes, so an unavailable key set is a 503 |
| `_verify_ws_auth` (390), used by `get_current_user_uid_ws_listen` (462) and `get_current_user_uid_ws` (513) | `WS /v4/listen` | `except (AuthCredentialError, AuthProviderUnavailable)` → `WebSocketException(ws_auth_close(e))`. The `except Exception` → 1008 (412) becomes 1011 |
| `get_current_user_uid_from_ws_message` (583), with `_verify_user_uid_from_ws_message` (545) | `WS /v4/web/listen` (`routers/transcribe.py:246`, the web app, not the Flutter app) | Translates the verifier's types into `WebSocketException` the same way. `routers/transcribe.py` drops its `except InvalidIdTokenError` clause (281). Its existing `except WebSocketException` (285) then sends `auth_response: false` and closes with the mapped code. Format errors stay `ValueError` → 1008 |
| `routers/firmware.py::_verified_uid` (347) | `GET /v2/firmware/latest` | Fail-soft as today: any failure returns no uid and the release allowlist does not match. It logs `AuthProviderUnavailable` at warning, so a JWKS outage is visible |
| `utils/support_auth.py::get_support_caller_uid` (11) | `/v1/support/*` (not reached by the app) | Calls `verify_token` instead of `auth.verify_id_token`, then `http_auth_exception` (401 or 503) |
| `routers/public_shared_conversation_chat.py` (100-114) | `POST /v1/conversations/shared/chat` with `X-Omi-User-Id-Token` (the web share page, not the Flutter app) | `run_blocking(critical_executor, verify_token, ...)`. A credential error keeps the 401 `invalid_token` body. `AuthProviderUnavailable` and saturation answer 503 `auth_provider_unavailable` instead of the bare `except Exception` → 401. The router is cut in the MVP (`OMI_DISABLED_ROUTERS=public_shared_conversation_chat`, see "Cut switches"), so this mapping applies only when it is re-enabled |
| `routers/oauth.py::oauth_token` (165) and `utils/mcp_server/oauth.py::mcp_authorize_consent` (307) | browser pages that sign in with the Firebase JS SDK (`templates/oauth_authenticate.html`, `templates/mcp_oauth_authorize.html:9-12`) and post a `firebase_id_token` | Cut: `OMI_DISABLED_ROUTERS=oauth` and `OMI_DISABLED_ROUTES=GET /authorize;POST /authorize` (see "Cut switches"). Without Firebase those pages cannot produce a token. A Cognito hosted-UI consent page is follow-up work |
| `routers/apps.py:1864` (`POST /v1/apps/migrate-owner`) | anonymous-account migration | Cut with the `apps` router. The pool has no anonymous users |
| `routers/auth.py` | Firebase sign-in | Cut with the `auth` router |

**Tests (auth card).**

- New `tests/unit/test_auth_tokens.py`, with an RSA key pair and a stubbed
  JWKS endpoint. A valid access token returns `sub`. Each PyJWT failure in the
  type table raises its mapped type: expired, bad signature, wrong `iss`, any
  `aud` (a Cognito ID token), `alg` HS256 or none, a future `nbf`, a missing
  `client_id`, `token_use: id`, a disallowed `client_id`, and garbage input.
  For the key set: a connection error, a non-object body and an empty set each
  raise `AuthProviderUnavailable`. An unknown `kid` raises
  `AuthCredentialInvalid` after one refresh, and `AuthProviderUnavailable`
  when a second unknown `kid` arrives inside the cooldown. No PyJWT exception
  type escapes any case.
- New `tests/unit/test_auth_transport_mapping.py`, parametrized over every
  boundary in the table above × {invalid, expired, unavailable, saturated}. It
  asserts the status, detail and `Retry-After` for HTTP, and the close code
  (plus `auth_response: false` for `/v4/web/listen`) for WebSocket. The
  firmware case asserts the request still succeeds without the allowlisted
  release.
- `tests/unit/test_ws_auth_handshake.py`: the certificate-fetch case expects
  1013, not 4001. The revoked → 4004 case and the two message-sniffing cases
  (209, 228) are deleted. The unexpected-error case (266) expects 1011.
- `tests/unit/test_ws_auth_rejection_logging.py`: credential types log at
  warning and `AuthProviderUnavailable` at error.
  `docs/operational/ws-auth-rejection-severity.md` changes its table to the
  three types.
- `tests/unit/test_dependency_async_boundaries.py`: `get_current_user_id`
  still offloads to `critical_executor`, and an unavailable key set now gives
  503 (the case at 476 gives 401 for an invalid token).
- `tests/unit/test_verify_token_admin_and_local_dev_gating.py` keeps the
  `ADMIN_KEY` gating cases and loses the `'123'` local-development cases.
- 30 test modules stub `firebase_admin.auth` exception classes into
  `sys.modules` because `endpoints.py` imports them
  (`grep -rl "InvalidIdTokenError\|CertificateFetchError" backend/tests`).
  They drop those stubs. A guard test fails if `utils/other/endpoints.py`,
  `dependencies.py`, `utils/support_auth.py`, `routers/transcribe.py` or
  `routers/public_shared_conversation_chat.py` imports `firebase_admin`.

**User lookup adapter.** `database/auth.py::get_user_from_uid` keeps its
contract: it returns `None` or a dict with exactly the keys `uid`, `email`,
`email_verified`, `phone_number`, `display_name`, `photo_url` and `disabled`,
and it never raises. `get_user_name`, `get_user_full_name`,
`meeting_context_pack.resolve_owner_identity` and the email and notification
callers read those keys, so none of them change. Only the SDK boundary changes.
`_firebase_get_user` becomes `_identity_get_user(uid) -> IdentityRecord | None`,
which calls `AdminGetUser(UserPoolId=COGNITO_USER_POOL_ID, Username=uid)`
through a cached `cognito-idp` client in `COGNITO_REGION` (ap-southeast-4).

`AdminGetUser` returns a mapping, not an object. `Username`, `Enabled` and
`UserCreateDate` are top-level keys, and every user value is a string inside
`UserAttributes` as `{Name, Value}` pairs. The adapter folds that list into a
dict once and builds a frozen `IdentityRecord` dataclass:

| `IdentityRecord` field | Source | Conversion and default |
| --- | --- | --- |
| `uid` | attribute `sub` | must equal the requested uid (invariant below) |
| `email` | attribute `email` | string, `None` when absent |
| `email_verified` | attribute `email_verified` | `True` only for the string `"true"`; absent or anything else is `False` |
| `phone_number` | attribute `phone_number` | string, `None` when absent |
| `display_name` | attribute `name` | string, `None` when absent or empty. The pool schema has `name`; 7 of its 9 users set it |
| `photo_url` | attribute `picture` | string, `None` when absent. Firebase's `photo_url` has no Cognito field of that name; `picture` is the OIDC standard attribute the pool schema carries |
| `disabled` | top-level `Enabled` | `not Enabled`; a missing key reads as enabled |
| `creation_timestamp_ms` | top-level `UserCreateDate` | epoch milliseconds, replacing Firebase `user_metadata.creation_timestamp` |

`get_user_from_uid` builds its dict from the first seven fields, so the dict
keys and value types match what Firebase produced.

**Lookup key invariant.** The adapter passes the uid as `Username` and accepts
the response only when its `sub` attribute equals the requested uid exactly.
On a mismatch it logs `identity_lookup outcome=key_mismatch` and returns
`None`. The invariant holds because the pool's `UsernameAttributes` is
`["email"]` (CDK `signInAliases: { email: true }` in
`sauhsoj-account-portal/lib/constructs/cognito.ts:55`, immutable after pool
creation). In such a pool Cognito generates each username as the user's `sub`,
and `AdminGetUser` also accepts the email alias as `Username`. On 2026-11-24,
`list-users` showed `Username == sub` for all 9 users. The check closes the
alias path: a uid that happens to be an email address would otherwise resolve
to that user's record. A deploy check runs `describe-user-pool` and fails
unless `UsernameAttributes == ["email"]` and `AliasAttributes` is empty.

**Errors.** `get_user_from_uid` maps each outcome to its current behaviour:

| `AdminGetUser` outcome | Adapter | `get_user_from_uid` |
| --- | --- | --- |
| `UserNotFoundException` | returns `None` | `None`, as Firebase `UserNotFoundError` gives today |
| `sub` mismatch | returns `None` and logs `key_mismatch` | `None` |
| `NotAuthorizedException`, `AccessDeniedException`, `ResourceNotFoundException` | raises `IdentityLookupUnavailable` | logs `identity_lookup outcome=unavailable code=<code>` at error level, calls `record_fallback(component='other', reason='other', outcome='degraded')`, returns `None` |
| `TooManyRequestsException`, timeouts | botocore `standard` retry mode, 3 attempts, 2 s connect and read timeouts, then as above | `None` |
| empty uid | no call | `None` |

A misconfigured IAM policy or pool id therefore shows up as a fallback
counter instead of silently turning every owner into "The User".

**Other raw Firebase user reads** move to the same adapter, so no caller reads
a Firebase `UserRecord`:

| Site | Today | Port |
| --- | --- | --- |
| `utils/notifications.py:32` `_get_user` | `auth.get_user`, then `.display_name` and `.email` (559-561) | `_identity_get_user`, same attribute names |
| `routers/mcp.py:335` `_get_user_contact` | `.display_name`, `.email`, `.phone_number` | `_identity_get_user` |
| `routers/referrals.py:99` | `user_metadata.creation_timestamp` | `IdentityRecord.creation_timestamp_ms`. The referral routes are deferred but served (census "Partition appendix") |
| `routers/support.py:32` `resolve_support_target` | `get_user_by_email(email).uid` | `AdminGetUser(Username=email)` returns `sub`, since email is the username attribute. `UserNotFoundException` → 404 |
| `services/users/account_deletion.py:487`, `:631` | `get_user`, `revoke_refresh_tokens` | Existence check uses `_identity_get_user`. Revocation does nothing in the shared pool: `AdminUserGlobalSignOut` would also sign the user out of every other `sauhsoj.wtf` app. The account-deletion fence (census, "Shared auth chain") already refuses the user's remaining access tokens |
| `utils/other/endpoints.py:816` `delete_account` | `auth.delete_user` | Deletes no Cognito user. The pool is shared, so omi deletes only its own data |
| `utils/other/endpoints.py:139` `get_user` | `auth.get_user` | Deleted. No production code calls it; the seven unit tests that assign `endpoints.get_user = MagicMock()` drop that line |

The task role gets `cognito-idp:AdminGetUser` on the pool ARN in
ap-southeast-4, which is cross-region from the ap-southeast-2 task, and
nothing else in that pool. `AdminDeleteUser`, `AdminUserGlobalSignOut` and
`ListUsers` are not granted.

**Rejected: `ListUsers` with a `sub` filter.** It needs `cognito-idp:ListUsers`,
which lets the task enumerate every user of the shared pool, and it returns a
list to page and disambiguate. With `Username == sub` enforced, `AdminGetUser`
is one exact read.

**Tests (auth card).** With a botocore `Stubber` on the `cognito-idp` client:

- A full `AdminGetUser` response yields the seven-key dict with Python types:
  `bool` for `email_verified` and `disabled`, `str` or `None` for the rest.
- `email_verified` of `"false"`, `"FALSE"` and absent each read as `False`.
  `Enabled: False` gives `disabled: True`. Absent `name`, `picture` and
  `phone_number` give `None`.
- A response whose `sub` differs from the requested uid returns `None`.
- `UserNotFoundException` returns `None` with no fallback. `AccessDeniedException`
  returns `None`, logs `unavailable` and records one fallback.
- `get_user_name` returns the first word of `name`. With no `name` it falls
  through to the Firestore profile, as `tests/unit/test_user_name_resolution.py`
  pins today.
- The tests that patch `_firebase_get_user` (`test_user_name_resolution.py`,
  `test_daily_summary_selection_mode.py`, `test_transcript_file_import.py`)
  and `notifications._get_user` (`test_notification_async_boundaries.py`)
  patch `_identity_get_user` instead and keep their assertions.
- Deployed: `GET /v2/messages` after a chat turn shows the owner's `name` in
  the system prompt's user name (`utils/llm/chat.py:525`).

**Settings that must hold:**

- `ADMIN_KEY_AUTH_ENABLED=false`, because the default `true` enables
  `<ADMIN_KEY><uid>` impersonation in `verify_token`.
- `LOCAL_DEVELOPMENT` unset. Its `'123'` uid bypass in `verify_token` fires
  when no Google credential variable is set, which will be true on AWS.
  The new verifier must drop that branch.
- `OMI_LOCAL_AUTH_SIGNING_KEY_PATH` unset. Under `OMI_ENV_STAGE=dev` the
  backend refuses to start with it set ("Client: non-production auth paths").

**Accepted gaps:**

- Offline verification does not see revoked tokens. Accepted with a 60-minute
  access-token lifetime.
- A UUID `sub` passes `utils/referral_campaign.py` `UID_PATTERN`, but
  `FIREBASE_UID_RE` in `utils/error_class_fingerprint.py` will not redact it in
  logs. This is a minor log-privacy gap to fix in the auth card.
- `utils/api_key_families.py::api_key_family` classifies any JWT as
  `FIREBASE_FAMILY`. That label is harmless.

**New app client**, added in `~/src/sauhsoj-account-portal/lib/constructs/cognito.ts`:

| Setting | Value |
| --- | --- |
| Construct / name | `OmiMobileClient` / `omi-mobile` |
| Secret | none (public client) |
| OAuth flows | authorization code with PKCE only. No implicit grant |
| Scopes | `openid`, `email`, `profile` |
| Identity providers | `COGNITO` |
| Callback URLs | `omi://auth/callback`, `omi-beta://auth/callback`, `omi-dev://auth/callback` |
| Logout URLs | `omi://auth/logout`, `omi-beta://auth/logout`, `omi-dev://auth/logout` |
| Explicit auth flows | `ALLOW_REFRESH_TOKEN_AUTH`, `ALLOW_USER_AUTH` |
| Token validity | access 60 min, ID 60 min, refresh 30 days |
| Token revocation | enabled |
| Prevent user-existence errors | enabled |
| Managed login | a managed-login branding resource for this client |
| Stack output | `OmiMobileClientId` |

Do not reuse the existing `AppClient`. It allows the implicit grant and an
admin scope. Callback schemes are registered in
`app/android/app/src/{dev,prod}/AndroidManifest.xml` and through
`AUTH_CALLBACK_SCHEME` in the iOS xcconfigs and `Info.plist`. Risk: the `omi://`
scheme collides with the official Omi app if both are installed on one device.
The fork can switch to a distinct scheme by changing the three callback values.

### Auth: client session migration

FirebaseAuth is a process-wide identity boundary in the app, not a detail of
`auth_service.dart`. Startup restore, account switching, outbox ownership,
background work, token refresh and sign-out all read `FirebaseAuth.instance`
directly. Repointing only the sign-in call would leave those bound to Firebase,
and the sign-in methods return Firebase `UserCredential`, which cannot carry a
Cognito session.

**Decision.** Extend the existing provider-neutral seam instead of adding a
parallel one. `AuthTokenGateway` (`services/auth/auth_token_result.dart:80`)
already exposes `currentUser` as an `AuthUserSnapshot` (60), `forceRefresh` as
a `RefreshedAuthToken` (73), and `signOut`. Its production implementation is
`_FirebaseAuthTokenGateway` (`services/auth_service.dart:27`), and 25 test and
harness files implement it as fakes (`git grep -l "implements AuthTokenGateway"`).
`AuthTokenGateway` keeps those three members unchanged, so the fakes keep
compiling. A new `AuthSessionGateway extends AuthTokenGateway` adds the session
members below, and `AuthService` holds an `AuthSessionGateway`. See
"Token-only injection seams" below for how the existing fakes reach that
field. The members:

| Member | Contract |
| --- | --- |
| `AuthUserSnapshot? get currentUser` | Synchronous, from the in-memory session. `uid` is the Cognito `sub` |
| `Stream<AuthUserSnapshot?> userChanges()` | The owner-transition stream. Each subscription first receives the current owner (`currentUser`, possibly `null`), then every transition: `restore()` completing, sign-in, sign-out, account switch, and a terminal refresh failure (`null`). Like Firebase's `authStateChanges()`, it replays on listen, so a listener attached after a cold restore still sees the owner. Replaces `authStateChanges()` and the UID-distinct `idTokenChanges()` listener (see "Auth listener migration") |
| `Stream<AuthTokenRefreshed> tokenChanges()` | Refresh-only, not replayed. Emits after each successful `forceRefresh()` or background refresh, with `ownerUid` (the `sub` the refresh token belongs to) and the new `RefreshedAuthToken`. A grant that completes after the session it started from was signed out or replaced is discarded inside the gateway: no store write and no emission. Siri's token mirror is its only consumer |
| `Future<RefreshedAuthToken?> forceRefresh()` | Refresh-token grant against `/oauth2/token`. A failed grant throws `AuthRefreshException(code, terminal:)`: token-endpoint error `invalid_grant`, `invalid_client` or `unauthorized_client` is terminal, and HTTP 429, 5xx, a timeout, a socket error or an unparseable body is transient (see "Refresh failures" in "Client: non-production auth paths") |
| `Future<void> restore()` | Reads the stored session from `flutter_secure_storage`. No network |
| `Future<AuthSignInResult> signIn()` | Hosted UI authorization code with PKCE. `AuthSignInResult` holds the snapshot and an `isNewUser` flag, replacing `UserCredential` |
| `Future<void> signOut()` | `/oauth2/revoke` on the refresh token, local wipe, then hosted-UI `/logout` |
| `Future<void> updateDisplayName(String)` | Local profile field only. The pool is admin-managed |

**Token-only injection seams.** Widening the held field also changes what the
seams that receive a gateway must supply. Two seams take a gateway from
outside `auth_service.dart`, and both keep accepting `AuthTokenGateway`:

| Seam | Callers today | Port |
| --- | --- | --- |
| `AuthService.forTesting({required AuthTokenGateway tokenGateway, ...})` (`auth_service.dart:106-125`) | 15 test and harness files (`git grep -l "AuthService.forTesting(" app/test app/integration_test`), every one passing a token-only fake | Parameter type unchanged. The initializer assigns `_gateway = asAuthSessionGateway(tokenGateway)` |
| `installLocalHarnessTokenGateway(AuthTokenGateway)` (`auth_service.dart:136`) | 11 test and harness files (`git grep -l "installLocalHarnessTokenGateway(" app/test app/integration_test`) | Signature and both assertions unchanged. Assigns `_instance._gateway = asAuthSessionGateway(gateway)` |

`asAuthSessionGateway` lives in `services/auth/token_only_session_adapter.dart`
and is the only conversion. It returns the argument when it already is an
`AuthSessionGateway`, so a session fake passes through, and otherwise wraps it
in the private `_TokenOnlySessionAdapter`:

- `currentUser`, `forceRefresh()` and `signOut()` delegate to the wrapped
  gateway.
- `userChanges()` emits `currentUser` on each listen, then nothing.
  `tokenChanges()` never emits.
- `restore()` does nothing.
- `signIn()` and `updateDisplayName()` throw `UnsupportedError`. No token-only
  caller reaches them today.

No seam casts a gateway, and no caller of either seam changes. The production
constructor `AuthService._internal()` assigns the selected session gateway
directly. `AuthService` stores one gateway field (`_tokenGateway` is renamed
`_gateway`), so every read in `auth_service.dart` goes through the session
type. `forTesting` drops `firebaseAuth` and `authorizeProviderLink` with the
link paths; their only caller, `test/unit/auth_provider_link_session_test.dart`,
is deleted with them ("Client: Firebase retirement").

The direct consumers below never hold a gateway. `AuthService` gains
`currentUser`, `userChanges()`, `tokenChanges()` and `restoreSession()`, each
delegating to the held gateway, and consumers call them on
`AuthService.instance`. A test that injects a token-only fake through either
seam therefore sees the adapter's behaviour on those paths.

**Compile coverage.** `test/unit/auth_service_token_only_seam_test.dart`
declares a fake that implements only `AuthTokenGateway`, passes it to
`AuthService.forTesting(tokenGateway: fake)` with no cast, and asserts that
`refreshIdToken()` reaches the fake's `forceRefresh`, that `userChanges()`
emits the fake's `currentUser` once, and that `restoreSession()` completes. A
second case passes an `AuthSessionGateway` fake and asserts its own
`userChanges()` stream is the one observed, so the pass-through is not
wrapped. `flutter analyze` and this test fail if either seam's parameter
narrows to `AuthSessionGateway`.

`CognitoAuthSessionGateway` implements it. It stores the access, ID and refresh
tokens in `flutter_secure_storage` (already pinned at `app/pubspec.yaml:79`) and
restores them before `runApp`. `isAnonymous` is always false. The anonymous
migration and link paths (`auth_provider.dart` lines 30-48, `auth_service.dart`
1166-1199) are deleted, because the pool has no anonymous users.

**Direct consumers to move onto the gateway** (paths relative to `app/lib/`):

| File | Lines | Use |
| --- | --- | --- |
| `main.dart` | 306 | Auth emulator setup. Deleted |
| `main.dart` | 351, 370, 383 | Restore, bootstrap and identity checks on startup |
| `main.dart` | 412, 418 | Email and uid for crash and analytics identity |
| `main.dart` | 634 | Resume-time owner check |
| `services/auth_service.dart` | 30, 42, 48, 176 | The current gateway implementation |
| `services/auth_service.dart` | 247, 284 | Google and Apple sign-in. Deleted |
| `services/auth_service.dart` | 648 `authenticateWithProvider`, 842 `_signInWithOAuthCredentials` | Becomes `signIn()` against `/oauth2/authorize` |
| `services/auth_service.dart` | 791 `signInWithLocalDevToken` | Becomes `signInLocalDev({uid})` on the local issuer gateway ("Client: non-production auth paths"). Its callers are `providers/auth_provider.dart:210` `onLocalDevSignIn` and physical qualification at `main.dart:357` |
| `services/auth_service.dart` | 156 `_terminalTokenErrorCodes`, 578 `on FirebaseAuthException` | Becomes `on AuthRefreshException`. The gateway decides terminal or transient, so the Firebase code set is deleted |
| `services/auth_service.dart` | 405-480 `getIdToken` → `_scheduleLocalDevRecovery` | The re-mint recovery is deleted ("Client: non-production auth paths") |
| `services/auth_service.dart` | 106 `AuthService.forTesting`, 136 `installLocalHarnessTokenGateway` | Both keep their `AuthTokenGateway` parameter and wrap it with `asAuthSessionGateway` ("Token-only injection seams") |
| `pages/onboarding/auth.dart` | 54, 89, 122-130 | Sign-in buttons. The Google and Apple buttons become one hosted-UI button, and the local-development button keys off the selected gateway instead of the profile |
| `services/auth_service.dart` | 513-580 `refreshIdToken` | Becomes `forceRefresh()` |
| `services/auth_service.dart` | 993, 1024 | Display-name update. Becomes `updateDisplayName` |
| `providers/auth_provider.dart` | 50, 80, 99, 187, 190 | Signed-in and owner checks |
| `providers/auth_provider.dart` | 116 `authStateChanges`, 141 and 144 `idTokenChanges` | 116 and 144 move onto `userChanges()`. The Siri-only listener at 141 is split between `userChanges()` and `tokenChanges()`. See "Auth listener migration" |
| `providers/auth_provider.dart` | 236, 268, 311-343 | `UserCredential` sign-in flow. Becomes `AuthSignInResult` |
| `services/onboarding_sync_runtime.dart` | 34 | Auth listener that wakes onboarding sync. Moves to `AuthService.instance.userChanges()`, whose replay keeps the wake on listen that `authStateChanges()` gives today |
| `services/on_device/on_device_background.dart` | 35, 49 | Owner check and auth listener for background work. 49 moves to `userChanges()`; its subscription type becomes `StreamSubscription<AuthUserSnapshot?>` |
| `services/siri_integration.dart` | 1051 | Owner check before opening a Siri result |
| `services/telemetry/client_telemetry_transport.dart` | 18, 33 | Telemetry owner id and token |
| `pages/chat/widgets/content_blocks/edit_receipt_block.dart` | 253, 258 | Owner check for receipt undo |
| `pages/home/home_deep_links.dart` | 205, 208, 256, 260, 291, 293 | Owner checks on deep-link resolution |
| `pages/home/item_list_sheet.dart` | 60, 66 | Owner check |
| `pages/onboarding/wrapper.dart` | 627-629 | Email, name and uid for onboarding |
| `pages/onboarding/variants/yinka/yinka_onboarding_flow.dart` | 156-158 | Same |
| `pages/settings/change_name_widget.dart` | 20 | Firebase `User` field |
| `utils/auth/sign_in_failure.dart` | 32 | `FirebaseAuthException` mapping. Maps OAuth error codes instead |

**Auth listener migration.** Firebase's `idTokenChanges()` is not only a
refresh stream. It is a `Stream<User?>` that replays the current user on listen
and emits on sign-in, sign-out and every refresh. `AuthProvider` relies on all
three (`providers/auth_provider.dart:116-167`), so its three listeners do not
map one-to-one onto a refresh-only stream:

| Listener today | What it depends on | Port |
| --- | --- | --- |
| 116 `authStateChanges().distinct(uid)` | Replay on listen, sign-in, sign-out (`null`) | `AuthService.instance.userChanges().distinct((p, n) => p?.uid == n?.uid)`. Body unchanged apart from the type: `User?` becomes `AuthUserSnapshot?`, and the `isAnonymous` checks read the snapshot field, which is always false |
| 144 `idTokenChanges().distinct(uid)`, the owner and token reset | Replay on listen, so a cold restore runs the token check once. A `null` event on sign-out or revocation, which clears `SharedPreferencesUtil().authToken`, `tokenExpirationTime` and `authToken`. The re-authentication path (`_requiresReauthentication`, empty or expired cached token → `getIdToken()`) on each owner change | `userChanges().distinct((p, n) => p?.uid == n?.uid)`, a second subscription with the same body and type change. Every input it needs is an owner transition, which `userChanges()` carries. It never needed refreshes, because `distinct` by uid already dropped them |
| 141 `idTokenChanges()`, Siri only | Replay on listen and every refresh, to keep the native Keychain mirror current. Its `user` carries the token through `getIdTokenResult()` | Split by event kind. (a) Owner transitions, including the cold-restore replay, already reach Siri through the 116 listener: `SiriIntegration.accountChanged(user)` (`siri_integration.dart:527`, now taking `AuthUserSnapshot?`) ends in `refreshSession(user, AuthService.instance.currentAccessToken)` at 575 for a non-null owner, so the mirror is published without waiting for a refresh. (b) Refreshes: the 141 subscription becomes `tokenChanges().listen(...)`, which calls `refreshSession(AuthService.instance.currentUser!, event.token)` only when `event.ownerUid == AuthService.instance.currentUser?.uid`, and otherwise drops the event |

- `AuthTokenRefreshed` is a new value type beside `RefreshedAuthToken` in
  `services/auth/auth_token_result.dart`:
  `AuthTokenRefreshed({required String ownerUid, required RefreshedAuthToken token})`.
  `RefreshedAuthToken` and the `forceRefresh()` return type stay unchanged,
  so `AuthTokenGateway` and its 25 fakes do not change.
- `AuthService.currentAccessToken` returns the cached `RefreshedAuthToken` of
  the current session, or `null`. It reads the gateway's in-memory session and
  does no network call.
- Late refreshes are fenced twice. Inside `CognitoAuthSessionGateway`, each
  grant captures the session epoch it started from, and a response that
  arrives after `signOut()` or a new `signIn()` bumped the epoch is discarded
  before it is stored or emitted. In Dart, the Siri listener compares
  `ownerUid`, and `SiriIntegration.refreshSession` keeps its own
  `_accountGeneration` and `_uid` checks (`siri_integration.dart:707-740`).
- A terminal refresh failure clears the session in the gateway and emits
  `null` on `userChanges()`, as Firebase emits `null` on revocation today.
  `AuthService.sessionExpiredEvents` still fires, so the 168-180 listener
  keeps its reauthentication prompt.
- `AuthService.handleAuthUserChanged(uid)` (384) is still called from both
  owner listeners, so `_invalidateRefreshes` bumps `_sessionGeneration` on
  every owner change, as it does today.

**Tests (`test/unit/auth_listener_migration_test.dart`).** A fake
`AuthSessionGateway` with a broadcast controller per stream:

1. **Cold restore before listener attachment.** `restore()` completes with
   owner `A` before `AuthProvider` subscribes. On subscription, both owner
   listeners run once with `A`, the token check calls `getIdToken()` when the
   cached token is empty, and Siri's `refreshSession` receives `A` and the
   restored token, with no refresh event emitted.
2. **Sign-out without refresh.** With owner `A` signed in, `signOut()` emits
   `null` on `userChanges()` and nothing on `tokenChanges()`. The test asserts
   that `SharedPreferencesUtil().authToken` is empty,
   `tokenExpirationTime == 0`, `authToken` is `null`, and
   `SiriIntegration.accountChanged(null)` ran.
3. **A previous owner's late refresh.** A refresh starts for `A`, then the
   user switches to `B`. The fake completes `A`'s grant after the switch. The
   gateway test asserts nothing is stored or emitted. The provider test
   injects a stale `AuthTokenRefreshed(ownerUid: 'A', ...)` directly and
   asserts that Siri's mirror still holds `B`'s token.
4. **Refresh for the current owner.** A refresh for `B` calls
   `refreshSession` once with the new token. Neither owner listener runs and
   `handleAuthUserChanged` is not called.
5. `onboarding_sync_runtime` and `on_device_background` receive the replayed
   owner on subscription, and `on_device_background` cancels its runner when
   `userChanges()` emits a different uid.

### Client: Firebase retirement

Removing the Firebase packages breaks compilation unless every owner that
imports them or calls them at startup moves in the same change. The census
below is every `package:firebase_*`, `google_sign_in` and `sign_in_with_apple`
import in `app/lib/`, every Firebase symbol use outside those imports, and every
native and build file that links a Firebase SDK. The `firebase_auth` consumers
are in the table above. Paths are relative to `app/`.

**Startup (`lib/main.dart`).**

| Lines | Today | Port |
| --- | --- | --- |
| 24-27, 53-54, 58 | imports `firebase_auth`, `firebase_core`, `firebase_crashlytics`, `firebase_messaging`, `firebase_options_local.dart`, `firebase_options_prod.dart`, `startup_firebase.dart` | removed |
| 120 | imports `utils/debugging/crashlytics_manager.dart` | imports `utils/debugging/crash_reporter.dart` |
| 131-147 | `_firebaseOptionsForFlavor`, `_ensureFirebaseApp` | deleted |
| 150-154 | `onDeviceOverflowBackground` initializes Firebase, then Opus | keeps the `vm:entry-point`. Its `initialize` calls `AuthService.instance.restoreSession()`, which delegates to the held gateway's `restore()` (reads `flutter_secure_storage`, no network) instead of `_ensureFirebaseApp`, because `on_device_background.dart:35,49` now asks the gateway for the owner |
| 157-196 | `_firebaseMessagingBackgroundHandler(RemoteMessage)` | deleted. With no FCM there is no background data message. The handlers it called (`ActionItemNotificationHandler`, `MergeNotificationHandler`, `ImportantConversationNotificationHandler`, `ChatAnswerNotificationHandler`) stay, because the foreground paths and tests use them |
| 214-245 `_reportBootCrash` | journals breadcrumbs, then returns if `Firebase.apps.isEmpty`, else writes to `FirebaseCrashlytics` | journals breadcrumbs, then calls `CrashReporter.instance.recordBoot(kind, error, stack, details: details, fatal: fatal, origin: errorOrigin)`. The `Firebase.apps` guard goes |
| 270 | `startupStage('firebase_init', _ensureFirebaseApp)` | deleted. The `auth_restore` stage that `CognitoAuthSessionGateway` adds runs in the same position, before `BootCrashHandlers.install` |
| 272-300 | `BootCrashHandlers.install(initialize: CrashlyticsManager.init, ...)` | `initialize: CrashReporter.init`. Handler order is unchanged, so `test/unit/boot_crash_handlers_test.dart` keeps passing |
| 303-308 | Firebase Auth emulator stage | deleted |
| 312 | `NotificationService.instance.initialize` | unchanged call. The instance is the local service below |
| 314-317 | `FirebaseMessaging.onBackgroundMessage(...)` behind `isFCMSupported` | deleted. `PlatformManager.isFCMSupported` (`utils/platform/platform_manager.dart:99`) is deleted with it; it has no other reader |
| 408 | `CrashlyticsManager.init` under physical qualification | `CrashReporter.init` |
| 590-591 | AwesomeNotifications action listener and isolate port | unchanged. Local notification taps keep routing through `NotificationUtil.onActionReceivedMethod` (`services/notifications.dart:42`) to `handleFcmDataTap` |

**Notifications.** `services/notifications/notification_service.dart` imports
`notification_service_fcm.dart` unconditionally (line 5), and that file imports
`firebase_messaging` (line 10). Both move:

- New `services/notifications/notification_service_local.dart` with
  `_LocalNotificationService implements NotificationInterface` and
  `createNotificationService()`. `notification_service.dart` imports it in
  place of the FCM file, and its header comment says local-only.
- These members move from `_FCMNotificationService` unchanged: `initialize`
  (locale load, channel, `_initializeAwesomeNotifications`, badge reset),
  `showNotification`, `createNotification`, `clearNotification`,
  `hasNotificationPermissions` and `getTimeZone`. Every local producer
  (`sync_health_watchdog.dart:157`, `device_provider.dart:649,731`,
  `user_provider.dart:484-565`) keeps its behaviour.
- `requestNotificationPermissions` keeps the AwesomeNotifications permission
  request and drops the `register()` side effect.
- `register`, `saveFcmToken`, `saveNotificationToken` and `listenForMessages`
  return immediately. Their callers (`app_shell.dart:453`, `home/page.dart:160-161`,
  `auth_provider.dart:345`, `onboarding_provider.dart:233`) are unchanged.
- `listenForServerMessages` returns a broadcast stream that never emits, so
  Home's subscription (`home/page.dart:818`) stays valid.
- `notification_service_fcm.dart` is deleted. `fcm_token_registration.dart`
  has no Firebase import and stays, because `pages/settings/sign_out.dart:9`
  and `backend/http/api/notifications.dart:6` import its order key.
  `test/services/fcm_registration_admission_test.dart` is deleted with the
  FCM service.

This is what "NotificationService becomes local-only" means in the cut list:
no push token is read or sent, and local notifications still show.

**Crash and log sink.** `utils/debugging/crashlytics_manager.dart` and
`utils/logger.dart:4` import `firebase_crashlytics`. The port renames the
manager to `CrashReporter` in `utils/debugging/crash_reporter.dart` and keeps
its public members (`init`, `applyBuildProvenanceKeys`, `identifyUser`,
`logInfo`/`logError`/`logWarn`/`logDebug`/`logVerbose`, `setUserAttribute`,
`setEnabled`, `reportCrash`, `reportNonFatal`, `getNavigatorObserver`,
`isSupported`), so its callers change only the type name:
`platform_manager.dart:14,34`, `analytics_manager.dart:39,119-234`, `main.dart`,
`test/unit/physical_qualification_test.dart`,
`test/unit/build_provenance_registration_test.dart` and
`integration_test/perf/production_shell.dart`.

- The MVP sink is local. `reportCrash`, `reportNonFatal` and `recordBoot`
  append the error, stack, attributes and build provenance as one JSON line to
  a new bounded file, `crash_reports.jsonl` in the app documents directory
  (newest 200 entries; the writer drops the oldest line past that). They also
  call `DebugLogManager.logError` (`utils/debug_log_manager.dart:166`), which
  writes only when the user has turned on developer logs (`_append`, 99).
  `DebugLogManager.listLogFiles` (115), which today matches only
  `omi_debug_*.log`, also returns `crash_reports.jsonl`, so the
  developer settings "share logs" action (`pages/settings/developer.dart:86`)
  attaches it. `log*` calls append
  to `BootJournal`'s breadcrumbs. `setUserAttribute` and `identifyUser` keep a
  bounded in-memory map that the next report includes. `isSupported` is
  `false`.
- `reportNonFatal` keeps `recordNonFatalFailure`
  (`utils/debugging/non_fatal_reporter.dart`, no Firebase import), so a sink
  failure still cannot escape into the global error handler.
- `logger.dart`: `CrashlyticsTalkerObserver` becomes `CrashReporterTalkerObserver`,
  which calls `CrashReporter.instance.reportNonFatal`. The Crashlytics import goes.
- `test/support/crashlytics_recorder.dart` (a Crashlytics method-channel fake
  used by `capture_provider_test.dart` and `force_processing_placeholder_test.dart`)
  becomes `crash_reporter_recorder.dart`, a fake `CrashReporter` sink with the
  same `recordErrors` assertions.
- Rejected: keeping Crashlytics. It needs `firebase_core` and a Firebase
  project, which this port removes. A remote crash sink on AWS is follow-up
  work and plugs in behind `CrashReporter` without touching its callers.

**Environment and qualification.**

- `env/env.dart:10-15,139` (`firebaseAuthEmulatorHost`/`Port`) and `166-172`
  (`validateFirebaseProject`) are deleted. `env/environment_profile.dart`
  drops `firebaseProjectId` and `usesFirebaseAuthEmulator`, and
  `test/unit/env_test.dart:56,63,77` drops those assertions.
- Physical qualification, the hermetic journeys, the simulator lane and the
  session harness sign in through the local issuer instead of the Auth
  emulator. "Client: non-production auth paths" below owns every one of those
  entrypoints, including `env/physical_qualification.dart` and
  `ios/Runner/AppDelegate.swift:302-304`.

**iOS Siri (native).** `ios/Runner/SiriIntegration/SiriSession.swift`,
`SiriBridge.swift` and `SiriDebugProbe.swift` import `FirebaseAuth` and
`FirebaseCore`. They authorize each Siri request by reading
`Auth.auth().currentUser` and fetch a fresh token with `getIDToken`
(`SiriSession.swift:119-190`), and `SiriNativeAuthFence` listens to Firebase
auth state (`SiriBridge.swift:262-300`). The census keeps Siri App Intents in
the MVP, so the native owner check moves onto the session mirror that Dart
already publishes (`siri_integration.dart:707-742`, `publishSessionConfig`):

- `refreshSession` takes an `AuthUserSnapshot` and a `RefreshedAuthToken` in
  place of the Firebase `User` and its `getIdTokenResult()`. It runs on every
  owner transition and on every current-owner refresh, so the Keychain mirror
  always holds the newest access token and its `exp`. Its callers move with
  it: `auth_provider.dart:141-143`, which becomes the `userChanges()` plus
  owner-checked `tokenChanges()` pair in "Auth listener migration", and
  `siri_integration.dart:575`, which passes `AuthService.instance.currentUser`
  and `AuthService.instance.currentAccessToken`.
- `requireFirebaseOwner` becomes `requireMirroredOwner(uid)`: the current
  config's uid must equal `uid` and the mirrored token must exist. It keeps the
  protected-data branch (`setAuthResolutionPending`).
- `token(for:)` returns the mirrored token while it has more than 60 s left,
  the same expiry check it already applies to the fallback path (176-178).
  Otherwise it throws `Failure.auth`, and the intent asks the user to open Omi.
  The refresh token is not mirrored to native code.
- `SiriNativeAuthFence` is deleted. Dart already calls `accountChanged` and
  `prepareForSignOut` (`siri_integration.dart:492-527`) on sign-out and
  account switch, and it now drives them from `userChanges()`.
- `SiriDebugProbe.swift`'s Firebase Auth-emulator probes (the
  `FirebaseApp.configure` blocks at 301, 966 and 1022) are deleted. They
  compile only under `OMI_SIRI_PROBE`.
- Accepted gap: a Siri request more than 60 minutes after the app last
  refreshed its token fails until the app is opened. Rejected: mirroring the
  refresh token into the Keychain for native refresh. It widens where a
  30-day credential lives for a convenience feature.

**Build files and config.**

- `pubspec.yaml`: remove `firebase_core`, `firebase_auth`, `firebase_messaging`,
  `firebase_crashlytics`, `google_sign_in` and `sign_in_with_apple` (40-47),
  `google_sign_in_ios` (161), and the dev dependencies
  `firebase_core_platform_interface` (178) and
  `firebase_messaging_platform_interface` (197). The
  `enable-swift-package-manager: false` setting (209-215) stays; its Firebase
  reason goes, and re-enabling SPM is a separate change.
- Dart files deleted: `startup_firebase.dart`, `firebase_options_local.dart`,
  the generated `firebase_options_prod.dart` (gitignored),
  `utils/debugging/crashlytics_manager.dart`,
  `services/notifications/notification_service_fcm.dart`,
  `test/unit/startup_firebase_duplicate_app_test.dart` and
  `test/unit/firebase_local_options_test.dart`.
- Android: the Google services and Crashlytics plugins
  (`android/settings.gradle:23-24`, `android/app/build.gradle:4-5`), the
  `com.google.firebase` keep and dontwarn rules (`android/app/proguard-rules.pro:50-55`),
  the `FirebaseInitProvider` removal in
  `android/app/src/heavyPerf/AndroidManifest.xml:5-6` (nothing to remove once
  the SDK is gone), and the copied `google-services.json` files.
- iOS: both "Copy Google Plist file" build phases and every
  `GoogleService-Info.plist` reference in `ios/Runner.xcodeproj/project.pbxproj`
  (26, 76, 434, 656, 997, 1031, 1055, 1106), and the plist files under
  `ios/Config/{Dev,Prod}/`. `ios/ImageNotification/NotificationService.swift`
  imports `FirebaseMessaging` but no Xcode target builds it; delete the
  directory.
- Setup scripts: the Firebase copy steps in `setup.sh:111-146`, `test.sh:42-52`,
  `setup/scripts/setup.ps1:50-58` and `setup-personal.sh:19-53`, and the
  `setup/prebuilt/` and `setup/release-firebase/` Firebase files.
- Tests that import Firebase test interfaces move to an `AuthSessionGateway`
  fake: `test/services/siri_integration_test.dart`,
  `test/utils/auth/sign_in_failure_test.dart`,
  `test/unit/authenticated_request_401_test.dart`,
  `test/unit/auth_service_token_result_test.dart`,
  `test/widgets/home_calendar_filter_test.dart`,
  `test/widgets/home_announcement_timer_test.dart`,
  `test/widgets/home_product_mounted_guard_test.dart`,
  `test/providers/device_provider_fully_charged_alert_test.dart` and
  `test/providers/device_provider_disconnect_telemetry_test.dart`.
- Tests and harnesses that construct `FirebaseAuthException` to script a
  refresh outcome throw `AuthRefreshException` instead ("Refresh failures"
  below): `integration_test/journeys/support/hermetic_boot.dart`,
  `test/unit/auth_service_token_result_test.dart`,
  `test/unit/authenticated_request_401_test.dart`,
  `test/unit/token_refresh_loop_test.dart` and
  `test/utils/auth/sign_in_failure_test.dart`.
- `test/unit/auth_provider_link_session_test.dart` is deleted. Its five cases
  cover Google and Apple provider linking and credential collisions, which go
  with the link paths, and it is the only caller of the `firebaseAuth` and
  `authorizeProviderLink` parameters of `AuthService.forTesting`.
- `integration_test/perf/production_shell.dart` imports `firebase_auth`,
  `firebase_core`, `firebase_crashlytics`, `firebase_messaging` and
  `firebase_options_local.dart` (18-21, 46). It is generated from `main.dart`
  by `app/tool/perf_shell.py`. The auth card regenerates it after the
  `main.dart` changes, and `python3 app/tool/perf_shell.py --check` (run by
  `app/test.sh:15` and the `mobile-perf-shell-fidelity` entry of
  `.github/checks-manifest.yaml`) passes on the result.

**Compile and startup checks (auth card).**

1. No Firebase reference is left. `grep -rE "package:(firebase_|google_sign_in|sign_in_with_apple)" app/lib app/test app/integration_test`,
   `grep -rE "import Firebase|FirebaseApp|FIRMessaging" app/ios app/macos` and
   `grep -rE "google-services|firebase" app/android --include=*.gradle --include=*.pro`
   each return nothing, and `flutter pub deps --style=list` lists no
   `firebase_` package.
2. `flutter analyze` is clean, and `flutter build apk --flavor dev` and
   `flutter build ios --flavor dev --no-codesign` both succeed with the fork's
   dart-defines.
3. A host test runs `_init()` with a fake `AuthSessionGateway`, the
   AwesomeNotifications platform fake, and no Firebase method-channel mocks.
   It asserts that `BootJournal` records every stage through
   `service_manager_init` and records no `firebase_init` stage.
4. A host test of `_LocalNotificationService`: `initialize` creates the
   `channel` channel. `createNotification` presents when permission is granted
   and returns false when it is not. `register` and `saveFcmToken` make no HTTP
   call (no `POST /v1/users/fcm-token`). `listenForServerMessages` emits
   nothing.
5. A host test throws from an `_init` stage and asserts that
   `CrashReporter`'s recording fake receives one fatal boot report, and that
   `crash_reports.jsonl` holds it with developer logs off.
6. On an Android device and an iOS device: cold start reaches Home signed in.
   A sync-health or fully-charged local notification shows, and tapping it
   opens its route. A Siri "add a memory" intent succeeds within an hour of
   opening the app, and asks to open Omi after the mirrored token expires.

**Acceptance check for the auth card:** checks 1-6 pass, and sign-in, cold
restore, sign-out and account switch work against the pool.

### Client: non-production auth paths

Five entrypoints sign in without a person at the hosted UI, and each one
depends on the Firebase Auth emulator or on Firebase exception types today:

- **Physical qualification.** `main.dart:350-359` calls
  `signInWithLocalDevToken(uid: fixtureUid)` under
  `OMI_PHYSICAL_QUALIFICATION`. `PhysicalQualification.install`
  (`env/physical_qualification.dart:126-158`) requires a private emulator host
  and the three native Firebase collection flags. The fixture backend
  (`scripts/dev-harness/physical_capture_fixtures/server.py`) mints an
  unsigned custom token at `/v1/auth/local-dev/custom-token` (218) and checks
  each bearer token through the emulator's `accounts:lookup` (179-191).
- **Hermetic journeys.** `integration_test/journeys/support/hermetic_boot.dart`
  installs token-only fakes through `installLocalHarnessTokenGateway`, and
  `ScriptableGateway.forceRefresh` throws `FirebaseAuthException` to script
  terminal and transient outcomes (188-200). j4 asserts the local-dev re-mint
  reaches `POST /v1/auth/local-dev/custom-token`
  (`j4_expired_session_recovery_test.dart:52-63`).
- **Simulator lane.** `run_journeys.sh --lane simulator` boots the real app
  against the session harness. The journeys README (60, 65) says it uses real
  FirebaseAuth against the Auth emulator.
- **Session and memory harness.** `dev_harness/config.py:368-372` starts the
  backend with `FIREBASE_AUTH_EMULATOR_HOST`, `cli.py:664-684` starts the Auth
  emulator, `mobile_fixtures.seed_synthetic_user` (113) posts to the custom-token
  route, and `memory_scenarios.py:995-1012` and
  `chat-first-e2e-fixture.sh` sign in with `accounts:signInWithPassword`.
- **Developer sign-in.** `pages/onboarding/auth.dart:122-130` shows a
  local-development button that calls `AuthProvider.onLocalDevSignIn`
  (`providers/auth_provider.dart:210`).

**Decision.** Replace the Auth emulator with a local issuer inside the
backend, and give the app a second `AuthSessionGateway` implementation that
talks to it. Every non-production entrypoint then signs in through the same
gateway contract as production, the backend verifies through the same
`verify_token` and the same failure mapping, and no Firebase package or
emulator is left in any lane.

**Rejected.**

- Keeping the Auth emulator for test lanes. It keeps `firebase_auth` in the
  app, which the retirement removes, and its tokens are Firebase-shaped, so
  `verify_token` would need a Firebase branch kept alive only for tests.
- A Cognito emulator (`cognito-local`, moto). Neither is in either requirements
  file, and their hosted-UI and token-endpoint behaviour is not the pool's.
- A real test user in the pool. It needs network, which breaks
  qualification's private-literal isolation, puts a password in every harness,
  and adds a user to a pool shared with other `sauhsoj.wtf` apps.
- `ADMIN_KEY` from the app. It is an impersonation credential, and the fork
  runs with `ADMIN_KEY_AUTH_ENABLED=false`.

**Local issuer contract (backend).** New `utils/other/local_auth_issuer.py`
and `routers/local_auth.py`, mounted at `/_local/auth` beside the
`/_local/storage` mount (`main.py:110-113`). `cryptography` and `PyJWT` are
already in `backend/requirements.txt` and `backend/pusher/requirements.txt`.

- **Gate.** The router mounts only when `OMI_LOCAL_AUTH_SIGNING_KEY_PATH` is
  set and `utils/env_loader.py::stage_from_env` (81) returns `local` or
  `offline`. The harness sets those stages (`dev_harness/config.py:402,426`).
  The fork deploy runs `OMI_ENV_STAGE=dev` ("Runtime settings"). If the path
  is set under any other stage, or the key file is readable by group or
  other, `main.py` raises at import, so the task fails its health check
  instead of serving a token mint. Without the path the route does not exist
  and answers 404.
- **`POST /_local/auth/token`**, form-encoded, in the Cognito
  `/oauth2/token` response shape so the client parses one shape:
  - `grant_type=urn:omi:local-dev`, `uid` matching `^[A-Za-z0-9._-]{1,128}$`,
    optional `email`. Returns `access_token`, `refresh_token`,
    `expires_in: 3600`, `token_type: Bearer`, plus `uid` and `email`.
  - `grant_type=refresh_token`, `refresh_token`. Returns a new access token.
  - Any other grant, a malformed uid, or a refresh token that fails
    verification answers 400 `{"error": "invalid_grant"}`, the code Cognito
    sends for a revoked or expired refresh token.
- **Tokens.** RS256, signed with the key at the path. The access token has
  `iss: urn:omi:local-dev-issuer`, `token_use: access`,
  `client_id: omi-local-dev`, `sub: <uid>` and a one-hour `exp`. The refresh
  token is a JWT with `token_use: refresh` and a 30-day `exp`, so the issuer
  holds no state and works across processes. `verify_token` refuses it as a
  bearer token because `token_use` is not `access`.
- **Verifier.** `verify_token` reads the unverified `iss`. The pool issuer
  takes the Cognito path. `urn:omi:local-dev-issuer` is accepted only while
  the same gate holds, against the public half of the configured key, so it
  never fetches a key set and never raises `AuthProviderUnavailable`. Under
  any other stage a local-issuer token is `AuthCredentialInvalid`. Every
  failure goes through the "Verification failures" mapping unchanged.
- **Route policy.** The router is not mounted under the hermetic environment
  that `scripts/route_policy_inventory.py` builds (it never sets the key path),
  so it needs no manifest entry. The `/v1/auth/local-dev/custom-token` entry
  (`route_policy_manifest.yaml:3560`) is deleted with that route.

**Client gateway.** New `services/auth/local_issuer_gateway.dart`,
`LocalIssuerAuthSessionGateway implements AuthSessionGateway`:

- `signInLocalDev({required String uid, String? email})` runs the
  `urn:omi:local-dev` grant against `${Env.apiBaseUrl}_local/auth/token` and
  stores the session like the Cognito gateway does. `signIn()` calls it with
  the default uid `local-dev-user`. The uid and email come from the response
  body. The gateway never parses the access token, so a fixture server may
  issue opaque tokens.
- `forceRefresh()` runs the refresh grant. Its failures follow "Refresh
  failures" below, so `invalid_grant` is terminal.
- `signOut()` wipes local state. There is nothing to revoke.
- **Selection.** A new define, `OMI_AUTH_GATEWAY`, takes `cognito` (the
  default) or `local_issuer`. The profile cannot select it: the fork's own dev
  build is a `dev` flavor, `AppEnvironmentProfile.forFlavor` gives that the
  `local_dev` profile when `OMI_APP_PROFILE` is unset (`environment_profile.dart:56-59`),
  and `Env.validateProfilePairing` (`env.dart:156`) requires `local_dev` for
  every non-prod flavor. `validateProfilePairing` also refuses `local_issuer`
  unless the flavor is `dev`, the profile is `local_dev` and the API host is a
  loopback or private IPv4 literal (`PhysicalQualification.isPrivateLiteral`,
  113, plus loopback).
- `AuthProvider.isLocalDevProfile` (`auth_provider.dart:208`) becomes
  `usesLocalIssuer` (`Env.authGateway == local_issuer`). Keyed on the profile,
  it would hide the hosted-UI button in the fork's own dev build.
  `pages/onboarding/auth.dart:54,89` show the hosted-UI button when it is
  false, and 122-130 show the local-development button when it is true.
  `onLocalDevSignIn` calls `signInLocalDev()`.
- `installLocalHarnessTokenGateway(AuthTokenGateway)` (`auth_service.dart:136`)
  keeps its signature and both assertions, and wraps the fake with
  `asAuthSessionGateway`, the same adapter `AuthService.forTesting` uses
  ("Token-only injection seams").

**Refresh failures.** New `services/auth/auth_refresh_exception.dart`:
`AuthRefreshException(String code, {required bool terminal})`. Both gateways
throw it from `forceRefresh()`:

| Refresh response | `code` | `terminal` |
| --- | --- | --- |
| 400 or 401 with an RFC 6749 §5.2 `error` body (`invalid_grant`, `invalid_client`, `unauthorized_client`, `invalid_request`, `unsupported_grant_type`) | that `error` value | true |
| 429 or any 5xx | `http_<status>` | false |
| socket or TLS error | `network_error` | false |
| a body that is not the expected JSON | `malformed_response` | false |

A timeout keeps today's `TimeoutException` path (`refresh_timeout`).
`AuthService.refreshIdToken` replaces `on FirebaseAuthException` (578-586)
with `on AuthRefreshException`: terminal clears cached auth and returns
`AuthTokenTerminalFailure(code)`, transient returns
`AuthTokenTransientFailure(failureClass: 'refresh_transient', code)`.
`_terminalTokenErrorCodes` (156) is deleted. The telemetry value
`firebase_transient` becomes `refresh_transient`; whether any dashboard keys
on the old value is UNVERIFIED.

`_scheduleLocalDevRecovery` (453-480) and its call in `getIdToken` (423) are
deleted. It worked around `forceRefresh` hanging against the Auth emulator by
minting a new session instead. Against the local issuer a refresh is a grant
on the same backend that would mint, so the re-mint adds no path the refresh
lacks. A transient failure now behaves as in production: the caller gets
`null` and the next request refreshes again.

**Physical qualification.** The fixture server is the whole backend in this
lane and stays stdlib-only:

- `server.py` implements `POST /_local/auth/token` for the fixture uid only
  (any other uid answers 400 `invalid_grant`). It issues opaque access and
  refresh tokens from `secrets.token_urlsafe(32)` and keeps them in memory.
  `authenticated()` compares the bearer value with `hmac.compare_digest`
  against the issued access tokens. `custom_token`, `emulator_opener`, the
  `/v1/auth/local-dev/custom-token` branch, `--auth-port` (435), `auth_url`
  (441) and the manifest's `auth_emulator_url` (451, 462) are deleted.
- `main.dart:350-359` reads the restored principal from the gateway's
  `currentUser` instead of `FirebaseAuth.instance.currentUser`, keeps the
  different-principal refusal, and calls
  `signInLocalDev(uid: PhysicalQualification.fixtureUid)` inside the same
  `fixture_signin` stage.
- `PhysicalQualification.install` (126-158) drops the emulator host from the
  private-literal check (137) and the HTTP allowlist (146), so the allowlist
  holds only the API host. It drops the three native Firebase flags from the
  isolation check (152-154) and keeps the bundle-id check. It also requires
  `Env.authGateway == local_issuer`. `ios/Runner/AppDelegate.swift:302-304`
  stops reporting the flags, and `ios/test/check_userdefaults_plist_values.py:17-19`
  follows.
- `physical_capture_build.py` sets `OMI_AUTH_GATEWAY=local_issuer` and drops
  `--auth-host`/`--auth-port` (173-174), `private_host(args.auth_host)` (192),
  the Firebase and `OmiPhysicalAuthEmulator*` plist keys (257-263, which no
  native code reads), the emulator defines (283-284) and the two `firebase_*`
  entries of `EXCLUDED_PLUGINS` (23-24), whose packages no longer exist.
- `physical_capture_collect.py` (185, 458) and `physical_capture_verify.py`
  (107) drop `auth_emulator_url` from the run manifest. The fixtures in
  `physical_capture_test.py:31` and `physical_capture_collect_test.py:32,63`
  follow, as do `physical_capture.md`, `PHYSICAL_CAPTURE_BUILD.md` and
  `physical_capture_fixtures/README.md`.

**Hermetic journeys.**

- `hermetic_boot.dart` drops its `firebase_auth` import (4). `_SyntheticGateway`
  and `ScriptableGateway` still implement `AuthTokenGateway` and install
  through the unchanged seam. `ScriptableGateway` throws
  `AuthRefreshException(code, terminal: true)` for a terminal outcome and
  `AuthRefreshException('network_error', terminal: false)` for a transient
  one. Its doc comment (166-169) names the gateway contract, not Firebase.
- j4's terminal leg scripts `invalid_grant` instead of `user-token-expired`
  (71) and keeps its assertions: the session expires and the next request is
  blocked. The re-mint leg (34-63) becomes "a transient refresh failure
  returns `null` without expiring the session, and the next request refreshes
  and succeeds". The negative test (99-116) becomes "a transient failure
  never expires the session on any profile", because no profile re-mints.
- `support/fixture_backend.dart:187-192` drops the custom-token case.
- `journeys/README.md` j4 row (35) and boundary row (60) describe the
  gateway contract, and its lane note (65) says the simulator lane uses the
  local issuer. `run_journeys.sh:14` says the same.
- `test/unit/local_dev_session_recovery_test.dart` and
  `test/unit/auth_service_local_dev_test.dart` are deleted with the recovery
  and `signInWithLocalDevToken`.

**Simulator lane and session harness.** The simulator lane stays, with the
local issuer in place of the Auth emulator. The Firestore emulator in this
lane is a data-store question, owned by the document-store adapter card, and
is out of scope here.

- `dev_harness/config.py:368-372` drops `FIREBASE_AUTH_EMULATOR_HOST`,
  `FIREBASE_AUTH_PROJECT_ID` and `FIREBASE_API_KEY` and sets
  `OMI_LOCAL_AUTH_SIGNING_KEY_PATH`. `dev-up` writes a fresh RSA-2048 key at
  `<state_root>/services/auth/local-issuer.pem` with mode 0600. `AUTH_PORT`
  (15) and `LOCAL_FIREBASE_API_KEY` (26) go.
- `cli.py`: `_firebase_command` (664-684) configures only the Firestore
  emulator, the doctor's Java and Node checks (362-383) name only Firestore,
  and the status line (433) prints the issuer URL.
- `mobile_fixtures.py`: `LOCAL_DEV_CUSTOM_TOKEN_PATH` (28) becomes
  `LOCAL_AUTH_TOKEN_PATH = "/_local/auth/token"`, and `seed_synthetic_user`
  (113) runs the `urn:omi:local-dev` grant. Its receipt keeps the same fields
  and still never records a token. `tests/test_mobile_fixtures.py` follows.
- `mobile_session.py:825` and `session_evidence.py:313` replace
  `auth_emulator_host` with `auth_issuer_url`, which must be loopback. That
  changes a required field of `contracts/session/session-evidence-v1.schema.json`
  (164-167), so the change publishes `session-evidence-v2.schema.json` and
  moves every file that names v1 to it (`git grep -l session-evidence-v1`).
  Which of those read the endpoints block is UNVERIFIED.
  `tests/test_session_evidence.py`, `tests/test_mobile_session.py`,
  `tests/test_cli.py`, `tests/test_env_stage.py` and
  `tests/spine/test_live_session.py:80` follow.
- `memory_scenarios.py`: the `auth` seed operations (`_auth_seed`, 190) go.
  The issuer accepts the scenario's own uids, so `_resolve_auth_uid_map`
  (1011) becomes the identity map and `_lookup_auth_uid` (995) is deleted.
  `canonical-auth-uids.json` is still written, so
  `backend/config/chat_first_e2e_fixture.py` and `chat-first-e2e-fixture.sh`
  keep reading it. The script gets its token from the `urn:omi:local-dev`
  grant instead of `accounts:signInWithPassword`.
- `backend/testing/referral_campaign` verifies the app's real token (its
  `server.py:14` refuses to start without both emulators). It requires
  `OMI_LOCAL_AUTH_SIGNING_KEY_PATH` in place of the Auth emulator.
  `replay_harness_phase0a/runner.py:143` and `sync_cloud_tasks_stack/run.py:272`
  authenticate with `ADMIN_KEY` and set the emulator variable only to start
  `firebase_admin` offline, so they drop it.

**Every Auth-emulator owner.** `git grep -il "auth emulator\|FIREBASE_AUTH_EMULATOR\|firebaseAuthEmulator\|local-dev/custom-token\|signInWithLocalDevToken\|auth_emulator"`
outside `desktop/` and these ADR files lists 64 files on `a04153d180`. Each
one has a port above or one of these dispositions:

| Owner | Disposition |
| --- | --- |
| `backend/main.py:87-99`, `backend/desktop_backend.py:59-64` | The emulator branch goes with `firebase_admin.initialize_app` ("Auth: Cognito access token"). `tests/unit/test_agent_vm_firebase_project_split.py:45` loses its emulator case |
| `backend/utils/env_loader.py:121-140,188` | `_skip_env_key_for_auth_emulator` and the credential pop are deleted. `tests/unit/test_env_loader.py` drops those cases |
| `backend/routers/auth.py:1271-1340` (`local_dev_custom_token`) | Deleted, with `tests/unit/test_local_dev_auth.py`. The rest of the router is cut by `OMI_DISABLED_ROUTERS=auth` |
| `app/setup.sh:335,578`, `app/setup/scripts/setup.ps1:133`, `app/scripts/profile_flutter_android.sh:141` | Pass `--dart-define=OMI_AUTH_GATEWAY=local_issuer` instead of the emulator host |
| `app/README.md:30,147`, `docs/doc/developer/AppSetup.mdx`, `docs/doc/developer/backend/Backend_Setup.mdx`, `backend/docs/runbooks/local-emulator-manual-qa.md`, `scripts/dev-harness/MEMORY_SCENARIOS.md`, `MOBILE_SESSIONS.md` | Describe the local issuer. The upstream-facing developer docs change only on the fork branch |
| `app/lib/startup_auth.dart:10`, `test/unit/auth_refresh_timeout_test.dart:15`, `test/unit/startup_auth_timeout_test.dart:10` | Comments that cite the emulator measurement behind the 8 s refresh ceiling. The ceiling stays, and the comments say "token refresh" |
| `app/integration_test/ios_auth_refresh_canary_test.dart:13,38,42,46` | Reason strings say "persisted session" and "forced refresh" instead of Firebase |
| `app/ios/Runner/SiriIntegration/SiriDebugProbe.swift` | Covered in "iOS Siri (native)" |
| `scripts/dev-harness/dev_harness/desktop_profile.py`, `desktop-run-local.sh`, `verify-desktop-local-launch.sh`, `tests/test_desktop_profile.py`, and the `dev-desktop`, `dev-verify` and `desktop-run-local` Makefile targets | Deleted. The desktop apps are outside the fork's MVP, and `desktop_profile.py` reads the emulator host that `config.py` no longer has. `desktop/` itself is not built by the fork and is untouched |
| `backend/scripts/firebase_release_probe_token.py`, `smoke_mcp_chatgpt_review.py`, `sync_firebase_google_provider_secret.py` and their tests | Upstream release and ops tooling against Firebase projects. Not run by the fork and not imported by the serving path. Left unchanged; `firebase-admin` stays installed |

**Tests and acceptance (auth card).**

1. Backend unit tests for the issuer: both grants return the Cognito response
   shape. A bad grant, a malformed uid, a refresh token with a bad signature
   and an access token presented as a refresh token each answer 400
   `invalid_grant`. The router is absent without the key path. Import raises
   with the key path under `OMI_ENV_STAGE=dev` and with a mode-0644 key.
2. `test_auth_tokens.py` gains: a local-issuer token verifies under
   `local`/`offline` with the key path; the same token is
   `AuthCredentialInvalid` under `dev` and without the key path; a local
   refresh token is `AuthCredentialInvalid` as a bearer token.
3. App unit tests: `local_issuer_gateway_test.dart` covers both grants and
   every row of the refresh-failure table. `env_test.dart` covers
   `validateProfilePairing` refusing `local_issuer` with the prod flavor and
   with a public API host. `auth_service_token_result_test.dart` asserts
   terminal and transient `AuthRefreshException` map to
   `AuthTokenTerminalFailure` and `AuthTokenTransientFailure`.
4. `bash integration_test/journeys/run_journeys.sh` passes all five journeys
   and their negatives on the hermetic lane, and the simulator lane passes
   against `make dev-up`.
5. `python3 app/tool/perf_shell.py --check` passes.
6. `python3 -m pytest scripts/dev-harness/physical_capture_test.py
   scripts/dev-harness/physical_capture_collect_test.py
   scripts/dev-harness/tests` passes.
7. Physical qualification compiles: `physical_capture_build.py --prepare-only`
   succeeds, and `flutter build ios --flavor dev --profile` with
   `OMI_PHYSICAL_QUALIFICATION=true` and `OMI_AUTH_GATEWAY=local_issuer`
   succeeds. A device run reaches the `fixture_signin` and `resolve_auth`
   stages against the fixture server.
8. The grep at the top of this table returns only the excluded paths, and
   check 1 of "Client: Firebase retirement" still returns nothing.

### STT: Amazon Transcribe streaming

The `/v4/listen` contract (`routers/transcribe.py:191`) and Transcribe:

| Contract item | Current behaviour | Transcribe streaming | Gap |
| --- | --- | --- | --- |
| Codec | client sends `opus`, `aac`, `lc3` or `pcm8`/`pcm16` | accepts PCM, FLAC, Ogg-Opus | None. `routers/listen/receiver.py:930-965` already decodes to PCM16 before the STT socket |
| Sample rate | `sample_rate` query, default 8000. The app sends 16000 for every codec (`app/lib/backend/schema/bt_device/bt_device.dart:176-191`) | `MediaSampleRateHertz` 8000-48000, and it must match the audio | None inside that range. Outside it the connect fails (see "Request construction") |
| Interim results | Soniox path emits finals only | `IsPartial` flag per result | None. Forward only `IsPartial=false` |
| Speaker labels | `SPEAKER_{idx:02d}` from Soniox | `ShowSpeakerLabel` gives `spk_N` | Map `spk_N` to `SPEAKER_NN`. Sent in every request mode, with a defined fallback (see "Request construction") |
| Language | A base code (`en`), a tag (`en-AU`, `zh-Hant`, `es-419`) or `multi`. The app sends `multi` whenever the user has not chosen a primary language (`app/lib/services/capture/capture_controller.dart:1810`, `:2522`), so every fresh account sends it. Soniox auto-detects with no language at all | Exactly one of `LanguageCode` (a locale such as `en-AU`; bare `en` is not a valid value), `IdentifyLanguage` or `IdentifyMultipleLanguages`. Both identification modes need `LanguageOptions` with at least two codes and at most one dialect per language. `PreferredLanguage` is accepted only with `IdentifyLanguage`. Multi-language identification accepts only PCM | Transcribe cannot detect a language from an open set. The port builds the request from a locale table and a deployment candidate list (see "Request construction") |
| Session length | Soniox rotation in `utils/stt/streaming.py` | FAQ says up to 8 h, the quotas page gives no number (`UNVERIFIED`) | Rotate streams the way Soniox rotation does |
| Custom vocabulary | per-user keywords | needs pre-created vocabulary resources | Cut for MVP |
| Owner voiceprint | `HOSTED_SPEAKER_EMBEDDING_API_URL` service | none | Cut for MVP (leave the env var unset) |

Sources: [streaming](https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html),
[StartStreamTranscription](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_streaming_StartStreamTranscription.html),
[streaming language identification](https://docs.aws.amazon.com/transcribe/latest/dg/lang-id-stream.html),
[supported languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html),
[diarization](https://docs.aws.amazon.com/transcribe/latest/dg/diarization.html),
[partial results](https://docs.aws.amazon.com/transcribe/latest/dg/streaming-partial-results.html).

**Request construction.** `utils/stt/transcribe.py::transcribe_request_params(language, stt_language, profile, multi_lang_enabled, sample_rate) -> dict`
is a pure function that `TranscribeStreamingSocket` calls before it presigns
the URL. Its inputs are the session's own values:

- `language`: the request language after `normalize_language`
  (`routers/listen/runtime.py:609`). It keeps a region tag such as `en-GB`,
  and `auto` is already `multi` (`utils/transcribe_decisions.py:124-125`).
- `stt_language`: what `get_stt_service_for_language` returned, a base code
  or `multi`. `_requested_stt_language` (`utils/stt/streaming.py:936-947`)
  turns a chosen language into `multi` in multi-language mode.
- `profile`: the session's `LiveLanguageProfile` (`runtime.py:629`). For
  `language=multi` its `primary` is empty, because `multi` fails the
  `[a-z]{2,3}` check in `LiveLanguageProfile.create`
  (`utils/stt/language_policy.py:100-102`), so `expected` is `()`. For a
  chosen non-English language in multi-language mode, `expected` is
  `(primary, 'en')`.
- `multi_lang_enabled`: `False` in single-language mode and during
  onboarding (`runtime.py:610-615`).

Every request carries `media-encoding=pcm` (the receiver already decodes
to PCM16, and multi-language identification takes only PCM),
`sample-rate=<sample_rate>` and `show-speaker-label=true`. It sends no
vocabulary, custom language model, redaction or channel identification,
because language identification cannot be combined with custom language
models or redaction and the stream is mono: the capture socket never sends
`channels` (`app/lib/services/sockets/transcription_service.dart:145-147`),
so it is 1. Only the phone-call client sends `channels=2`
(`backend/http/api/phone_calls.dart:110`), and phone calls are cut with
Twilio; restoring them needs `EnableChannelIdentification` with
`NumberOfChannels=2`, which this design does not cover. A `sample_rate` outside
8000-48000 raises `ValueError`, so the connect fails as any provider connect
failure does, with no fallback hop.

*Locale resolution.* `transcribe_locale(code) -> str | None`, using three
tables kept in `config/stt_provider_policy.py` beside the Soniox and
Modulate vocabularies, each with its doc URL:

1. `TRANSCRIBE_STREAMING_LOCALES`: the `LanguageCode` valid values of
   `StartStreamTranscription`. A tag in this set is used as it is
   (`en-GB` → `en-GB`, `zh-TW` → `zh-TW`). The match is case-insensitive.
2. `TRANSCRIBE_LOCALE_ALIASES`: tags the app's picker offers that are not
   Transcribe locales: `zh-Hans` → `zh-CN`, `zh-Hant` → `zh-TW`,
   `es-419` → `es-MX`, `nl-BE` → `nl-NL` (`app/lib/providers/home_provider.dart:42-116`).
3. `TRANSCRIBE_DEFAULT_LOCALE`: one locale per base code
   (`normalized_stt_language`). A base code with a single streaming locale
   maps to it (`ja` → `ja-JP`, `et` → `et-ET`). A base code with several is
   pinned: `en` → `en-AU` (the deployment is in Australia), `es` → `es-US`,
   `fr` → `fr-FR`, `pt` → `pt-BR`, `zh` → `zh-CN`, `ar` → `ar-SA`,
   `de` → `de-DE`, `fa` → `fa-IR`, `ckb` → `ckb-IQ`, `sw` → `sw-KE`.

A code none of them knows returns `None`. Of the picker's languages only
Urdu (`ur`) has no streaming locale. Every streaming locale is served in
`ap-southeast-2`: the languages marked streaming-limited in the supported
languages table are unavailable only in `af-south-1`, `ap-northeast-1`,
`ap-southeast-5`, `ap-southeast-7` and `cn-northwest-1`.

*Candidates.* For `multi`, the candidate list is, in order:
`transcribe_locale(language)` when the request named a language (so a
chosen tag survives: `_requested_stt_language` turns every language in
`MODULATE_SUPPORTED_LANGUAGES`, `en` included, into `multi` in
multi-language mode, and the base-code `profile.expected` would turn
`en-GB` into `en-AU`), then `profile.expected` resolved through
`transcribe_locale`, then the deployment list
`TRANSCRIBE_LANGUAGE_OPTIONS` (comma-separated locales, default `en-AU`).
Entries that resolve to `None` are dropped, and so is any locale whose base
language is already in the list, so the list holds at most one dialect per
language. It is capped at five, the most the API recommends.
`validate_streaming_stt_env` refuses to start when an entry of
`TRANSCRIBE_LANGUAGE_OPTIONS` is not in `TRANSCRIBE_STREAMING_LOCALES` or
two entries share a base language.

*Request per mode:*

| Session | Request language fields |
| --- | --- |
| `stt_language` is a code and `transcribe_locale(language)` resolves | `language-code=<locale>` |
| `stt_language` is a code that does not resolve (`ur`) | built as `multi` below, and `record_fallback(component='stt_selection', from_mode='transcribe_language_code', to_mode='transcribe_language_options', reason='capability_mismatch', outcome='degraded')` |
| `multi`, one candidate | `language-code=<candidate>` |
| `multi`, two or more candidates, `multi_lang_enabled` | `identify-multiple-languages=true`, `language-options=<candidates>`. No `preferred-language`, which the API accepts only with `IdentifyLanguage` |
| `multi`, two or more candidates, single-language mode | `identify-language=true`, `language-options=<candidates>`, `preferred-language=<first candidate>` |

The first run of a fresh account takes the one-candidate row: the app sends `language=multi&sample_rate=16000`,
`expected` is empty, the default list is `en-AU`, and the request is
`language-code=en-AU`, `media-encoding=pcm`, `sample-rate=16000`,
`show-speaker-label=true`. The operator opts into detection by listing a
second locale, for example `TRANSCRIBE_LANGUAGE_OPTIONS=en-AU,zh-CN`. A
user who picks English in multi-language mode keeps one fixed locale
(`en-GB` → `language-code=en-GB`, because the default `en-AU` shares its
base language). A user who picks a non-English language that
`_requested_stt_language` turns into `multi` gets identification with that
language and English (`es` → `es-US,en-AU`). When identification is on, each final `Result` carries
`LanguageCode`. Its base code is passed to `classify_output` as the
provider language (`language_policy.py:179-190`), as Soniox's token
language is today.

*Speaker labels and fallback.* `show-speaker-label=true` is sent in every
mode. The language identification guide names only custom language models
and redaction as features it cannot be combined with, and limits a combined
feature to the languages that support it. The supported-languages table
lists no per-language diarization limit. Whether the service accepts
speaker labels with each identification mode is still `UNVERIFIED` until
the live probe below runs, so the socket defines a fallback that keeps the
labels and gives up detection. If an identification request is refused
(HTTP 400 on the WebSocket upgrade, or a first event-stream frame whose
`:message-type` is `exception` and `:exception-type` is
`BadRequestException`), the socket reconnects once with
`language-code=<first candidate>` and `show-speaker-label=true`, replays
the PCM it sent on the refused stream (it keeps at most the first 10 s until
the first non-exception frame arrives), and calls
`record_fallback(component='stt_selection', from_mode='transcribe_language_identification', to_mode='transcribe_language_code', reason='capability_mismatch', outcome='degraded')`.
A refused `language-code` request is not retried: it fails the connect.
Every stream that runs therefore has speaker labels, which is what the
census's `/v4/listen` chain assumes.

Rejected: a built-in second default language for `multi`. Transcribe maps
speech that matches no option to the closest listed language, so a language
the user does not speak can only lower accuracy, and nothing in a fresh
account says which second language is right. Rejected: closing the socket
for a language with no streaming locale. Capture would stop for a user
whose picker offered that language. Rejected: dropping speaker labels in
the identification modes up front. The documented constraints do not
require it, and speaker assignment (`speaker_auto_assign`, the
`assign-bulk` route) depends on the labels.

**Tests for request construction** (`tests/unit/test_transcribe_request.py`,
new):

- First run, pinned exactly: `language='multi'`, the profile from
  `LiveLanguageProfile.create('multi', multi=True, uid=...)`, the default
  environment and `sample_rate=16000` give exactly
  `{language-code: en-AU, media-encoding: pcm, sample-rate: 16000, show-speaker-label: true}`,
  with no `identify-*`, `language-options` or `preferred-language` key. The
  same case through the real `TranscribeStreamingSocket` URL builder parses
  the presigned query and finds the same four values.
- Locale resolution: `en` → `en-AU`, `en-GB` → `en-GB`, `EN-us` → `en-US`,
  `zh-Hant` → `zh-TW`, `zh-Hans` → `zh-CN`, `es-419` → `es-MX`,
  `nl-BE` → `nl-NL`, and every code in the app's bundled picker list
  resolves except `ur`. `ur` builds the `multi` request and records the
  fallback once.
- `language='es'`, `stt_language='multi'`, multi-language mode:
  `identify-multiple-languages=true`, `language-options=es-US,en-AU`, no
  `preferred-language`. `language='en-GB'`, `stt_language='multi'`:
  `language-code=en-GB`.
- `TRANSCRIBE_LANGUAGE_OPTIONS=en-AU,zh-CN` with `multi`: multi-language
  mode gives `identify-multiple-languages`; onboarding (single-language
  mode) gives `identify-language` with `preferred-language=en-AU`.
- One dialect per language: a profile expecting `en` with options
  `en-US,de-DE` gives `en-AU,de-DE`. Seven candidates are cut to five.
- Startup validation rejects `TRANSCRIBE_LANGUAGE_OPTIONS=en-US,en-AU` and
  `en,de-DE`.
- `sample_rate` 7999 and 48001 raise; 8000 and 48000 pass.
- Fallback, against a stub WebSocket server: the stub answers an
  identification request with a `BadRequestException` frame. The socket's
  second request is `language-code=<first candidate>` with
  `show-speaker-label=true`, the held PCM arrives on it byte for byte,
  `record_fallback` was called once, and a refused `language-code` request
  is not retried.
- Live probe (`tests/integration/test_transcribe_live_request.py`, run when
  `TRANSCRIBE_LIVE_TESTS=1` with AWS credentials, in `ap-southeast-2`):
  stream a 10 s two-speaker PCM fixture at 16000 Hz in each of the three
  request shapes with speaker labels. Each stream returns at least one
  final result whose items carry a `Speaker`, and the identification shapes
  return a `LanguageCode` per result. A pass removes the `UNVERIFIED` above.

**Transport: raw WebSocket on Python 3.11.** The backend images are pinned to
Python 3.11 (`backend/Dockerfile:1`, `backend/pusher/Dockerfile:1`).

- **Chosen.** Call the `StartStreamTranscriptionWebSocket` endpoint directly.
  Build the presigned `wss://transcribestreaming.ap-southeast-2.amazonaws.com:8443`
  URL with botocore `SigV4QueryAuth`, connect with the already-pinned
  `websockets==12.0` (`backend/requirements.txt:236`), decode responses with
  botocore's `eventstream.EventStreamBuffer`, and encode audio frames with a
  small in-tree event-stream encoder (prelude, headers, CRC32 from `zlib`).
  `boto3` and `botocore` are in neither image's lock today. They are added to
  both, as described under "Python dependency closure".
- **Rejected: `aws-sdk-transcribe-streaming`.** PyPI lists it as a developer
  preview that requires Python 3.12 or later.
- **Rejected: `amazon-transcribe`.** Deprecated, and it depends on `awscrt`.
- **Rejected: upgrading the images to Python 3.12.** It re-resolves the whole
  dependency lock for one provider.
- `UNVERIFIED`: botocore's event-stream decoder is an internal module, not a
  documented public API. Pin the botocore version and cover the decoder with a
  framing test.

### STT: seam contract

The STT provider set is closed. `STT_SERVICE_MODELS=transcribe` is rejected
today because `STTService` (`utils/stt/streaming.py:122`) has no member for it,
`provider_for_model_token('transcribe')` (`config/stt_provider_policy.py:324`)
returns `None`, `PROVIDER_SERVING_SURFACES` (106) omits it, and
`get_stt_service_for_language` (`streaming.py:962`) has no branch for it. The
STT card adds a branch or set entry at each seam below.

| Seam | Change |
| --- | --- |
| `config/stt_provider_policy.py` provider constants (lines 25-29) | Add `TRANSCRIBE_PROVIDER = 'transcribe'` |
| `PROVIDER_SERVING_SURFACES` (106) | `TRANSCRIBE_PROVIDER: {STREAMING}`. Prerecorded and PTT stay off until phase 2 |
| `DEFAULT_MODELS_BY_SURFACE` (145) and `canonical_model_config` (385) | Streaming default `('transcribe',)`. `scripts/runtime_env_validation/manifest.py` checks the deployed `STT_SERVICE_MODELS` in `deploy/runtime_env/_base.yaml` against this, so the fork's runtime env file changes in the same card |
| `provider_for_model_token` (324), `provider_for_service` (390) | Map the `transcribe` token and service to the provider |
| Language policy in `stt_provider_policy.py` | `TRANSCRIBE_STREAMING_LOCALES`, `TRANSCRIBE_LOCALE_ALIASES` and `TRANSCRIBE_DEFAULT_LOCALE` beside `MODULATE_SUPPORTED_LANGUAGES` (see "Request construction"). Selection treats Transcribe as serving every language, as it treats Soniox, because `transcribe_request_params` handles a language with no locale |
| `config/policy/listen.py` | `service_models` default |
| `utils/stt/streaming.py` `STTService` (122) | Add `transcribe`, with its model name and circuit-breaker key |
| `_primary_streaming_service` (313), `get_stt_service_for_language` (962), `connect_stt_socket_with_fallback` (457) | Selection and connect branches. With one provider there is no fallback hop |
| `validate_streaming_stt_env` (861) | New check: fail startup when `transcribe` is listed and no AWS region is configured |
| New `utils/stt/transcribe.py` | `TranscribeStreamingSocket(STTSocket)` and `process_audio_transcribe`, emitting the existing connect-latency and stream-close metrics |
| `utils/stt/live_session.py`, `utils/stt/live_chain.py`, `config/live_stt_registry.py` | Session build branch, callbacks, demand lane, and the `DEFAULT_TARGETS` and `Target.capable` entries |
| `routers/listen/receiver.py` legacy provider branch | Add the branch, or route `transcribe` through the managed chain only |
| Closed provider sets in the resilience, allowance-watch, connect-backoff, stream-close, live-health, live-metrics, provider-stream-end and vendor-guard modules | Add the provider, or the provider is treated as unknown |
| Pusher image dependencies | `pusher/main.py:30` imports `validate_streaming_stt_env` from the shared `utils/stt/streaming.py` and calls it at startup (55). Once that module imports `utils/stt/transcribe.py`, the pusher image needs `botocore` too. Add it to `backend/pusher/requirements.txt` and regenerate `backend/pusher/pylock.toml`. See "Python dependency closure" |
| Task IAM role | `transcribe:StartStreamTranscriptionWebSocket` |
| Tests | `tests/unit/test_stt_provider_policy.py` canonical-config cases, new framing and speaker-mapping tests for `transcribe.py`, and the request-construction tests above, which pin the first-run request |

The repo-wide sweep for the closed sets is `grep -rn SONIOX_PROVIDER backend/`
and `grep -rn "STTService.soniox" backend/`. Every hit is a place the new
provider must appear or be deliberately absent.

**Runtime config:** `STT_SERVICE_MODELS=transcribe`, `SONIOX_API_KEY` and
`MODULATE_API_KEY` unset, `STT_GPU_FLEET_OFF` unset,
`TRANSCRIBE_LANGUAGE_OPTIONS` unset (the `en-AU` default). `validate_streaming_stt_env`
also raises when `soniox` is listed without a key, or when `STT_GPU_FLEET_OFF`
is true without one.

**Accepted limitation.** A single streaming provider with no failover hop. A
Transcribe outage ends live capture until it recovers. Video attachments in chat
get an empty transcript, because prerecorded Transcribe is phase 2.

### Python dependency closure

The backend and pusher images install from separate locks. `backend/Dockerfile:22`
syncs `backend/pylock.runtime.toml`, which is compiled from
`backend/requirements.txt`. `backend/pusher/Dockerfile:20-21` syncs only
`backend/pusher/pylock.toml`, which is compiled from the smaller
`backend/pusher/requirements.txt`. The pusher image copies the shared
`config/`, `database/`, `routers/`, `services/` and `utils/` trees
(`pusher/Dockerfile:44-52`). Any third-party package that shared code
imports must therefore be in both requirement files. A package added only to
`backend/requirements.txt` fails at import time in pusher.

New packages and the image that reaches each one:

| Package | Reached from | `requirements.txt` | `pusher/requirements.txt` |
| --- | --- | --- | --- |
| `boto3==1.44.15`, `botocore==1.44.15` (no `[crt]` extra) | S3 storage client, Cognito `AdminGetUser`, Transcribe socket and presigning, Secrets Manager reads | add | add. Pusher reaches the storage client during finalization, and `validate_streaming_stt_env` at startup. The pin matters: its S3 model has every request member the adapter sends (`IfMatch` and `IfNoneMatch` on PutObject, CopyObject, GetObject and HeadObject, `IfMatch` on DeleteObject, `CopySourceIfMatch`, `ChecksumCRC32C`, `ChecksumMode`, `ExpectedBucketOwner`), and botocore rejects an unknown member before sending. It co-resolves with `langchain-aws`, `anthropic[bedrock]` and `moto[s3]==5.2.6` |
| `google-crc32c` | The S3 adapter's `ChecksumCRC32C` on every PutObject (see "Checksums" under "Object identity") | change `google-crc32c==1.5.0` (`requirements.txt:67`) to `google-crc32c==1.7.1` | add `google-crc32c==1.7.1`. It is in `pusher/pylock.toml` today only as a dependency of `google-cloud-storage`, so a direct pin keeps it when GCS goes |
| `langchain-aws` | `utils/llm/providers.py` `bedrock` provider and `BedrockEmbeddings` | add | add. Pusher runs `process_conversation`, which calls `get_llm` for the conversation and memory features |
| `anthropic[bedrock]` extra | `AsyncAnthropicBedrock` in `utils/retrieval/agentic.py` | change `anthropic>=0.52.0` to `anthropic[bedrock]>=0.52.0` | same change. The bare `anthropic` pin is already in both files |
| `PyJWT` | `verify_token` in `utils/other/endpoints.py` | already pinned (`requirements.txt:173`) | not added. Pusher does not import `endpoints.py`. The closure probe below confirms it |
| `certifi` | `database/redis_connection.py::redis_tls_kwargs` CA bundle (see "Valkey: TLS on every client") | already pinned (`requirements.txt:23`) | add `certifi==2026.10.18` |
| `pypdf` | PDF page count in `FileChatTool.upload` (see "Attach contract") | add | add. Pusher's image already carries `chat_file` through `tools/__init__` → `file_tools` (`pusher/requirements.txt:92`), so the import closure reaches it |

`google-crc32c` 1.5.0 imports `pkg_resources` to load its C extension, and
the locked `setuptools==82.0.1` no longer ships `pkg_resources`, so in both
images today it falls back to its pure-Python implementation. Measured on
Python 3.11 x86_64: `google_crc32c.implementation` is `python` with
`setuptools==82.0.1`, at about 10 MB/s, which is about 12 s of CPU for a
115 MB merged WAV. 1.7.1 loads the C extension without `pkg_resources`
(`implementation == 'c'`) and has cp311 wheels for all four lock platforms.
The `google-resumable-media==2.7.1` bound (`>=1.0,<2.0`) admits it.
`awscrt` is deliberately not added (see "Checksums").

Test-only: `moto[s3]==5.2.6` goes in `backend/testing/e2e/requirements.txt`,
beside `fake-firestore` and `fakeredis`. That file feeds `pylock.toml` and the
macOS and Windows locks, which the backend unit and emulator workflows sync
(`.github/workflows/backend-checks.yml:83`), and not `pylock.runtime.toml` or
`pusher/pylock.toml`. It is resolved in the same compile as the `boto3` pin.
moto 5.2.6 does not keep a client-supplied `ChecksumCRC32C` on PutObject (a
later HeadObject returns none), accepts a wrong one, and without the optional
`crc32c` package computes CRC32 where CRC32C is asked
(`moto/s3/utils.py::compute_checksum`). Checksum assertions therefore run
against the scripted stub below and the deployed buckets, never against moto.

Every package uses the same pin in both files. `psycopg[binary]==3.2.10`,
`redis==5.0.8` and `websockets==12.0` are already in both. After editing both
requirement files, run `backend/scripts/update-python-lock.sh`. It regenerates
`pylock.toml`, `pylock.runtime.toml`, the macOS and Windows locks, and
`pusher/pylock.toml` (line 46) in one pass.

**Verification in each implementation card that adds an import:**

1. Build both images, `backend/Dockerfile` and `backend/pusher/Dockerfile`.
2. Run `python3 backend/scripts/runtime_image_contracts.py smoke --dockerfile backend/pusher/Dockerfile --image <pusher image>`,
   and the same with `backend/Dockerfile` and the backend image. `smoke_image`
   (`runtime_image_contracts.py:812`) imports every third-party module the
   image's first-party closure reaches, then imports the entrypoint. It fails
   when a lock is missing a package.
3. Extend `tests/unit/test_runtime_image_contracts.py` the way
   `test_pusher_dependency_probe_includes_jsonschema` (361) does: assert that
   `botocore`, `google_crc32c` and `langchain_aws` are in the pusher
   contract's `third_party_dependency_modules`.
4. Run the S3 request probe in each built image, backend and pusher. The
   step-2 `smoke` command gains a stage for it: `smoke_image`
   (`runtime_image_contracts.py:812`) reads the host file
   `backend/scripts/s3_request_probe.py` and runs its source with `-c` inside
   the image, as the import smoke does (`_docker_run_command`, with
   `--network=none`), with `/app` on `sys.path`. The pusher image has no
   `scripts/` directory, so the probe is passed as source rather than run as a
   module. An import smoke cannot catch the
   checksum failure, because `MissingDependencyException` is raised while a
   request is being built. The new `backend/scripts/s3_request_probe.py`
   builds a real boto3 S3 client with static dummy credentials and
   `ap-southeast-2`, registers a `before-send` handler that records the
   prepared request and answers a canned 200, and drives the image's own
   `S3StorageClient`: `upload_from_string` of a 1 MiB body onto an absent
   key, a `blob.open('wb')` write of 9 MiB (past the spool's memory
   threshold), a `copy_blob`, and a HeadObject. It fails unless:
   - no call raises, `MissingDependencyException` included;
   - each PutObject carries `x-amz-checksum-crc32c` equal to the base64 of the
     big-endian CRC32C of the body as sent, computed independently in the
     probe (with stdlib-only test vectors as a cross-check), and carries no
     `x-amz-checksum-crc32`, `x-amz-sdk-checksum-algorithm` or
     `x-amz-trailer` header;
   - the CopyObject carries `x-amz-checksum-algorithm: CRC32C`, and the
     HeadObject carries `x-amz-checksum-mode: ENABLED`;
   - `google_crc32c.implementation == 'c'` and `awscrt` is not importable,
     so a later lock change that adds CRT, or drops the C extension, fails
     here rather than in production.

   The same module runs as a unit test on `pylock.toml`. A static test asserts
   that no production module passes `ChecksumAlgorithm` to `put_object` or
   `upload_part`.
5. Bridge equivalence, in the storage card: a scripted S3 stub that stores
   the supplied `ChecksumCRC32C` and returns it from HeadObject drives the
   sync-bridge copy twice over the same source. The second copy sends no
   CopyObject. The same bytes through the GCS client's `crc32c` and through
   the adapter give the same string. One run against a deployed `omi-*`
   bucket checks real S3: a PutObject with the adapter's `ChecksumCRC32C`,
   then a HeadObject with `ChecksumMode=ENABLED`, returns the same value, and
   a CopyObject with `ChecksumAlgorithm=CRC32C` gives the copy that value too.

### LLM: Bedrock through `langchain-aws`

- **Provider.** Add a `bedrock` provider beside `OPENAI_COMPATIBLE_PROVIDERS`
  (`utils/llm/providers.py:71`) that returns `ChatBedrockConverse`. Today every
  managed feature resolves to `('gpt-6-luna', 'openai')` in
  `utils/llm/model_config.py`. Add an `aws` profile to `MODEL_QOS_PROFILES` and
  set `MODEL_QOS=aws`. The profile covers every feature key in
  `model_config.py`, including `episode_composer` (line 113), which the
  episodes read path reaches through `utils/episodes/home_read.py:389`
  `schedule_missed_composes`.
- **Models** (verified in ap-southeast-2 with `list-inference-profiles`):
  `au.anthropic.claude-sonnet-4-5-20250929-v1:0` for `chat_agent` and
  `conv_structure`, and `au.anthropic.claude-haiku-4-5-20251001-v1:0` for the
  other features. The `au.` profiles keep inference in Australian regions. The
  task role allows only `au.*` profiles and denies `global.*`.
- **Anthropic Messages client.** `_AnthropicClientProxy`
  (`utils/llm/clients.py:276`, used by `agentic.py:963`) switches its default
  client to `anthropic.AsyncAnthropicBedrock`. It reaches the gateway only when
  `should_route_chat_agent_through_gateway()` is true (`clients.py:298`), which
  needs `OMI_LLM_GATEWAY_FEATURE_MODE=gateway`. That variable stays unset.

#### Managed dispatch: Bedrock before the gateway branch

**Today every managed call goes to the gateway, whatever the env says.**
`get_llm` (`clients.py:762`) computes `route_through_gateway` at 883 from
`should_route_company_paid_features_through_gateway()`, which returns `True`
unconditionally (`gateway_client.py:231-239`). The optional
`OMI_LLM_GATEWAY_FEATURE_MODE` and `OMI_LLM_CHAT_AGENT_ROUTE` settings are
read only for BYOK (`clients.py:871-880`). A keyless request therefore takes the
managed branch at 915-923, `get_or_create_omi_gateway_llm(feature_auto_lane_id(feature))`,
before the direct provider factory at 925-930 is considered. The gateway base
URL defaults to `http://127.0.0.1:9080` (`gateway_client.py:30`) when
`OMI_LLM_GATEWAY_URL` is unset. Neither the `backend` nor the `pusher`
container in the task listens there, so adding an `aws` profile alone leaves
chat, conversation structure and episode compose failing with a connection
error. Leaving `OMI_LLM_GATEWAY_FEATURE_MODE` unset changes nothing on that
path.

**Decision.** `get_llm` dispatches the `bedrock` provider explicitly, right
after the Anthropic and Perplexity guards (`clients.py:786-793`) and before
BYOK resolution (810) and the gateway branch:

```python
model, provider = _get_model_config(feature)
...  # existing anthropic / perplexity guards
if provider == 'bedrock':
    _require_client_budget(feature, uid=uid, provider='bedrock', allow_byok=False)
    # Either value may be None; the factory normalises it (see "Retry and timeout options").
    result = get_or_create_bedrock_llm(
        model, streaming, {'request_timeout': request_timeout, 'max_retries': max_retries}
    )
    return result.model_copy(update={'metadata': {**(result.metadata or {}), 'omi_resolved_model': model}})
```

- `get_or_create_bedrock_llm` lives in `utils/llm/providers.py` beside
  `get_or_create_openai_compatible_llm` (101). It normalises its options
  first ("Retry and timeout options" below), then caches a
  `ChatBedrockConverse` per (model id, streaming, normalised timeout,
  normalised retry count), with `region_name='ap-southeast-2'` and a
  `botocore.config.Config(read_timeout=timeout, retries={'total_max_attempts': retries + 1, 'mode': 'standard'})`.
- Only the `aws` profile maps a feature to `bedrock`. Every upstream profile
  keeps its `(model, provider)` pairs, so upstream dispatch, the BYOK branch
  and the gateway invariant are byte-for-byte unchanged when `MODEL_QOS` is
  not `aws`. `should_route_company_paid_features_through_gateway` keeps
  returning `True`.
- BYOK is not consulted for a `bedrock` feature. The fork has no BYOK users,
  and a client-supplied key must not switch an AWS-profile request onto a
  provider the task cannot reach.
- The prompt-cache binds at the end of `get_llm` (`clients.py:938-948`) are
  skipped by the early return. They are keyed on OpenAI model names
  (`supports_prompt_cache`, `uses_explicit_cache_and_chat_sanitizer`,
  `model_config.py:410-423`) and would not match an `au.anthropic.*` id
  anyway.
- `MODEL_QOS` falls back to `premium` with only a warning when the name is not
  a profile (`model_config.py:182-184`), which would silently put every feature
  back on the gateway. The port adds a startup check: when `MODEL_QOS=aws` is
  set and `get_active_profile_name()` is not `aws`, `main.py` and the pusher
  entrypoint raise.

**Rejected: run `backend/llm_gateway` as a third container with a Bedrock
upstream adapter.** It keeps the gateway invariant intact, but it adds a
service, a service token in Secrets Manager and a second hop to every call,
and the gateway's lanes are OpenAI chat-completions shaped, so Bedrock would
still need an adapter there. At one user there is no spend ledger to protect.

**Rejected: make `should_route_company_paid_features_through_gateway` return
`False` under the `aws` profile.** That sends managed calls to
`get_default_client` (`providers.py:254`), which knows only Gemini and the
OpenAI-compatible providers, and it weakens the upstream rule that no unset
flag can send paid traffic direct.

#### Retry and timeout options

`get_llm` takes `max_retries: int | None = None` and
`request_timeout: float | None = None` (`clients.py:762-771`). `None` means
the caller left the choice to the client, and `0` means no retry. Both
reach the dispatch above unchanged: most callers omit `max_retries`,
including both chat runners (`shaped_chat.py:43`, `agentic.py:1229`) and
conversation notes (`conversation_processing.py:532`), and
`feature_request_timeout` returns `None` for every feature outside
`_FOREGROUND_TIMEOUT_FEATURES` (`model_config.py:371-380`). The upstream
factories each define what `None` means:
`get_or_create_openai_compatible_llm` uses `options.get('max_retries', 1)`
and `options.get('request_timeout', 120)` (`providers.py:132-133`), and the
gateway factory uses `0` and `gateway_transport_timeout()` (165-166), because
the gateway behind it retries the provider itself. Neither computes with a
`None`.

Botocore counts differently from the OpenAI SDK. `max_retries=n` in
`ChatOpenAI` means n retries after the first request. In a `Config` object,
`retries.max_attempts` also counts retries only, while `total_max_attempts`
counts the first request too. In `AWS_MAX_ATTEMPTS` and the shared config
file, by contrast, `max_attempts` counts the first request. A `Config` passed
to the client overrides the shared config file
([boto3 retries](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/retries.html#available-configuration-options)).

**Decision.** `providers.py::_bedrock_client_options(options) -> tuple[float, int]`
normalises the options once, before the cache key and the `Config`:

| Caller passes | Normalised | `Config` |
| --- | --- | --- |
| `max_retries` omitted or `None` | 1 retry. Bedrock has no gateway behind it, so the client is the only retry layer, and 1 matches the direct-provider default (`providers.py:133`) | `retries={'total_max_attempts': 2, 'mode': 'standard'}` |
| `max_retries=0` | 0 retries | `retries={'total_max_attempts': 1, 'mode': 'standard'}`: one request, no retry |
| `max_retries=n`, n > 0 | n retries | `retries={'total_max_attempts': n + 1, 'mode': 'standard'}` |
| `max_retries < 0` or not an `int` (`bool` included) | none | `ValueError` before any client is built |
| `request_timeout` omitted or `None` | 120 s, the direct-provider default (`providers.py:132`) | `read_timeout=120` |
| `request_timeout=t`, t > 0 | t | `read_timeout=t` |
| `request_timeout <= 0` | none | `ValueError` |

The test is `is None`, never truthiness, so `0` is never read as "omitted".
The key is always `total_max_attempts` and never `max_attempts`, so no path
adds 1 to a retry count that is already exclusive of the first request.
`read_timeout` bounds each socket read, not the whole call. A non-streaming
`converse` returns its body in one read after generation, so it behaves as
the generation deadline. A `converse_stream` call is bounded per event.
Botocore retries only the initial request, before the first event, so a
retried stream never repeats text the caller has already seen.

The explicit callers on retained paths, with what they get:

| Caller | Passes | Total attempts |
| --- | --- | --- |
| `shaped_chat.py:43`, `agentic.py:1229` (`chat_agent`), `conversation_processing.py:532` (`conv_structure`, which passes a timeout but no retry count), and every other `get_llm(feature)` without `max_retries` | omitted | 2 |
| `get_flex_llm` ("Flex lanes", `memory_l2_flex`) | `0` | 1 |
| `invoke_chat_structured_gateway` under `aws` (workstream association) | `0` | 1 |
| `translation_core/providers.py:103` (`translation`) | `0` | 1 |
| `episodes/incremental.py:328` (`episode_incremental`) | `0` | 1 |
| `memory/canonical_consolidation.py:692` (`memory_l2`) | `0` | 1 |
| `episodes/composer.py:695` (`episode_composer`) | `1` | 2 |

**Other Bedrock clients, same rule.** `_AnthropicClientProxy`
(`clients.py:287`) builds `AsyncAnthropic(timeout=120.0, max_retries=1)`
today. Its Bedrock default becomes
`AsyncAnthropicBedrock(aws_region='ap-southeast-2', timeout=120.0, max_retries=1)`.
The Anthropic SDK counts `max_retries` as retries only, as the OpenAI SDK
does, so the value carries over unchanged, and it is passed explicitly so the
SDK default of 2 never applies. `BedrockEmbeddings` makes no call while the
index is cut (see "Embeddings"). When the index is restored it takes the
same `_bedrock_client_options` output through its `config`. The chat-file
answer path uses the `get_llm` model, so it follows the table above.

**Rejected: pass `max_retries` straight through as `max_attempts`.** This
would be correct for explicit values, but the omitted case still needs a
rule. Having two spellings would also let a later edit add the `+ 1` back.
One normalised count with `total_max_attempts` leaves one formula to check.

**Rejected: let `None` mean botocore's default.** Standard mode defaults to
three total attempts, and legacy mode, which `AWS_RETRY_MODE` can select,
defaults to five. A chat turn's latency would then depend on the host
configuration.

#### Direct gateway callsites

`get_llm` is not the only way onto the gateway. Every backend callsite of a
gateway client or lane (`git grep -n "get_or_create_omi_gateway_llm\|get_llm_gateway_client\|get_llm_gateway_base_url\|invoke_.*_gateway\|run_proactivity_gateway\|get_file_chat_gateway" backend -- ':!backend/tests' ':!backend/llm_gateway' ':!backend/testing' ':!backend/evals'`)
is ported or cut below:

| Callsite | Reachable in the MVP | Disposition |
| --- | --- | --- |
| `clients.py:915-923` managed `get_llm` branch | yes: every MVP feature | Ported: the `bedrock` dispatch above returns before it |
| `clients.py:889-905` BYOK gateway branch | no: the `bedrock` dispatch returns before BYOK resolution | Unreachable under `aws` |
| `clients.py:952` `get_llm_gateway_chat_structured` | no: imported by `conversation_processing.py:36` but called nowhere | Unreachable |
| `utils/memory/required_intake.py:56-63` `normalize`, the canonical memory required-intake Flex call (`memory_l2_flex`) | yes: `MEMORY_REQUIRED_INTAKE_ENABLED` defaults on (`config/required_memory_intake.py:17-18`). `POST /v3/memories` writes through `MemoryService._canonical_write` (`memory_service.py:3955-3958`), which marks the item required with `required_processing_payload`, then `write_canonical_external_memory` (`canonical_memory_adapter.py:1933`) reaches `write_canonical_extraction_memory`, which calls `after_capture` (1828) inside its 12 s inline budget. Conversation memory extraction writes through the same function | Ported, see "Flex lanes" below |
| `utils/memory/promotion_flex.py:41-47` `_get_gateway_flex_llm` and its `.bind(service_tier='flex')` (239) | no: `read_promotion_flex_control` returns the standard control unless `OMI_BACKGROUND_FLEX_CAPABLE` is true (`promotion_flex.py:87-91`, default `false`), and `llm_for_uid` then returns `None` (169-170) | Cut: `OMI_BACKGROUND_FLEX_CAPABLE` stays unset. The router's users (`utils/llm/memories.py:430`, `canonical_consolidation.py:899`, `x_connector.py:41`) keep their standard `get_llm` model, which takes the `bedrock` dispatch |
| `utils/task_intelligence/workstream_association.py:78` `_default_adjudicator` → `invoke_chat_structured_gateway` (`gateway_client.py:291`) | yes: `process_conversation.py:1945` calls it after memory extraction whenever the owner has an open workstream candidate | Ported: `invoke_chat_structured_gateway` gains the same `bedrock` check. Under the `aws` profile it returns `get_llm('chat_extraction', request_timeout=timeout_seconds, max_retries=0).with_structured_output(output_model).invoke(prompt)` and keeps returning `None` on any model error, so `_default_adjudicator` still answers `model_unavailable` (85) |
| `utils/other/chat_file.py:419` and `:475`, the `get_file_chat_gateway_async_client` / `_sync_client` file-chat lanes | yes: chat with an attachment | Ported by "Chat files: S3 plus Bedrock content blocks", which replaces both `_ask_files*` paths |
| `utils/retrieval/tools/perplexity_tools.py:150` `_post_gateway_chat_completion` | yes today: `agentic.py:1694` registers the tool unconditionally | Cut: `OMI_WEB_SEARCH_TOOL=off` (see "Cut switches") |
| `routers/public_shared_conversation_chat.py:314` | no: the web share page, not the Flutter app | Cut: `OMI_DISABLED_ROUTERS=public_shared_conversation_chat` |
| `routers/desktop_chat.py:1584`, `:1903` (`POST /v2/chat/completions`) | no: the macOS app only | Cut: `OMI_DISABLED_ROUTERS=desktop_chat` |
| `utils/llm/app_generator.py:191` `generate_image_via_gateway` | no: `routers/apps.py` only | Cut with the `apps` router |
| `utils/proactivity.py:82` `run_proactivity_model` → `run_proactivity_gateway` | no: `run_proactivity_model` has no caller at the base commit | Unreachable |
| `utils/llm/clients.py:441-476` OpenAI embeddings and `:1100-1102` Gemini embeddings gateway | no: `EMBEDDINGS_PROVIDER=bedrock` and the cut index (see "Embeddings") | Unreachable |
| `utils/llm/gateway_anthropic.py`, `utils/llm/desktop_gemini_gateway.py`, `utils/dream_capacity.py:90`, `utils/dream_harness_transport.py:277` | no: chat-agent gateway route off, desktop proxy, and Dream (routers cut, `DREAM_AGENT_ENABLED` off) | Unreachable |

**Flex lanes.** `required_intake.normalize` asks the gateway for its
`memory_l2_flex` lane and binds `service_tier='flex'` itself. Bedrock has no
OpenAI Flex lane, and an unreachable gateway would defer every required memory
to Dream retry, which the MVP cuts. A new `utils/llm/clients.py::get_flex_llm(feature, *, request_timeout)`
owns the choice for both Flex callers:

- When `_get_model_config(feature)` names `bedrock`, it returns
  `get_llm(feature, request_timeout=request_timeout, max_retries=0)` with no
  `service_tier` bind. The `aws` profile maps `memory_l2_flex` to Haiku.
- Otherwise it returns today's `get_or_create_omi_gateway_llm(...).bind(service_tier='flex')`.

`required_intake.normalize` and `promotion_flex._get_gateway_flex_llm` call
`get_flex_llm` and drop their own `.bind(service_tier=...)`, so upstream sends
the same request as before. The required-intake error classification
(`required_intake.py:68-76`) also maps botocore's `ReadTimeoutError`,
`ConnectTimeoutError` and a `ClientError` with code `ThrottlingException`,
`ServiceUnavailableException` or `ModelNotReadyException` to
`RequiredProcessingDeferred`, so a Bedrock outage does not spend the
processor's quality retry budget.

#### Request options at bind time

The provider constructor is not the only place OpenAI arguments enter a
request. Callers bind request kwargs after `get_llm` returns. For example, the
chat runner binds `max_completion_tokens=8192` (`agentic.py:1230`).
`ChatBedrockConverse._stream` camel-cases every bound kwarg and passes it to
`_converse_params`
([`bedrock_converse.py:1502-1518`](https://github.com/langchain-ai/langchain-aws/blob/214673ad41997525d12c2c5427431eb0626abb39/libs/aws/langchain_aws/chat_models/bedrock_converse.py#L1502-L1518)),
whose keyword-only signature accepts `maxTokens`, `tools`, `toolChoice`,
`serviceTier` and a few others, but not `maxCompletionTokens`, `extraBody` or
`promptCacheKey`
([`2048-2071`](https://github.com/langchain-ai/langchain-aws/blob/214673ad41997525d12c2c5427431eb0626abb39/libs/aws/langchain_aws/chat_models/bedrock_converse.py#L2048-L2071)).
An unknown key raises `TypeError` before any Converse request. `reasoning_effort`
is popped and validated against the model profile's `reasoning_effort_levels`
(1265-1290). It is ignored with a warning when the profile declares none, and
raises `ValueError` when the effort is not one of the declared levels.

**Decision.** Provider-specific request options go through one module,
`utils/llm/request_options.py`, and no retained path binds an OpenAI-only
kwarg directly. It unwraps a `RunnableBinding` with `getattr(model, 'bound', model)`,
as `notes_effort.py:10` already does, and branches on
`isinstance(underlying, ChatBedrockConverse)`:

| Helper | OpenAI-compatible model (unchanged upstream request) | `ChatBedrockConverse` |
| --- | --- | --- |
| `bind_chat_tools(model, tools, *, tool_choice='auto', max_output_tokens, extra_body=None)` | `model.bind(tools=tools, tool_choice=tool_choice, max_completion_tokens=max_output_tokens, **({'extra_body': extra_body} if extra_body else {}))` | `model.bind_tools(tools, tool_choice=tool_choice, max_tokens=max_output_tokens)`. `bind_tools` (1704-1787) converts the OpenAI tool dicts and resolves `'auto'` to `{'auto': {}}`. `max_tokens` becomes `inferenceConfig.maxTokens`. `extra_body` is dropped |
| `bind_reasoning_effort(model, effort)` | `model.bind(reasoning_effort=effort)` | returns `model` unchanged and records `record_fallback(component='llm_request', from_mode='reasoning_effort', to_mode='model_default', reason='unsupported', outcome='degraded')` |
| `bind_service_tier(model, tier)` | `model.bind(service_tier=tier)` | returns `model` unchanged |
| `bind_openai_cache(model, **params)` (`extra_body`, `prompt_cache_key`) | `model.bind(**params)` | returns `model` unchanged |

**Bind and invoke kwargs on the retained LLM paths** (`git grep -n "\.bind(" backend/utils backend/routers`, plus every `model_copy(update=...)` on a chat model, filtered to paths the MVP reaches):

| Site | Kwargs today | Under the `aws` profile |
| --- | --- | --- |
| `utils/retrieval/agentic.py:1230` `_run_openai_agent_stream` | `tools`, `tool_choice='auto'`, `max_completion_tokens=8192` | `bind_chat_tools(..., max_output_tokens=8192)` |
| `utils/retrieval/shaped_chat.py:81-84` `run_shaped_chat_stream` (the chat runner when `OMI_SHAPED_AGENT_MODE=on`, see "Runtime settings") | `tools`, `tool_choice='auto'`, `max_completion_tokens=8192`, and `extra_body` when the GPT-5.6 cache is on | `bind_chat_tools(..., max_output_tokens=8192, extra_body=...)`. `cache_enabled` is already false, because `model_supports_explicit_cache` (`prompt_cache.py:27`) does not match a Bedrock id |
| `utils/llm/notes_effort.py:31` `bind_notes_effort`, from `conversation_processing.py:570` (`conv_structure` on escalation) | `reasoning_effort='xhigh'` | Its model-name guard (10-14) already returns the model unchanged, because `ChatBedrockConverse.model` (a property over `model_id`, `bedrock_converse.py:754`) is an `au.anthropic.*` id that fails the GPT prefix check. It moves onto `bind_reasoning_effort` so the provider decision has one owner instead of a name match |
| `utils/llm/shaped_notes_transport.py:71-72` `isolated_notes_model`, around every `conv_structure` notes call (`conversation_processing.py:567`) and `notes_agent_serving.py:180` | n/a. It raises `TypeError` unless the model is `ChatOpenAI` or `ChatAnthropic` | Adds a `ChatBedrockConverse` branch that yields the model unchanged. `ChatBedrockConverse` defines no async methods, so `ainvoke` runs the sync boto3 call in LangChain's executor, and no connection pool is bound to the notes worker's event loop |
| `utils/llm/wake_word_adjudication.py:163` | `reasoning_effort='high'`, bound because the feature-mode flag is unset | `bind_reasoning_effort` |
| `utils/memory/required_intake.py:63`, `promotion_flex.py:239` | `service_tier='flex'` | `get_flex_llm` ("Flex lanes") |
| `utils/llm/prompt_cache.py:139` `with_cache_write_opt_out`, from `utils/llm/chat.py:1235` and `:1342` (metadata extraction in chat) | `extra_body={'prompt_cache_options': ...}`, unless BYOK | `bind_openai_cache`. Today it binds for every managed model |
| `utils/llm/prompt_cache.py:155` `bind_explicit_cache`, from `proactive_notification.py:452` | `extra_body`, `prompt_cache_key` | `bind_openai_cache` |
| `utils/llm/clients.py:938-948`, `:976` | `prompt_cache_key`, `extra_body` | Skipped by the early `bedrock` return, and keyed on OpenAI model names |
| `utils/translation_core/providers.py:102-108` `LunaTranslationProvider.translate` (`viewed_v1` policy) | `model_copy(update={'max_tokens': ..., 'max_output_tokens': ...})`, after `get_model('translation') != self.model_name` (98), where `model_name = LUNA_MODEL` (82) | The port changes the identity check to compare against `get_model('translation')` resolved at construction instead of the `LUNA_MODEL` constant, so a Bedrock model is not rejected as `config_incomplete`. Under `aws` the update sets only `max_tokens`, a declared `ChatBedrockConverse` field. The call keeps `max_retries=0`, one attempt ("Retry and timeout options") |
| `utils/episodes/composer.py:697` | `tools` only | Unchanged. `tools` is a `_converse_params` key, and `_format_tools` (3824) converts OpenAI tool dicts |
| `utils/memory_ingestion/adapters/production_like_model.py:788` | `temperature` | Unchanged. `temperature` is accepted |

**Message shapes.** The chat runners keep OpenAI message dicts in history: an
assistant turn with `tool_calls[].function.arguments` as a JSON string, and
`{'role': 'tool', 'tool_call_id': ..., 'content': ...}` results
(`agentic.py:1347-1363`, `shaped_chat.py:105-117`). LangChain's message
conversion turns those into `AIMessage.tool_calls` and `ToolMessage`, which
`_messages_to_bedrock` emits as `toolUse` and `toolResult` blocks. A system
message after the first turn (`chat_mount.py:62`) is hoisted into Converse's
`system` (2668-2685). The runners read text with `openai_content_text`
(`agentic.py:1118`), which already accepts the list-of-blocks content that
Converse chunks carry, and tool calls with `openai_tool_calls` (1158), which
reads `tool_call_chunks`.

**Tests (implementation card).** Every Bedrock test injects a fake
`bedrock-runtime` client through `ChatBedrockConverse(client=...)` that
records each `converse` / `converse_stream` call's keyword arguments and
returns a canned event stream. The fake runs against the `langchain-aws`
version pinned in both requirement files, so a library change that moves a
kwarg breaks the test.

- `tests/unit/test_llm_aws_dispatch.py`, with `MODEL_QOS=aws` and
  `OMI_LLM_GATEWAY_URL` unset: for `chat_agent`, `conv_structure`,
  `episode_composer`, `translation`, `chat_extraction` and `memory_l2_flex`,
  invoking `get_llm(feature)` sends exactly one request to the fake Bedrock
  client with the profile's `au.` model id, and the gateway factories
  (`get_or_create_omi_gateway_llm`, `get_llm_gateway_client`) are patched to
  raise, so a call that reaches them fails the test. A second case with
  `MODEL_QOS` unset asserts the managed branch still calls
  `get_or_create_omi_gateway_llm` (upstream unchanged). A third sets a BYOK
  OpenAI key under `aws` and asserts the request still reaches Bedrock.
- `tests/unit/test_bedrock_client_options.py` checks the real `Config`, not a
  call count on an injected client. The fake client bypasses `Config`, so
  these cases build the client through `get_or_create_bedrock_llm` with no
  `client=`, with static dummy credentials in the environment, and read
  `llm.client.meta.config`. It is parametrized over named cases, each with
  its own expected total attempts:

  | Case id | Call | `total_max_attempts` |
  | --- | --- | --- |
  | `chat_agent` | `get_llm('chat_agent', streaming=True)` (retries omitted) | 2 |
  | `conv_structure` | `get_llm('conv_structure', request_timeout=CONVERSATION_STRUCTURE_TIMEOUT_SECONDS)` (retries omitted) | 2 |
  | `memory_l2_flex` | `get_flex_llm('memory_l2_flex', request_timeout=12)` (passes 0) | 1 |
  | `translation` | `get_llm('translation', max_retries=0)` | 1 |
  | `episode_composer` | `get_llm('episode_composer', max_retries=1)` | 2 |

  For each case it asserts
  `config.retries == {'total_max_attempts': <expected>, 'mode': 'standard'}`,
  that `'max_attempts'` is absent from it, and that `config.read_timeout` is 120
  for an omitted timeout and equal to the passed value otherwise. Separate
  cases: `max_retries=-1`, `max_retries=True` and `request_timeout=0` raise
  `ValueError`, and omitted and explicit `max_retries=1` return the same
  cached instance.
- The same file counts attempts on the wire. It registers a
  `before-send.bedrock-runtime.Converse` handler on the real client's event
  system that returns a 429 `ThrottlingException` `AWSResponse`, with the
  standard-mode backoff patched to zero, and runs one `invoke` per case. It
  asserts exactly 1 send for `max_retries=0`, 2 for omitted, and 3 for
  `max_retries=2`. The handler sits below the retry handler, so this measures
  botocore's own counting. With `AWS_MAX_ATTEMPTS=10` and
  `AWS_RETRY_MODE=legacy` set in the test environment, the counts do not
  change.
- `_AnthropicClientProxy` under `aws` builds `AsyncAnthropicBedrock` with
  `max_retries == 1` and `timeout == 120.0`.
- Agent loop, for both `_run_openai_agent_stream` and `run_shaped_chat_stream`:
  the fake's first `converse_stream` emits a `toolUse` start, two
  `toolUse` input deltas and `stopReason=tool_use`. The test asserts the
  first call's `inferenceConfig.maxTokens == 8192` and
  `toolConfig.toolChoice == {'auto': {}}`, with every chat tool in
  `toolConfig.tools`, that the runner executed the named tool once with the
  joined arguments, and that the second call's `messages` holds an assistant
  `toolUse` block and a user `toolResult` block with the same `toolUseId`.
  The second call returns text, and the test asserts it reaches
  `full_response`.
- `invoke_chat_structured_gateway` under `aws` sends one Bedrock request and
  no gateway request, and returns `None` when the fake raises.
- `required_intake.normalize` under `aws` sends one Bedrock request with no
  `serviceTier`. A botocore `ReadTimeoutError` from the fake raises
  `RequiredProcessingDeferred`. Upstream, `get_flex_llm` still binds
  `service_tier='flex'` on the gateway model.
- `request_options`: each helper's OpenAI branch binds exactly the kwargs in
  the table, and each `ChatBedrockConverse` branch produces a `converse`
  request with no `TypeError`. A census test walks the call graph and asserts
  no retained path calls `.bind(max_completion_tokens=`, `.bind(extra_body=`,
  `.bind(reasoning_effort=` or `.bind(service_tier=` outside
  `request_options.py`.
- `isolated_notes_model` yields a `ChatBedrockConverse` unchanged, and one
  `get_conversation_notes` call under `aws` reaches the fake.

### Embeddings: Titan input bound and the cut index

**No embedding call while the index is cut.** Pinecone is unconfigured in the
MVP, so `database/vector_db.index` is `None` and every vector write or query
is discarded. Several callers still embed first and learn that later:
`save_structured_vector` (`process_conversation.py:2191`) calls
`generate_embedding` and, for external-integration conversations, an LLM
metadata extraction (2204-2210), and only then reaches `upsert_vector2`, which
returns `False` on `index is None` (`vector_db.py:173`). That runs once per
completed conversation from the finalizer (`finalizer.py:111`), from
`process_conversation.py:3107`, and from `smart_merge.py:996`.

The port adds one predicate, `vector_db.vector_index_configured() -> bool`
(`index is not None`), and every caller that pays for a provider call before
reaching the index checks it first:

| Caller | Today | Port |
| --- | --- | --- |
| `save_structured_vector` (2175) | embeds, extracts metadata, then `upsert_vector2` returns `False` | first check after the existing skip guards: when unconfigured, count `outcome='skipped_index_unconfigured'` and return `True` with no provider call. `True` because nothing is pending, so `apply_settled_enrichment` (2107) does not raise "vector is not ready" and the finalizer does not record a degraded fallback for a deliberate cut |
| `upsert_vector2` (172) | counts `outcome='error'` on `index is None` | counts `skipped_index_unconfigured`, still returns `False` for any direct caller |
| `query_vectors` and the other `vector_db` helpers | check `index is None` before embedding (222, 356, 469, 564, 781 and the rest) | unchanged |
| `utils/mcp_server/handlers/conversations.py:454` `search_conversations_core` | passes `embed_query`, so `resolve_mcp_conversation_search_ids` embeds before `query_vectors` returns empty | passes `embed_query=None` and skips the call when unconfigured, then falls through to its existing keyword search (487-497) |
| `utils/app_integrations.py:446` `_retrieve_contextual_memories` | embeds the question, then `query_vectors_by_metadata` returns empty | returns `[]` before embedding when unconfigured. Its caller is app proactive notifications, cut with `apps` |
| `routers/conversations.py:2481`, `utils/retrieval/tool_services/conversations.py:330`, `utils/retrieval/tools/conversation_tools.py:786` | already gate the embed on `index is not None` / `index_available` | unchanged |

`OMI_CONVERSATION_SUMMARY_VECTOR_UPSERTS_TOTAL` (`utils/metrics.py:426`)
gains the `skipped_index_unconfigured` label value, so a cut index reads as
skipped rather than as an error rate of 100%.

**Titan input bound.** Titan Text Embeddings V2 accepts at most 8,192 tokens
or 50,000 characters per input and rejects a longer input with a 400
`ValidationException` ("Too many input tokens") instead of truncating it
([model card](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html)).
AWS publishes only an average English ratio of about 4.7 characters per
token. No character count guarantees a token count: code, CJK text and emoji
can run below one character per token. Titan has no token-counting API (the
Bedrock `CountTokens` model cards list no Titan embedding model), and the existing fitter
(`_fit_openai_embedding_text`, `gateway_client.py:726`) counts with OpenAI's
`cl100k` encoding and runs only on the gateway path, which this port leaves
off. So the bound is enforced by Titan itself, with a deterministic retry:

1. `_fit_titan_input(text)` removes NUL bytes, maps an empty result to one
   space (as the OpenAI fitter does), and keeps at most the first 50,000
   characters, which is Titan's hard character limit.
2. `_TitanEmbeddings.embed_one(text)` calls `invoke_model` with that input.
3. On a `ValidationException` whose message contains "too many input tokens"
   (compared case-insensitively), it halves the input (keeps the first
   `len // 2` characters, cut back to the last whitespace in the final 10% when
   there is one) and calls again. It stops after 5 halvings. The last attempt
   is at most 1,562 characters, which stays under 8,192 tokens even at 4
   tokens per character (a byte-level tokenizer's worst case, one token per
   UTF-8 byte). A sixth rejection raises `EmbeddingInputTooLong`, which the
   callers already treat as a provider failure (the finalizer absorbs it,
   `finalizer.py:102-130`).
4. Any other `ValidationException`, and every other error, is raised unchanged
   on the first attempt. Throttling keeps botocore's `standard` retry mode.

Prefix truncation matches the current gateway fitter's behaviour: the vector
represents the start of the text. `embed_documents` applies `embed_one` to each
input in order, so positional alignment with the caller's list holds. Each
retry logs `embedding_fit outcome=halved chars=<n>` and counts
`omi_embedding_input_fit_total{outcome}` (`fit`, `halved`, `too_long`), so a
workload that keeps hitting the retry is visible before Pinecone or pgvector is
turned on.

**Rejected: a fixed character cap such as 24,000 characters.** A cap that is
safe for every script would be the 1,562-character floor above, which would
discard most of a long English summary on every call. A larger cap is a guess
that fails for dense text.
**Rejected: a local tokenizer.** AWS does not publish Titan's tokenizer, and
`cl100k` is a different vocabulary, so it would give a confident wrong count.

**Seam.** `utils/llm/clients.py` builds `_TitanEmbeddings` (a thin
`BedrockEmbeddings` subclass that overrides `embed_query`, `embed_documents`
and their async forms) as `_OpenAIEmbeddingsProxy._default` when the new
`EMBEDDINGS_PROVIDER=bedrock` setting is present. The BYOK branch keeps OpenAI. `langchain-aws`
re-raises the botocore `ClientError` unchanged in current releases; versions
before that wrapped it in `ValueError("Error raised by inference endpoint: …")`.
The retry calls `self.client.invoke_model` directly, so the pinned
`langchain-aws` version cannot change what it sees.

**Tests (embeddings card).**

- With a botocore `Stubber`: an input rejected once with "Too many input
  tokens" is retried at half length and returns the second vector. Five
  rejections then success returns a vector from a ≤ 1,562-character input.
  Six rejections raise `EmbeddingInputTooLong`. A `ValidationException` with
  another message, and an `AccessDeniedException`, are raised after one call.
- 60,000 characters are sent as 50,000. `""` and `"\x00"` are sent as `" "`.
- `embed_documents([a, b, c])` returns three vectors in order when `b` needed
  a retry.
- With `vector_db.index = None`: `save_structured_vector` returns `True`,
  counts `skipped_index_unconfigured`, and the stubbed embeddings and
  `retrieve_metadata_from_*` record zero calls. `apply_settled_enrichment`
  does not raise. `search_conversations_core` makes no embedding call and
  returns its keyword-search result.
- Deployed, with Pinecone unset: finalize one conversation and confirm that
  CloudTrail shows no `InvokeModel` on `amazon.titan-embed-text-v2:0` for it.

### Chat files: S3 plus Bedrock content blocks

`POST /v2/files` and `/v2/files/video` upload attachments to OpenAI Files today
(`utils/other/chat_file.py:262` and 343), and the answer path calls the LLM
gateway's file-chat lanes (`_ask_files_stream` at 397 through
`get_file_chat_gateway_async_client`, 419; `_ask_files` at 462 through
`get_file_chat_gateway_sync_client`, 475).

- Store the bytes in `BUCKET_CHAT_FILES` under `{uid}/files/{file_id}`. Keep
  the `openai_file_id` field on `u/files/{id}` and put the S3 key in it, so the
  rows and `download_owned_chat_file` (115) keep their shape. A video's
  filmstrip goes to `{uid}/files/{file_id}.strip.jpg`, and that key replaces
  the OpenAI id in `video.strip_file_id`.
- At answer time, read the object and send it to `ChatBedrockConverse` as an
  image or document content block, replacing both `_ask_files*` paths. What
  the upload may store, and how many blocks one request may carry, follow the
  attach contract below.
- Thumbnails and deletion follow the private-object contract below.

#### Attach contract: admit only what Converse accepts

The current upload admits what OpenAI Files accepts, and the answer path
finds out later. `/v2/files` takes parts up to 50 MiB
(`utils/multipart.py:19` `CHAT_FILE_MAX_PART_SIZE`, `routers/chat.py:1519`).
Its document test is `chat_file_is_document` over
`CHAT_FILE_DOCUMENT_EXTENSIONS` (`models/chat.py:69-206`), and its image test
is any `image/*` MIME that Pillow can open (`chat_file.py:230`, `:270-283`).
Converse is narrower
([DocumentBlock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_DocumentBlock.html),
[ImageBlock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ImageBlock.html),
[Message](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Message.html),
[inference restrictions](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-api-restrictions.html)):

- Document `format` is one of `pdf`, `csv`, `doc`, `docx`, `xls`, `xlsx`,
  `html`, `txt`, `md`. Each document is at most 4.5 MB, and a message carries
  at most 5. The document `name` allows only letters, digits, single spaces,
  hyphens, parentheses and square brackets, and AWS advises a neutral name
  because the model reads it.
- Image `format` is one of `png`, `jpeg`, `gif`, `webp`. Each image is at
  most 3.75 MB and 8000 × 8000 px, and a message carries at most 20. Claude
  reads only the first frame of an animated GIF.
- A message that carries a document also carries a text block.
- The whole request stays under the 25 MB invocation quota.

Uploads that pass today and would fail at answer time include every PPTX the
app's picker offers (`app/lib/providers/message_provider.dart:487-508`), PPT,
RTF, ODT, every code suffix, any document over 4.5 MB, and BMP or TIFF photos.
The port moves every one of those checks to upload time, so a file that is
stored can always be sent.

**Admission table.** `FileChatTool.upload` classifies each file once, by
suffix, or by MIME when the name has no suffix, exactly as
`chat_file_is_document` does today. It records the result in a new
`bedrock_format` field on `FileChat`. The answer path reads that field and
never re-derives the format.

| Class | Inputs | Stored object | `bedrock_format` |
| --- | --- | --- | --- |
| Native document | `pdf`, `csv`, `doc`, `docx`, `xls`, `xlsx`, `html`/`htm`, `txt`/`text`, `md`/`markdown` | original bytes | the matching Converse format (`htm` → `html`, `text` → `txt`, `markdown` → `md`) |
| Text document | every other suffix in the "Text and code" group of `CHAT_FILE_DOCUMENT_EXTENSIONS` (code, config, `json`, `xml`, `yaml`, `log`, `srt`, `vtt`, `ics`, `vcf`, `eml`, `mht`/`mhtml`, `mime`, `nws` and the rest), plus `tsv` and `iif` | original bytes, after a check that they decode as strict UTF-8 (BOM allowed) and contain no NUL byte | `txt` |
| Converted document | `pptx`, or MIME `application/vnd.openxmlformats-officedocument.presentationml.presentation` | Markdown text extracted from the slides (below) | `md` |
| Native image | Pillow `img.format` of `JPEG`, `PNG`, `GIF` or `WEBP` | original bytes, unless the size rule below re-encodes them | `jpeg`, `png`, `gif`, `webp` |
| Converted image | any other format Pillow opens (`BMP`, `TIFF`, `ICO`, `MPO`, `PPM` and the rest) | first frame re-encoded: PNG when it has an alpha channel, otherwise JPEG at quality 90 | `png` or `jpeg` |
| Rejected | `ppt`, `pot`, `pps`, `ppa`, `pwz`, `wiz`, `dot`, `odt`, `rtf`, `xla`, `xlb`, `xlc`, `xlm`, `xlt`, `xlw`; the Apple iWork and Google Apps MIME types; a text document that is not UTF-8; an image Pillow cannot open (HEIC, as today); everything else | nothing | n/a. 400 |

The image class goes by what Pillow decodes, not by the file name. A
converted image's row `mime_type` becomes `image/png` or `image/jpeg`, so the
client's `mimeTypeToFileType` (`schema/message.dart:124`), the thumbnail and
the answer path all agree on one format. Videos keep their route. The sheet
and filmstrip are JPEGs `video_frames.py` builds (383, 396).

**Size limits after classification:**

- **Upload part.** Stays at 50 MiB, which video clips need. It bounds the
  bytes read before classification, not what is stored.
- **Documents.** The stored object is at most 4,500,000 bytes, otherwise 400.
  A PDF must also open with `pypdf` and have at most 100 pages, otherwise 400.
  The count goes into a new `page_count` field. `UNVERIFIED`: whether the
  100-page Claude limit and the 4.5 MB cap apply to PDFs sent without
  citations through Converse. AWS says Claude 4 lifts the 4.5 MB cap for
  PDFs, but the console still enforces it, so the port keeps both limits.
- **PPTX extraction.** Read the archive with `zipfile`: at most 1,000
  members, each `ppt/slides/slide*.xml` part at most 10 MB decompressed and
  50 MB in total, and any part containing `<!DOCTYPE` is refused. Parse the
  slides in numeric order with `xml.etree.ElementTree`. Write `## Slide N`
  followed by the slide's `a:t` runs, one paragraph per `a:p`. Speaker notes
  and images are dropped. An archive that breaks a bound, or yields no text,
  gets a 400. The Markdown must fit the 4.5 MB document cap.
- **Images.** The stored object is at most 3,750,000 bytes and 8000 px on
  each side. A larger image is downscaled once, deterministically, to a
  2048 px longest edge (`Image.thumbnail`, `LANCZOS`). It is re-encoded in
  its own format: JPEG and WebP at quality 85, PNG with `optimize=True`,
  and GIF as its first frame in PNG. The row's `mime_type` and
  `bedrock_format` follow the stored bytes, so an oversized GIF becomes
  `image/png` and `png`. A result still over the cap gets a 400.
  The video sheet, the filmstrip and `window_sheet` output go through the
  same check before they are stored or sent.

**User-visible failure.** Every rejection raises `UnsupportedChatFileError`
with a reason the user can act on. For example: "'.pptx' files over 4.5 MB
of text can't be read in chat", "PDFs over 100 pages aren't supported in
chat", or "'.rtf' files aren't supported in chat. Save it as PDF or DOCX."
The routes already turn that error into a 400 with the text as `detail`
(`routers/chat.py:1544-1545`, `:1619-1620`). The client drops it today:
`_uploadFilesBatch` (`backend/http/api/messages.dart:445-458`) throws a bare
exception, and `uploadFiles` (`message_provider.dart:589-594`) shows the
generic "Failed to upload file". In the port `_uploadFilesBatch` throws a
`ChatFileRejectedException(detail)` on a 400 that carries a `detail`, and
`uploadFiles` shows that detail in the snackbar. Other failures keep the
generic text. The picker's `allowedExtensions` list is unchanged, because
every suffix in it is in a retained class.

**Answer-time request budget.** `get_chat_files_desc` returns up to 10 files,
newest first (`_requested_file_limit`, `chat_file.py:244`). The new
`_bedrock_blocks(question, files)` keeps that order. It takes:

- the question as the first text block;
- at most 5 documents, and PDFs only while their `page_count` total stays at
  or below 100;
- every image, never more than 10 from this list;
- only while the inline bytes stay at or below 20 MB.

Each included file has a text block naming it, followed by its content
block. The document block's `name` is the neutral `document-{n}`, so user
file names never reach the `name` field. Files that do not fit are listed in
a final text block ("Not included in this request: report.pdf (document
limit)"), so the model can ask the user to narrow the question. A row with
no `bedrock_format` gets the existing `UnsupportedChatFileError` text and
no provider call. No such row exists in the new store.

**Bounded S3 reads.** Every attachment, strip and thumbnail read is a
`GetObject` with `Range: bytes=0-{cap}`, where `cap` is the row's class
limit (4,500,000 or 3,750,000). It refuses a response whose `ContentRange`
total exceeds the cap. `download_owned_chat_file(max_bytes=...)` keeps its
contract with the same read. A missing key (`NoSuchKey`) raises
`StaleChatFileError`. A Converse `ValidationException` raises
`ProviderRejectedChatFileError`. Because admission already enforces each
file's format and size, `search_files_tool` treats that exception as a
request-shape fault (`file_tools.py:198-211`): it logs at error level and
returns its existing "I encountered an error while searching the files"
reply. `_provider_400_names_request_field` reads OpenAI error fields and
gets a Bedrock branch that always answers true.

**Rejected: keep the OpenAI allowlist and let Converse reject at answer
time.** The upload succeeds and shows a thumbnail. The failure arrives later,
as a generic chat error the user cannot connect to the file.
**Rejected: convert Office formats with headless LibreOffice.** It adds
hundreds of MB to both images and a large parser for untrusted input, all
for PPTX, which a bounded `zipfile` text extraction covers.

**Tests (implementation card).**

- A closed-world test walks every entry in `CHAT_FILE_DOCUMENT_EXTENSIONS`
  and `CHAT_FILE_DOCUMENT_MIME_TYPES`. It asserts that each lands in exactly
  one class of the admission table, and that every admitted class has a
  Converse format. A new suffix cannot be admitted without one.
- `tests/unit/test_messaging_modalities.py:365`
  `test_documents_use_real_file_chat_allowlist` keeps `pptx` admitted, and
  asserts `bedrock_format == 'md'` plus `## Slide 1` text from a fixture deck.
- Upload: a 4,500,001-byte document, a 101-page PDF, a non-UTF-8 `.py`, an
  `.rtf`, a PPTX zip bomb and a PPTX with a `DOCTYPE` each get 400 with their
  reason. A 9000 px PNG is stored at 2048 px. A BMP is stored as JPEG with
  `mime_type` `image/jpeg`.
- Answer time: 6 documents produce 5 document blocks and an omission note.
  Block names match `document-\d+`. The 20 MB budget and the 100-page PDF
  budget each stop inclusion. An S3 object larger than its cap raises before
  any provider call.
- Flutter: a 400 with `detail` shows that text in the snackbar. A 500 shows
  the generic text.
- Deployed: one PDF, DOCX, XLSX, PPTX, Markdown, PNG, JPEG, GIF and WebP each
  go through `POST /v2/files`. A `POST /v2/messages` asking about each one
  returns an answer that quotes its content.

#### Private chat thumbnails

Today a thumbnail is a public object. `upload_multi_chat_files`
(`utils/other/storage.py:2343`) uploads `{uid}/{thumbnail_name}`, calls
`blob.make_public()` (2365) and returns `blob.public_url`. The upload routes
store that URL in `u/files/{id}.thumbnail` (`routers/chat.py:1567-1577`,
`utils/media/video_upload.py:39-47`). The chat page renders it with an
unauthenticated `CachedNetworkImage` (`pages/chat/widgets/files_handler_widget.dart:141`).
`BUCKET_CHAT_FILES` blocks public access in this port, so that URL would
return 403. The contract below replaces the public URL with an owner-checked
backend route.

**Object key.** The backend mints the key from the file id, never from the
upload's file name: `{uid}/thumbnails/{file_id}.{ext}`. The row stores it
in a new `thumbnail_key` field on `FileChat` (`models/chat.py:380`). Every key
in the bucket starts with `{uid}/`, so the owner purge that account deletion
already runs on `BUCKET_CHAT_FILES` (`storage.py:260`, prefix `{uid}/`) covers
attachments, filmstrips and thumbnails. Writes carry no ACL and keep the
existing `owner_storage_write_gate`. `upload_multi_chat_files` becomes
`upload_chat_thumbnail(uid, file_id, source_path) -> key`, and all four
callers move together: `routers/chat.py:1568` (`/v2/files`), `:1643` (legacy
`/v1/files`), `utils/media/video_upload.py:39` (video) and
`utils/messaging/adapters/media.py:227` (channels). Minting from the id also
removes a collision: the channel adapter names the thumbnail after the
attachment's own name, so two photos named `image.jpg` overwrite each other's
thumbnail today.

**Thumbnail format.** `File.generate_thumbnail` (`chat_file.py:212-224`)
saves the thumbnail in the source's Pillow format, so the thumbnail format is
the stored image's format from the attach contract above. That is one of
JPEG, PNG, GIF or WebP, because converted images are already PNG or JPEG. A
video poster is always a JPEG (`_write_poster`, 309). One fixed map gives both
the key suffix and the object's `ContentType`:

| Pillow format | `{ext}` | `ContentType` |
| --- | --- | --- |
| `JPEG` | `jpg` | `image/jpeg` |
| `PNG` | `png` | `image/png` |
| `GIF` | `gif` | `image/gif` |
| `WEBP` | `webp` | `image/webp` |

An animated GIF's thumbnail is its first frame, saved as GIF. A format not in
the map raises before any S3 write, which the attach contract makes
unreachable. `upload_chat_thumbnail` sets `ContentType` on `PutObject`.
The route serves the object's own `ContentType`, not the row's.

**Fetch route.** A new `GET /v2/files/{file_id}/thumbnail` in
`routers/chat.py` takes `auth.get_current_user_uid`. It reads the row with
`chat_db.get_chat_files(uid, [file_id])`, so another user's id finds no row.
It returns 404 when there is no row, a row with `cleanup_pending_at` (no chat
lists it any more, see Deletion), no `thumbnail_key`, a key outside
`{uid}/`, a key whose suffix is not in the format map, or no object.
Otherwise it streams the object with its stored `ContentType`,
`X-Content-Type-Options: nosniff`, `Cache-Control: private, max-age=86400`
and the object's ETag.
The route needs an entry in `route_policy_manifest.yaml` beside `/v2/files`
(line 87).

**Projection.** The stored `thumbnail` field holds the stable, unsigned URL
`{BASE_API_URL}/v2/files/{file_id}/thumbnail`, which never expires. Every
reader then returns a working value without re-signing anything:

- the upload responses (`routers/chat.py:1586` `client_dump`, `routers/chat_video.py:98`);
- `GET /v2/messages`, which re-attaches rows from `u/files`
  (`database/chat.py:437-449`);
- the human message's embedded `files` copy, which `utils/chat_turn.py:354`
  sets and `_persist_message` (388) writes into `u/messages`;
- `GET /v2/desktop/messages` (`routers/chat_sessions.py:216`), which returns
  that embedded copy as stored;
- the client's own `cachedMessages` list in SharedPreferences
  (`backend/preferences.dart:1365-1375`), which `chat_history_state.dart:280`
  shows when the server list is empty.

The URL must be absolute. `FilesHandlerWidget._isLocalPath` (line 14) treats
a value starting with `/` as a local file path.

**Client.** `FilesHandlerWidget._thumbnailImage` (112) hands network URLs to a
small stateful `ChatThumbnailImage`, modelled on `widgets/omi_map_preview.dart:146-178`.
It resolves `getAuthHeader()` (`backend/http/shared.dart:100`) before the
first fetch and shows the existing fallback tile while the header resolves.
It then passes `httpHeaders: {'Authorization': ...}` and
`cacheKey: 'chat-thumb:<file id>'`, so the image cache survives token
changes. The header is attached only when the URL's origin equals
`Env.apiBaseUrl`'s origin, so the bearer token never goes to another host. On
an error it resolves the header once more (the token may have expired since
the first build) and retries once, then shows the fallback tile.

**Deletion.** Six facts about the base constrain the design:

- A failed provider delete is logged and its row deleted anyway
  (`utils/other/chat_file.py:628-636`), which orphans the object.
- Cleanup finds rows only through the session's `file_ids` (624-627), and
  every cascade route deletes that session right after cleanup:
  `DELETE /v2/chat-sessions/{session_id}` through
  `delete_chat_session(cascade_messages=True)` (`database/chat.py:892-910`),
  the implicit-session branch of `DELETE /v2/messages`
  (`routers/chat.py:356-357`), and the legacy `DELETE /v1/messages`
  (`routers/chat.py:1683-1717`, still mounted, not called by the app) at
  1714-1715.
- Both messages routes delete messages before cleanup runs: `clear_chat`
  (`routers/chat.py:342-344`, `:1700-1702`) commits the deletes in batches of
  at most 200 (`database/chat.py:648-684`; the 450 default is capped at 651).
  Nothing written after that point can keep the messages.
- A file row belongs to the uid, not to a session. `FileChat`
  (`models/chat.py:381`) has no session field. A chat turn links its
  `file_ids` into the resolved session with an `ArrayUnion`
  (`utils/chat_turn.py:345-348` through `add_files_to_chat_session`,
  `database/chat.py:943-947`), and so does the channel adapter
  (`utils/messaging/adapters/media.py:409-411`). Nothing checks other
  sessions, so one file can be listed by two sessions of the same uid, and a
  link can land while a cleanup runs. Today `DELETE /v2/messages` therefore
  deletes a file that another chat still shows. `DELETE /v2/chat-sessions`
  deletes no files at all.
- A chat turn writes in separate steps: the file link (`utils/chat_turn.py:348`),
  the quota record (362-383), then the session's message link and the human
  message itself (385-388), whose embedded `files` copy names the attached
  rows. A clear that runs between the first and the last of these deletes the
  messages it can see, and the turn then writes a message naming files the
  clear has detached. The AI message (`chat_turn.py:463`) sets no `files`.
- A kept session's `file_ids` is what the chat agent can read.
  `search_files_tool` (`utils/retrieval/tools/file_tools.py:160-192`, a core
  tool at `utils/retrieval/agentic.py:274`) searches every id the session
  lists. A cleared history whose session still lists the ids is not an empty
  chat.

**Decision: one operation fence per session, shared by links, attachment
message writes and deletes, and a clear whose logical detach commits with its
last message batch.**

The session document `u/chat_sessions/{S}` gains two fields:

| Field | Meaning |
| --- | --- |
| `file_epoch: int`, 0 when absent | Bumped by every delete claim on `S`. A turn keeps the epoch its link ran under, and its attachment message commits only under that same epoch |
| `file_op`, absent when no delete is in flight | `{op_id, record_id, kind, epoch, file_ids, lease_until, destroyed_at}`. `op_id` names the worker that may write the operation's next step, and a takeover replaces it. `record_id` names the operation itself: the claim sets it to the claim's `op_id` and nothing changes it, so it still names the request that claimed after a takeover. `kind` is `clear_keep` (explicit `DELETE /v2/messages`), `clear_drop` (implicit `DELETE /v2/messages`, `DELETE /v1/messages`) or `delete` (`DELETE /v2/chat-sessions`). `epoch` is the claim's epoch. `file_ids` is the list the claim read. `destroyed_at` is written by the completion transaction of a `clear_keep` |

Each claim also creates an **operation record** `u/chat_session_ops/{record_id}`:
`{session_id, kind, epoch, file_ids, unsettled_file_ids, state, at, terminal_at, expires_at}`.
`file_ids` is the claim's list, and `unsettled_file_ids` starts as a copy of
it. `state` is `claimed`,
`completed`, `released` or `settled`. Only the operation's own completion
transaction writes `completed`; only `release` and a recovery that releases
write `released`; only the settle batch that empties `unsettled_file_ids`
(whoever runs it) writes `settled`, in the same commit that consumes the
last row claims. The record outlives `S`, so it is the one fact
that says whether *this* request's delete committed.

**Every open record stays discoverable.** A `completed` record always has a
non-empty `unsettled_file_ids`, and each id in it names a row that still
carries `cleanup_claims[S]` with this `record_id`: the claim wrote those
entries, a settle batch removes an entry only in the commit that also removes
its id from `unsettled_file_ids`, and step 4 deletes only rows with no claim
left (see step 3). So no crash between two settle transactions can leave a
`completed` record that no row points to. The retry owner also finds open
records directly, by their own age (below), so discovery does not rest on the
row pointers alone. A request credits
success only from its own record, never from the state of `S`: a missing
`S`, or a `destroyed_at` in a `file_op` with another `record_id`, may be
another request's work.

**Record retention follows the cleanup, not the request.** `claimed` and
`completed` are open states: the operation still owes a release or a settle,
and only its record can say which. Recovery is request-driven (a link, a
delete, or the retry owner on the next chat clear), so it can come days
later, and a record in an open state carries no `terminal_at` or
`expires_at` and is never deleted. The transaction that writes `released` or
`settled` also writes `terminal_at = now` and
`expires_at = now + CHAT_SESSION_OP_RESPONSE_RETENTION_SECONDS` (86,400 s).
From then on the record only answers a late `release` from a worker whose
answer was lost, and 24 hours is far longer than any request can live behind
the ALB idle timeout (see "Hosting"). The retry owner's sweep (below) deletes
a record only in a transaction that re-reads it and finds a terminal state
and `expires_at < now`. Open records are absent from the sweep's
`expires_at` range query, so neither its age nor a bounded or failed scan
can remove a record that a cleanup still needs. A second index on
`(state, at)` lets the retry owner list open records older than
`CHAT_FILE_CLAIM_STALE_SECONDS` and resume them. A stale worker that finds no
record after the terminal retention has passed answers 409
`chat_delete_superseded`; nobody is waiting for that answer any more.

The file row `u/files/{f}` gains four fields, written through
`add_multi_files` (`database/chat.py:701`) by all four upload callers:

| Field | Meaning |
| --- | --- |
| `session_refs: list[str]`, `[]` at upload | The sessions that linked this file. It is an index. A reference counts only when the session also exists and lists the file in its `file_ids`, checked inside the transaction that uses it. That check is the **live-reference** rule below |
| `cleanup_claims: dict[str, {epoch, record_id, at}]`, `{}` by default | One entry per session whose delete is in flight, keyed by session id, holding that claim's epoch, its operation record id and time. It is the retry pointer written before anything is destroyed, and `record_id` lets the retry owner find the operation even after `S` is gone. Two chats that share the file and are deleted together each hold their own entry |
| `cleanup_claimed_at`, absent when `cleanup_claims` is empty | The oldest entry's time. Every transaction that changes `cleanup_claims` rewrites it, so the retry owner finds old claims with one range query |
| `cleanup_pending_at`, absent by default | No live reference is left, and the row is waiting only for S3. It blocks links, and the thumbnail route answers 404 for it |

After upload, every write to these fields, every link, every attachment
message write and every destroy batch runs in one `@firestore.transactional`
function that reads `S` and the file rows it decides on. Concurrent writers
therefore conflict on `S` or on a shared row, and one retries, under
Firestore's optimistic transactions or the adapter's `SERIALIZABLE`
transactions (see "Document store"). No step decides from a snapshot taken
outside its own transaction.

**Fence and lease.** A step of operation `op` is a *fenced write*: its
transaction commits only when `S.file_op.op_id == op`, and otherwise raises
`StaleChatOperation` and writes nothing. Every fenced write also sets
`lease_until = now + CHAT_FILE_OP_LEASE_SECONDS` (60 s; one batch of 200
message deletes takes well under a second). The lease grants nothing by
itself. It only says when another process may take the operation over, and a
takeover writes a new `op_id`, so every later write of the old worker fails
the fence. A worker that stalls past its lease therefore loses its remaining
steps; it never commits over its successor. Once `S` is gone the fence has
nothing to read, and every step left (settle, delete objects) is idempotent:
session ids are uuid4, so a deleted session never returns and never gains a
reference.

**Link.** `chat_db.link_files_to_chat_session(uid, session_id, file_ids) -> LinkResult(linked, epoch)`
replaces `add_files_to_chat_session`, and both callers move to it
(`chat_turn.py:348`, and `media.py:411`, which is cut with `messaging` but
calls the same function). It runs one transaction. It reads the session and
returns `linked=[]` when the session is gone, which keeps the `NotFound`
tolerance of `_update_chat_session_if_exists` (914-934). When `S.file_op`
exists it links nothing: if the lease has expired it first calls
`recover_chat_session_op(uid, S)` (below) and runs the transaction once more,
and if an operation is still there it returns `linked=[]`. It then reads each
row. A row that is missing, has `cleanup_pending_at`, or has no
`session_refs` field is not linked. Every other row gets `session_id` added
to `session_refs`, and its id is added to the session's `file_ids` in the
same commit. The function returns the ids it linked and `S.file_epoch`.
`run_chat_turn` sets `message.files_id = [i for i in new_file_ids if i in linked]`,
reads `message.files` for those ids, and calls `chat_session.add_file_ids(linked)`.
A file it could not link is answered as a missing row is today: the turn
continues without it. No row without `session_refs` exists in the new store,
so that rule only keeps a malformed row out of any session.

**Attachment message write.** When `message.files_id` is not empty,
`run_chat_turn` replaces `add_message_to_chat_session` plus `_persist_message`
(385-388) with `chat_db.add_turn_message(uid, session_id, message, epoch)`.
It runs one transaction. It reads `S` and raises `StaleChatEpoch` when `S` is
gone, `S.file_epoch != epoch`, or `S.file_op` exists. Otherwise it creates
the message document, prepared by the same `prepare_for_write` path as
`add_message`, and adds its id to `S.message_ids` in the same commit. The
mentor side effect of `add_message` runs after the commit, as today. On
`StaleChatEpoch` the turn writes no message and starts no agent. It returns
the quota-accounting failure shape (`chat_turn.py:376-380`): when typed
failures are on, `error: {"error":"server_error","message":"chat_cleared"}`,
then a `done:` frame whose reply says the chat was cleared before the
message was saved and asks the user to send it again. The quota record
written at admission stands; this port adds no refund path.

The link, the attachment message write and the claim all read and write `S`,
so they serialize. A message that commits before the claim is in the chat
when the destroy step runs, and that step deletes it. A claim that commits
first bumps the epoch, and the message write is refused, even if the whole
delete has finished by then. A turn with no new attachment keeps today's two
plain writes: its message names no file, so no clear can leave it pointing at
a deleted object. That message can still land in a chat being cleared, as
today.

**Delete order.** Every entry uses the same steps. When the route's target
has no session, it runs today's `clear_chat` with no claim, because there is
no session to list files from. `FileChatTool(uid, S)` raises `ValueError`
when `S` does not exist, as today, and the route then skips steps 1, 3 and 4.

0. **Retry.** `FileChatTool.retry_pending_cleanup(uid)`, best effort (below).
1. **Claim**, before anything is destroyed. One transaction reads `S` and
   each row it lists. If `S.file_op` exists with a live lease, a second
   delete of the same chat is in flight: the route answers 409
   `chat_delete_in_progress` and writes nothing. Both app callers already
   treat any non-200 as a failed delete (`messages.dart:115-130`,
   `chat_history_state.dart:110-111`). If the lease has expired, the route
   calls `recover_chat_session_op(uid, S)` and claims in a new transaction.
   The claim mints a new `op_id` (uuid4), sets `S.file_epoch += 1`, writes
   `S.file_op = {op_id, record_id: op_id, kind, epoch: S.file_epoch, file_ids: S.file_ids, lease_until}`,
   creates the operation record with `state=claimed` and the claim's
   `file_ids`, and sets
   `cleanup_claims[S] = {epoch, record_id, at: now}` on every listed row. If the
   transaction fails after the SDK's retries, the route answers 500 and
   nothing has been deleted: no message, session, row or object.
2. **Destroy, fenced.** `clear_chat` and `delete_chat_session(cascade_messages=True)`
   take the `op_id`, and each batch runs as a fenced transaction: it queries
   at most 200 of the session's messages, checks the fence, deletes them
   with today's `invalidate_sessions` and `chat_context_generation` writes,
   and extends the lease. The batch that finds fewer than 200 messages,
   none included, is the **completion transaction**. It sets the operation
   record to `completed`, and it also ends the chat's view of its files in
   the same commit:
   - `clear_keep` removes `file_op.file_ids` from `S.file_ids` (the logical
     detach) and sets `file_op.destroyed_at`;
   - `clear_drop` and `delete` delete `S` itself. The implicit branch's
     separate `delete_chat_session` call (`routers/chat.py:356-357`,
     `:1714-1715`) goes, because the completion transaction deletes the
     session.

   When the claim's `file_ids` is empty there is nothing to settle, so the
   completion transaction writes `settled` (with `terminal_at` and
   `expires_at`) instead of `completed`, and a `clear_keep` also removes
   `S.file_op` in it. No row carries a claim that could lead the retry owner
   back to such an operation, so it must not be left open.

   No link can add a file to `S` while `file_op` exists, so the detached list
   is everything `S` lists. The route answers success only after the
   completion transaction commits. From that commit on, `S` lists no cleared
   file, so `search_files_tool` cannot reach one, and the marker any process
   needs to finish the delete is durable in the same write. If a batch fails
   before completion, the route calls `release(S, op_id, record_id)`. Its
   one transaction reads the operation record and `S`, and the answer
   depends only on that record and on whether this worker still holds the
   fence:

   | Record state | Fence (`S.file_op.op_id == op_id`) | `release` does | Route answers |
   | --- | --- | --- | --- |
   | `completed` | held, or `S` gone | settles (step 3) as this operation: the completion committed and its answer was lost | success |
   | `completed` | taken over (`S` exists with another `op_id`) | nothing; the takeover settles it | success |
   | `settled` | any | nothing | success |
   | `claimed` | held | in one transaction, which reads the record, `S` and every listed row before it stages a write, removes `S.file_op`, sets the record to `released` (with `terminal_at` and `expires_at`), and removes each listed row's `cleanup_claims[S]` whose epoch is the operation's | 500, as today |
   | `claimed` or `released`, or no record | lost (taken over, or `S` gone) | nothing | 409 `chat_delete_superseded` |

   A lost fence with an unfinished record means a recovery took the
   operation over and released it, so this request's delete never
   committed and never will: a takeover only releases or settles, it never
   runs a destroy batch. What `S` holds now belongs to whatever request
   claimed after it, so `release` does not read `destroyed_at` or the
   absence of `S` as evidence. Both app callers treat any non-200 as a
   failed delete (`messages.dart:115-130`, `chat_history_state.dart:110-111`),
   so the user sees the failure and the chat list reloads. After a 500,
   messages may be partly gone, because the batches commit one by one, but
   every row, object, link and reference is still there, and `S` still
   lists its files.
3. **Settle.** One transaction per batch. Each batch reads the operation
   record and takes the first `CHAT_FILE_SETTLE_BATCH` (100) ids still in
   its `unsettled_file_ids`, so the record, not the caller, says what is
   left, and two settlers of the same operation conflict on the record and
   never settle one row twice. It requires the record to be `completed`, and
   either `S` gone or `S.file_op.op_id == op_id` with `destroyed_at` set;
   otherwise it raises `StaleChatOperation` and writes nothing. Its read
   phase ("Transaction order") reads the record, `S`, the batch's rows, and
   the session document of every entry other than `S` in those rows'
   `session_refs`, and evaluates each row's **live references** from those
   reads: entries whose session exists and still lists the file. Its write
   phase then, for each row, removes `S` from `session_refs` and removes
   each stale entry, whose session is gone or no longer lists the file, in
   the same write.
   `cleanup_claims[S]` is removed when its epoch is the operation's. A row
   with no live reference and no `cleanup_claims` entry left gets
   `cleanup_pending_at=now`. A row that still has a live reference is left
   for those sessions, and a row that still carries another session's claim
   is left for that delete's settle (or, for a released operation, the
   retry owner's orphan settle), which makes it pending in turn: a row
   that carries a claim is never pending and never deleted, so a concurrent
   delete of `T` cannot remove the row that is `S`'s last pointer. A missing
   row (account deletion) has nothing to settle. The same commit removes the
   batch's ids from `unsettled_file_ids`. **The batch that empties it also
   sets the record to `settled` with `terminal_at` and `expires_at`, and for
   a `clear_keep`, under the fence, removes `S.file_op`**, so the chat
   accepts attachments again. The last row pointers and the terminal state
   therefore commit together: after any settle commit the operation is
   either `settled` or still has a row claim and an open record that lead
   back to it. The record's terminal retention starts only here, when
   nothing is left for it to decide. The route reaches
   settle only after its own completion transaction committed, or after
   `release` found its own record `completed`. If settling fails, including
   with `StaleChatOperation` because a takeover now holds the fence, the
   route logs it, calls
   `record_fallback(component='other', from_mode='chat_file_settle', to_mode='retry_owner', reason='other', outcome='degraded')`
   and still answers success. The clear is complete and durable: the
   messages are gone, `S` lists none of the files, and the record's
   `unsettled_file_ids` tells the retry owner what is left. Until then a
   `clear_keep` chat refuses new attachments, and the first link after the
   lease expires recovers the operation and goes ahead.
4. **Delete objects and rows.** This step works only on rows that step 3 made
   pending. It sends one S3 `DeleteObjects` call per 1,000 keys, each naming
   the attachment key, `video.strip_file_id` and `thumbnail_key`, all under
   `{uid}/`. A key outside `{uid}/` is not sent, and its row stays pending
   with an error log, so a corrupt row cannot delete another user's object.
   A row whose every key came back in `Deleted`, or as `NoSuchKey`, is
   deleted in a transaction that first checks the row still has
   `cleanup_pending_at` and no `cleanup_claims` entry. A row with a key in
   `Errors`, a call that raised, or a row-delete transaction that raised
   keeps its row and its marker for the retry owner. The step catches every
   exception and never raises into the route, because it runs after the
   clear has committed. It logs the count of kept rows.

A row reaches S3 deletion only after a transaction has seen that no session
links it, and from that commit on no link can add one. A file shared with
another chat therefore stays with that chat. A link into another chat that
races the delete either lands before the settle, which then sees the live
reference and keeps the file, or is refused after it. A link into `S`
itself either lands before the claim, which then lists the file, or is
refused by `S.file_op`. A message naming a file either commits before the
claim and is destroyed with the chat, or is refused by the epoch.

**Recovery.** `recover_chat_session_op(uid, S)` takes over an operation whose
worker stopped renewing its lease. One transaction reads `S` and the
operation record `S.file_op.record_id`. It does nothing when there is no
`file_op` or its lease is live, so a running worker keeps its authority
however old its claim is. Otherwise it writes a fresh `op_id` and lease (the
takeover), which fences the old worker out. It keeps `record_id`, so it goes
on with the same operation under the new id, and decides by that record:

- `claimed`: the destroy step never completed (a completed `clear_drop` or
  `delete` has no `S` left to read). Recovery runs `release` under the new
  id, which sets the record to `released`, and the files stay attached to
  `S`. The stalled worker's own `release` then answers 409
  `chat_delete_superseded`;
- `completed`: a `clear_keep` whose messages and logical detach have
  committed. Recovery runs step 3 for the record's `unsettled_file_ids`,
  whose last batch sets the record to `settled` and removes `file_op`, then
  step 4. The stalled worker's own `release` then answers
  success, which is true: its request did complete.
- `released` or `settled`, or no record: an open record is never swept, so
  this means the transaction that wrote the terminal state did not also
  remove `file_op` (a bug or hand-edited data), not an expiry. Recovery
  trusts only `S.file_op` itself, whose fields this operation wrote. It
  first runs the orphan settle below for `(S, file_op.epoch, file_op.file_ids)`,
  which keeps every file `S` still lists (no `destroyed_at`: the files stay
  attached) and releases the ones a committed detach removed, and only then
  removes `file_op`, so a crash between the two leaves `file_op` to find
  again. It logs `chat_op_record_inconsistent` at error level and calls
  `record_fallback(component='other', from_mode='chat_op_record', to_mode='file_op_fields', reason='other', outcome='recovered')`.
  It never leaves `file_op` in place, so the chat always admits attachments
  again.

**Guarded orphan settle.** `settle_orphaned_session_refs(uid, S, epoch, file_ids)`
is step 3 without the record. Its guard is the live-reference rule itself:
each row's transaction reads the row and `S`, removes `cleanup_claims[S]`
when its epoch is `epoch`, and removes `S` from `session_refs` unless `S`
exists and lists the file. A row with no live reference and no claim left is
marked pending and handed to step 4. It is safe without the record because
it removes only references no reader can follow (a missing `S`, or one that
no longer lists the file), and a row that any operation still claims is
never made pending. It never answers a request.

**Retry owner.** `FileChatTool.retry_pending_cleanup(uid, limit=100)`
handles two kinds of row and one kind of record for the uid:

- rows with `cleanup_pending_at`, which go through step 4;
- rows whose `cleanup_claimed_at` is older than
  `CHAT_FILE_CLAIM_STALE_SECONDS` (600 s). The age only selects candidates;
  it decides nothing. For each entry `(S, epoch, record_id)` it reads `S`.
  When `S` is gone, some operation's destroy completed, and the entry's
  `record_id` locates the operation. If that record is `completed`, the
  retry owner settles the whole operation: step 3 for every id in the
  record's `unsettled_file_ids`, whose last batch sets the record to
  `settled`, then step 4 for the rows that made pending, so no other row of
  the same delete waits for its own scan. If the record is terminal or
  missing (a `released` operation whose
  row cleanup failed before a later delete removed `S`, or a terminal record
  past its retention), the row gets the guarded orphan settle for
  `(S, epoch)`. This
  acknowledges no request: it only removes a session that can never return
  from the row's references. When `S.file_op.epoch == epoch`, it calls
  `recover_chat_session_op(uid, S)`, which decides by the lease. When `S`
  has no operation, or one with another epoch, the entry belongs to a
  released operation whose row cleanup failed, and the row gets the guarded
  orphan settle for `(S, epoch)`, which keeps the file while `S` lists it.
  A completed `clear_keep` cannot leave such an entry, because the batch
  that removes its `file_op` is the one that consumes its last row claim.
- open records whose `state` is `claimed` or `completed` and whose `at` is
  older than `CHAT_FILE_CLAIM_STALE_SECONDS`, from the `(state, at)` index.
  This is the path that needs no row pointer. For each record `R` it reads
  `R.session_id`. When `S.file_op.record_id == R`, it calls
  `recover_chat_session_op(uid, S)`, which decides by the lease, so a slow
  live worker keeps its operation. When `S` is gone and `R` is `completed`,
  it resumes step 3 from `R.unsettled_file_ids` (the last batch settles `R`)
  and then step 4. Any other combination (`S` gone with `R` still
  `claimed`, or `S` present without a `file_op` naming `R`) means no worker
  can act on `R` any more: one transaction that re-reads `S` and `R`, and
  finds the same combination with `R` still open (a settle that won the race
  leaves nothing to do), writes `R` terminal (`released` from `claimed`, `settled` from `completed`), then
  the guarded orphan settle runs for `(S, R.epoch, R.unsettled_file_ids)`,
  logged as `chat_op_record_inconsistent` with
  `record_fallback(component='other', from_mode='chat_op_record', to_mode='orphan_settle', reason='other', outcome='recovered')`.
  Writing `R` terminal first is safe there, because the rows' own claims
  still lead the stale-claim scan above to them if the orphan settle stops
  part-way.

Each call also sweeps terminal records: it queries `u/chat_session_ops`
for `expires_at < now` (limit 100) and deletes each in a transaction that
re-reads the record and deletes it only when its state is `released` or
`settled` and `expires_at < now`. Open records have no `expires_at`, so the
query never returns them.

It never selects a row that no claim reached, so another session's
attachments are never touched. Every entry calls it first, best effort: an
error is logged and the route continues. The next chat clear or session
delete therefore finishes earlier failures. A file that is uploaded but never
linked is not listed by any session, so no cleanup reaches it. It stays until
account deletion, as today. Account deletion removes everything left through
the `{uid}/` prefix purge above.

Entry points:

| Entry | Order after the port |
| --- | --- |
| `DELETE /v2/messages`, implicit session (`routers/chat.py:322`) | resolve target → retry → claim (`clear_drop`) → fenced `clear_chat`, whose completion transaction deletes `S` → settle → delete objects and rows → welcome `Message` in a new session (below) |
| `DELETE /v2/messages`, explicit `chat_session_id` | resolve target → retry → claim (`clear_keep`) → fenced `clear_chat`, whose completion transaction removes the ids from `S.file_ids` and sets `destroyed_at` → settle, whose last batch also settles the record and removes `S.file_op` → delete objects and rows → welcome `Message` in `S` (below). `S` is kept. A settle failure still answers success, because the completion transaction already removed the files from the chat |
| `DELETE /v1/messages` (`routers/chat.py:1683`) | as the implicit `DELETE /v2/messages`, welcome included (`routers/chat.py:1717`). It is mounted with the retained `chat` module, so it gets the same claim |
| `DELETE /v2/chat-sessions/{session_id}` (`routers/chat_sessions.py:172-178`) | retry → claim (`delete`) → fenced `delete_chat_session(cascade_messages=True)`, whose completion transaction deletes `S` → settle → delete objects and rows → `{"status": "ok"}`. It deletes no files today. The claim runs while `S` still lists its `file_ids`. It answers a status only: no welcome, no Bedrock call, no write after settle. The app then starts a fresh chat on its own (`chat_history_state.dart:106-118`) |
| A second delete of a chat whose delete is in flight | 409 `chat_delete_in_progress` while the first lease is live; after it expires, recovery, then a new claim |
| A delete whose worker resumes after a takeover | its fenced writes raise `StaleChatOperation`; `release` answers from its own operation record: success when that record is `completed` or `settled`, 409 `chat_delete_superseded` otherwise, whatever `S` now shows |
| Account deletion | the `{uid}/` prefix purge |

**Response: the post-clear welcome `Message`.** Both messages routes answer
with a new AI message, not a status. Their last line is
`initial_message_util(uid, app_id, chat_session_id=...)` (`routers/chat.py:358`,
`:1717`), the same helper as `POST /v2/initial-message`. The app depends on
that body: `clearChatServer` (`messages.dart:115-130`) decodes it with
`ServerMessage.fromGeneratedWireJson` and throws on any non-200, and
`ChatHistoryState.clearChat` (`chat_history_state.dart:304-323`) replaces the
shown list with it only when that succeeds. On a throw it shows the
"Something went wrong" snackbar and keeps the old list on screen. Released
clients decode the same body, so the response shape stays.

The helper does five things after the delete, each with its own dependency:

| Step | Today | After the port |
| --- | --- | --- |
| Session | explicit: `get_chat_session_by_id(uid, S)`, 404 when absent (`utils/chat.py:74-77`). Implicit and v1: `acquire_chat_session(uid, app_id)` (62-67), which finds no session (the delete just removed it) and creates `u/chat_sessions/{S'}` with a uuid4 id | unchanged reads and write on the document store. The welcome of an implicit clear lands in `S'`, which the next legacy `GET /v2/messages` lists |
| History | `get_messages(limit=5)` for the session or app (80-83), a streamed query. After a clear it is empty, except a turn without attachments that landed after the claim | not read after a clear. `initial_message_util` gains `after_clear: bool = False`; the two messages routes pass `True`, and the helper then uses an empty history and composes an initial message. A turn that landed after the claim is still in the chat, and the app's next load shows it. `POST /v2/initial-message` passes nothing and keeps the `limit=5` read |
| App | `get_available_app_by_id(app_id, uid)` (89): Redis `apps:{id}`, then `apps/{id}` | the port skips the call when `app_id` is `None`, so the adapter never sees `document(None)`, which Firestore answers with an auto-id. Apps are cut, so a fresh account's app id is `None` and the plain Omi prompt is used. A session that carries a `plugin_id`, or a released client that sends `app_id`, still reaches the lookup; after a clear a raise there falls back to the plain prompt (below) |
| Generation | `initial_chat_message` (`utils/llm/chat.py:73-95`): `get_prompt_memories` reads the owner's name (`get_user_name`, through the Cognito user lookup adapter, then `users/{uid}`) and up to `PROMPT_MEMORY_LIMIT` items from `u/memory_items`; then `get_llm('chat_responses').invoke(prompt)` inside `track_usage(uid, Features.CHAT)`, which flushes to `u/llm_usage` | `chat_responses` resolves to Bedrock Converse, `au.anthropic.claude-haiku-4-5-20251001-v1:0` (see "LLM"). The post-clear call passes `request_timeout=CHAT_WELCOME_TIMEOUT_SECONDS` (20 s) and `max_retries=0`: one attempt, so a clear never waits the default 2 × 120 s. `initial_chat_message` gains those two optional arguments; `POST /v2/initial-message` keeps the defaults |
| Persistence | `add_message` then `add_message_to_chat_session` (114-115), two writes | after a clear, `chat_db.add_welcome_message(uid, session_id, message)`: one transaction that reads the session and, while it exists, creates the message and appends its id to `message_ids`. It returns `False` and writes nothing when the session is gone. The welcome names no file, so it takes no file fence. The mentor side effect of `add_message` (`database/chat.py:161`) runs only for a human message, so the welcome never reaches it. `POST /v2/initial-message` keeps the two writes |

The welcome runs after settle and object deletion, so no lease is held while
Bedrock answers, and its latency cannot expire a lease or hand the operation
to a takeover.

**Decision: once the clear has committed, the route always answers 200 with
a decodable `Message`.** The clear is the user's request, and it is done. A
non-200 from here would leave the old list on screen over an empty history.
The helper therefore catches each failure and degrades, with one
`record_fallback` per degraded welcome. With `after_clear=True` the whole
helper body also runs inside one `except Exception`, so a dependency this
table does not name (a store read, the app lookup, building the `Message`)
still ends in the last row rather than a 500. With `after_clear=False`
nothing is caught, and `POST /v2/initial-message`, which passes no session
id, keeps today's 500 answers:

| Failure after the committed clear | Answer | `record_fallback` |
| --- | --- | --- |
| Name or memory read, or the Bedrock call, raises or times out (`ReadTimeoutError`, `ThrottlingException`, any `ClientError`), or the usage flush raises | `text = CHAT_WELCOME_FALLBACK_TEXT` ("Chat cleared. What's on your mind?"), persisted as usual | `component='other', from_mode='chat_responses', to_mode='static_welcome'`, `reason` `timeout`, `provider_rate_limited` or `other`, `outcome='degraded'` |
| App lookup raises (Redis or the `apps/{id}` read) | the plain Omi prompt, as for a `None` app id, then generation as usual | `from_mode='chat_welcome_app', to_mode='omi_prompt'`, `reason='other'`, `outcome='degraded'` |
| Explicit: `S` is gone when the helper reads it or when the welcome commits (a `DELETE /v2/chat-sessions/{S}` ran after this clear settled) | the static text, not persisted, `chat_session_id: null`; no Bedrock call when `S` was already gone | `from_mode='chat_welcome_persist', to_mode='unpersisted'`, `reason='other'`, `outcome='degraded'` |
| Explicit: `get_chat_session_by_id` raises (the `session_ref.get()` read, `database/chat.py:878-889`) | the same unpersisted static message; no Bedrock call | the same |
| Implicit or v1: `acquire_chat_session` raises (its `get_chat_session` query or its `add_chat_session` write) | the same unpersisted static message, `chat_session_id: null` | the same |
| `add_welcome_message` raises | the built message, generated or static, not persisted | the same |
| Anything else the helper raises after a clear | the same unpersisted static message | the same, with `to_mode='unpersisted_catch_all'` and an error log naming the step |

`id` is always a fresh uuid4 and `created_at` the current time, so every row
decodes. Every step between the completion commit and the helper is also
covered: a settle failure answers success (step 3), and step 4 catches
everything. The one non-200 left after a commit that may have happened is a
`release` that itself raises once its completion answer was lost: the route
then cannot tell whether its clear committed, so it answers 500 as today.
The user's retry converges: after an implicit clear there is no `S` and
the retry clears an empty chat with a 200 welcome, and after an explicit
one it answers 409 until the lease passes, then recovers, settles and
answers 200. A failure before the completion transaction (the 500 and 409 rows
above) answers as listed there and never calls the helper, so a request
that deleted nothing never reaches Bedrock.

**Client: keep the legacy cache in step.** The legacy loader shows
`cachedMessages` whenever the implicit thread's server list is empty
(`chat_history_state.dart:278-283`), and `clearChat` never rewrites that
cache. An unpersisted welcome would therefore bring the pre-clear history
back on the next load. The port's Flutter change: after a successful
`clearChatServer` with no `chatSessionId` and an empty app id, `clearChat`
sets `SharedPreferencesUtil().cachedMessages = messages`, so the cache holds
only the welcome.

**Rejected: answer 500 when the welcome fails.** The messages, the
session's file list and the file cleanup have already committed. The app
would keep showing the deleted history, and a retry would clear an empty
chat and fail the same way while Bedrock is down.
**Rejected: generate the welcome before the delete.** Its prompt would read
the history being deleted, and its write would land in the chat the destroy
batches are emptying.
**Rejected: answer the messages routes with a status, as
`DELETE /v2/chat-sessions` does.** Every shipped client decodes a `Message`
from the body, so the delete would read as failed.

**Rejected: keep the base order, with file cleanup after `clear_chat`.** A
claim failure would answer 500 after the messages were already gone.
**Rejected: detach the files in a step after the clear.** If that step
failed, the clear would answer success while `S` still listed the files and
`search_files_tool` could read them, and a later retry could not tell that
clear from one that never finished. Committing the detach and the marker with
the last message batch leaves no such state.
**Rejected: fence only the link.** A turn that linked before the claim would
still write its message after the clear, naming a file the clear was about
to delete.
**Rejected: write a stale turn's message without its attachment.** The
message would appear in a chat the user had just cleared, referring to an
attachment it no longer has. Refusing it tells the user what happened.
**Rejected: read completion from `S` (a missing `S`, or `destroyed_at`).**
After a takeover `S` may hold a later request's result. A `delete` whose
worker stalled would read a later explicit clear's `destroyed_at`, or a
later delete's missing `S`, and answer success for a delete that never ran.
The operation record is written only by the operation it names.
**Rejected: expire operation records a fixed time after the claim** (a TTL
from `at`, or a document-store TTL policy on a field set at claim). Request
lifetime bounds only the response, not the cleanup. A clear whose worker
dies after its completion transaction leaves `S.file_op` and the row claims
in place until a link, a delete or the next retry scan recovers it, which
can be days later. If its `completed` record had expired by then, recovery
could neither settle nor release, and the chat would refuse attachments for
ever. Retention therefore starts at the terminal state, and the sweep
checks that state in the transaction that deletes.
**Rejected: write `settled` in its own transaction after the last settle
batch.** For a cascade, `S` is gone and the last batch removes the last
`cleanup_claims[S]`. A crash between the two commits would leave a
`completed` record that no session, row claim or expiry leads back to, and
when the last file is shared with a live chat there is not even a pending
marker. The terminal write rides the batch that consumes the last pointer
instead, and the open-record scan covers any pointer lost some other way.
**Rejected: let a concurrent settle of another chat make a still-claimed
row pending.** Step 4 would then delete a row that carries `S`'s claim,
which may be `S`'s last pointer.
**Rejected: let a second delete overwrite the first claim, and treat an old
claim as abandoned.** The first worker's `release` would then clear the
second's claim, and a slow but live worker would be overtaken while still
deleting. The lease decides takeover, and the fence makes the takeover stick.
**Rejected: block every link to a claimed row.** It adds nothing: the
settle step decides on live references, so a file linked to another chat
during the delete is kept. Blocking would only drop an attachment from a turn
in another chat that could safely keep it. Links are refused only into the
session being deleted, and to a row once it is pending.
**Rejected: keep the session when cleanup partially fails.** The user asked to
delete the chat. A kept session stays in `GET /v2/chat-sessions` and the
history list, and `DELETE /v2/messages` would need a new error the client
does not handle. **Rejected: a separate cleanup queue table.** The rows
already hold the keys and the owner, so a second record would duplicate them
and need its own consistency rule. **Rejected: find references by querying
`chat_sessions` for `file_ids array_contains`.** A query inside the claim
and settle transactions would have to lock every session of the uid. With
`session_refs` the transactions read a few documents by id.

**Rejected: a fresh presigned URL on every projection.** The URL is persisted
in three places the backend does not rewrite on read: the embedded message
copy, the desktop history route that returns it, and the client's
`cachedMessages`. Each would hold an expired URL once its signature lapsed.
`CachedNetworkImage` keys on the URL by default, so a new signature per read
would also defeat the image cache. A URL presigned with the task role's
temporary credentials stops working when those credentials expire, even if
the URL's own expiry is later.

**Tests (implementation card).**

- Backend unit: upload writes `thumbnail_key = {uid}/thumbnails/{file_id}.{ext}`
  and the stable URL, with no ACL or `make_public` call, for all four callers.
  Two channel photos with the same name get distinct keys. A test
  parametrized over JPEG, PNG, GIF (animated and still), WebP and a BMP
  source asserts the key suffix and `ContentType` from the format map. The
  BMP lands as `jpg`. A video poster lands as `jpg`.
- Route: the owner gets 200 with bytes and the stored content type for each
  of the four formats, plus `nosniff`. A key with an unmapped suffix gets 404. Another uid's file
  id, a row without a key, a key outside `{uid}/` and a missing object each get
  404. A request without a token gets 401.
- The embedded `files` copy read back from `u/messages` and through
  `/v2/desktop/messages` fetches successfully. Its URL carries no signature or
  expiry parameter.
- Cleanup deletes the attachment, strip and thumbnail objects, then the rows.
  `DELETE /v2/chat-sessions/{id}` runs cleanup.
- Every delete entry is one parameter of the tests below: implicit
  `DELETE /v2/messages`, explicit `DELETE /v2/messages?chat_session_id=S`,
  `DELETE /v1/messages` and `DELETE /v2/chat-sessions/{S}`. Each test that
  races two writers holds one of them at a latch in the test's transaction
  wrapper, between its reads and its commit, and releases it at a named point
  of the other. Every such test ends with the same two checks over real
  results, not session fields: every message `GET /v2/messages` returns for
  any surviving session names only rows that exist without
  `cleanup_pending_at`, and no key in any recorded `DeleteObjects` call
  belongs to a row that a surviving message names or a live session lists.
- Failed claim, per entry: the claim transaction raises `Aborted` after its
  retries. The route answers 500. Spies on the destroy batches were never
  called. Messages, session, rows (with no `cleanup_claims` entry), objects,
  `file_epoch` and the absence of `file_op` all remain.
- Failed destroy, per entry: the second destroy batch raises. The route
  answers 500. `S.file_op` and `cleanup_claims[S]` are gone, the rows still
  sit in `S.file_ids` and carry `S` in `session_refs`, `search_files_tool`
  run in `S` (explicit entry) still finds `f`, and no `DeleteObjects` call
  was made. A variant makes the completion transaction raise after it
  committed: `release` finds its own record `completed`, settles, and the
  route answers success.
- Explicit clear racing a send, with a file `f` the turn attaches to `S`:
  1. The turn's link commits, then the turn is held before
     `add_turn_message`. The clear runs to the end: claim, destroy, settle,
     delete objects. The turn resumes and `add_turn_message` raises
     `StaleChatEpoch`. The stream carries the `chat_cleared` shape, no agent
     call was made, `u/messages` holds no document naming `f`, and
     `GET /v2/messages?chat_session_id=S` returns only the clear's welcome
     message.
     `DeleteObjects` named `f`'s keys exactly once.
  2. Same, but the turn resumes while the clear is held after its claim. The
     message write is refused the same way, and the clear then finishes.
  3. The message write commits before the claim. The clear's destroy deletes
     that message, `f` is deleted, and no surviving message names `f`.
  4. The turn's link is held while the clear claims. The link then returns
     `linked=[]`, the turn's `message.files_id` is empty, the message names
     no file, and `f`'s row is untouched with `session_refs == []`.
  The same four cases run for the implicit entry and
  `DELETE /v2/chat-sessions`, where `S` is gone at the end and the refused
  message is not written as an orphan either.
- Same-session delete racing delete, per entry pair:
  1. A second delete of `S` arrives while the first's lease is live. It
     answers 409 and writes nothing: the first's `op_id`, epoch and row
     claims are unchanged, and the first then completes normally.
  2. The first worker is held inside its destroy step and the clock moves
     past `CHAT_FILE_OP_LEASE_SECONDS`. A second delete recovers (release,
     because nothing completed), claims with a new epoch and completes. The
     first worker resumes: its next destroy batch raises
     `StaleChatOperation`, its `release` finds its own record `released`
     and the fence lost, writes nothing and answers 409
     `chat_delete_superseded`, and it never reaches settle. The second's
     row claims are never removed, and each object was named in exactly one
     `DeleteObjects` call.
  3. The first worker is held with a claim older than
     `CHAT_FILE_CLAIM_STALE_SECONDS`, but renewing its lease between
     batches. `retry_pending_cleanup` selects its rows, `recover_chat_session_op`
     finds the lease live and does nothing, and the first worker completes.
  4. **Mixed kinds, latched between the successor's completion and its
     settle.** Pairs: `DELETE /v2/chat-sessions/{S}` (`delete`) stalled
     behind an explicit `DELETE /v2/messages?chat_session_id=S`
     (`clear_keep`) successor, and the reverse, an explicit clear stalled
     behind a `DELETE /v2/chat-sessions/{S}` successor. `S` lists `f`
     (only in `S`) and `g` (also in `T`). The first request is held after
     its claim, the clock passes the lease, and the successor recovers it
     (its record becomes `released`), claims with epoch 2 and runs its
     completion transaction. The successor is then held at a latch before
     its first settle batch, and the first request resumes. Its destroy
     batch raises `StaleChatOperation`. Its `release` reads its own record
     (`released`) and answers 409 `chat_delete_superseded`, although the
     successor's `destroyed_at` is set (delete behind a clear) or `S` is
     gone (clear behind a delete). Checked at that point, before the
     successor resumes: the first request's HTTP status is 409;
     `cleanup_claims[S]` on `f` and `g` is the successor's epoch-2 entry,
     unchanged; for the clear successor `S` exists, its `file_op.op_id`
     and `record_id` are the successor's and `destroyed_at` is set, and for
     the delete successor `S` is gone; the first request's record is still
     `released`; and no `DeleteObjects` call has been made. The successor
     then resumes, settles, deletes `f`'s objects in one call, keeps `g`,
     and answers 200.
  5. **Own completion, answer lost, then takeover.** An explicit clear's
     completion transaction commits and then raises in the worker, which
     is held past the lease. `retry_pending_cleanup` recovers it (record
     `completed`), settles it and sets the record to `settled`. The worker
     resumes, its `release` finds its own record `settled` and answers 200,
     and `f`'s keys appear in exactly one `DeleteObjects` call. The same
     with a cascade entry and no takeover: `S` is gone, `release` finds its
     own record `completed`, settles, and answers 200.
- Shared file, per entry: two turns link file `f`, one into `S` and one into
  `T`. Deleting `S` leaves `f`'s row and objects, with
  `session_refs == ['T']`, no claim and no pending marker, and an answer in
  `T` still reads `f`. The explicit entry also leaves `S` without `f` in its
  `file_ids`. Deleting `T` afterwards deletes `f`'s objects and row.
- Link racing cleanup in another chat, per entry:
  1. The link into `T` commits between the claim and the settle. The settle
     sees `T` as a live reference, `f` survives with `session_refs == ['T']`,
     and no `DeleteObjects` names `f`'s keys.
  2. The link runs after the settle made `f` pending. It returns without
     `f`, the turn's `message.files` and `T.file_ids` lack `f`, and `f` is
     deleted.
  3. The link and the settle both read `f` before either commits. One of
     them conflicts and retries, and the two end checks hold whichever order
     results.
- Failure between the clear and settling, explicit entry, with `f` only in
  `S` and `g` in both `S` and `T`: the completion transaction commits, then
  the settle raises. The route answers success and `record_fallback` fires.
  At once, `search_files_tool` run in `S` answers that the chat has no files
  and reads neither `f` nor `g`, `GET /v2/messages?chat_session_id=S`
  returns only the welcome message the clear answered with, and a link into
  `S` before the lease expires returns `linked=[]`. The test then simulates
  a restart: a fresh process with empty caches and the clock 72 hours on,
  three times `CHAT_SESSION_OP_RESPONSE_RETENTION_SECONDS`. It first runs
  the record sweep alone and asserts that the record is still there,
  `completed`, with no `expires_at`. Two triggers are each one variant:
  1. the next `retry_pending_cleanup` (a clear of another chat) recovers the
     operation and settles it;
  2. no retry scan runs, and the first attachment link into `S` finds the
     expired lease, recovers and settles, and then links its own file.
  Either way: `f`'s objects and row are deleted, `g`'s are kept with
  `session_refs == ['T']` and no `cleanup_claims[S]`, `search_files_tool` in
  `T` still reads `g`, `S.file_op` is gone, a new link into `S` (variant 1)
  or the triggering link (variant 2) returns its file in `linked`, and the
  record is `settled` with `expires_at` 24 hours after the settle. A sweep
  25 hours later deletes the record, and one 23 hours later does not.
- Failure between destroy and settling, cascade entries, with `f` only in
  `S` and `g` also in `T`: the settle raises after `S` is gone. The route
  answers success. After a restart with the clock 72 hours on, the sweep
  leaves the `completed` record in place. The next `retry_pending_cleanup`
  selects `f`'s or `g`'s stale claim, finds `S` gone, reads the record
  through the entry's `record_id`, and settles every id in the record's
  `file_ids` in that one call: `f` is deleted, `g` is kept with
  `session_refs == ['T']`, neither row keeps `cleanup_claims[S]`, the record
  is `settled`, and a new attachment in `T` links. A variant deletes the
  record by hand before the scan: the rows get the guarded orphan settle
  and end the same way, and no request is answered.
- **Crash at each settle boundary**, every entry, with
  `CHAT_FILE_SETTLE_BATCH=1`, `f` only in `S` and `g` also in a live `T`.
  The test wrapper kills the worker right after a named settle commit and
  restarts with the clock 72 hours on:
  1. After the last batch commits (its last id `g`, the shared file, so no
     pending marker is written). Before any restart work the record is
     already `settled` with `expires_at`, no row carries `cleanup_claims[S]`,
     and for `clear_keep` `S.file_op` is gone in the same commit. The next
     `retry_pending_cleanup` deletes `f`'s objects and row from its pending
     marker, keeps `g` with `session_refs == ['T']`, and `search_files_tool`
     in `T` still reads `g`; the explicit chat admits a new attachment at
     once, and a sweep 25 hours after the settle deletes the record.
  2. The same with the batch order reversed, so `f` is last and `g` was
     settled first: the same end state.
  3. After the first batch only: the record is `completed` with
     `unsettled_file_ids == ['g']` (or `['f']` reversed), and the remaining
     row still carries `cleanup_claims[S]`. The next `retry_pending_cleanup`
     reaches it through that claim (cascade: `S` gone, record `completed`;
     explicit: the expired lease, recovery) and its one batch settles the
     record. The end state is that of case 1.
  4. After the first batch, with the remaining row's claim also removed by
     hand: only the open-record scan can find the operation, and it
     resumes from `unsettled_file_ids` to the same end state.
  Each case runs both from a later clear's `retry_pending_cleanup` and,
  for the explicit entry, from the first link into `S`. A spy asserts that
  no row was settled twice and no key appears in two `DeleteObjects` calls.
- Concurrent settle of another chat: `S` and `T` share `f`, `S`'s destroy
  has completed and its worker is held before its settle. `T`'s delete runs
  to the end. `T`'s settle finds no live reference but `S`'s claim, so `f`
  stays unpending and its row exists. `S`'s settle then makes it pending and
  step 4 deletes it once; `S`'s record ends `settled`.
- Worker dies after its claim, explicit entry, no completion: the clock
  moves 72 hours on and the sweep runs; the record is still `claimed`. The
  next attachment link into `S` recovers: the record becomes `released`,
  `S.file_ids` still lists `f` and `g`, no `DeleteObjects` call is made,
  `search_files_tool` in `S` still reads `f`, and the link returns its new
  file in `linked`. The same with a zero-file chat, where no row carries a
  claim: only the link or a second delete of `S` can find the operation,
  and either recovers it.
- Zero-file clear: the completion transaction writes `settled` with
  `expires_at`, a `clear_keep` leaves no `S.file_op`, and no record in an
  open state remains.
- Inconsistent record: `S.file_op` exists while its record is `settled`, or
  missing. Recovery runs the orphan settle for `file_op.file_ids`: with
  `destroyed_at` set the detached `f` becomes pending and is deleted and `g`
  stays with `T`; without it every file stays attached to `S` and loses only
  its claim. A crash injected between the orphan settle and the `file_op`
  removal leaves `file_op` for the next recovery, which ends the same way.
  Both remove `file_op`, log `chat_op_record_inconsistent` and call
  `record_fallback`, and the next link into `S` succeeds. A `completed`
  record whose `S` exists without a `file_op` naming it is found by the
  open-record scan, written `settled`, and its rows orphan-settled.
- Sweep guard: an open record given a stray past `expires_at` is returned by
  the sweep's query, and the sweep's transaction re-reads it, finds
  `claimed`, and deletes nothing. A `settled` record with `expires_at` in
  the future is not returned at all.
- Concurrent deletes of `S` and `T` sharing `f`: both claims coexist in
  `cleanup_claims`. Whichever settle runs second makes `f` pending, and the
  row is deleted once.
- Partial failure and retry, per cascade entry: session `S` holds files `f1`
  and `f2`, and the same uid has file `g` in session `T`. A stubbed S3 client
  returns `f1`'s keys in `Deleted` and `f2`'s thumbnail key in `Errors`.
  After the route, `S` and its messages are gone, `f1`'s row is gone, and
  `f2`'s row exists with `cleanup_pending_at` set. `g`'s row and objects are
  untouched and unmarked. The next cascade call on `T` first retries: the stub
  now deletes `f2`'s keys, `f2`'s row is gone, and `g` is handled by `T`'s own
  cleanup.
- Post-clear welcome, per messages entry (implicit `DELETE /v2/messages`,
  explicit `DELETE /v2/messages?chat_session_id=S`, `DELETE /v1/messages`),
  with a fake Bedrock client:
  1. Normal: 200 with a body `ServerMessage.fromGeneratedWireJson` decodes.
     The fake saw exactly one `converse` call for the Haiku profile, with
     `read_timeout=20` and `total_max_attempts=1`. The message is in `S`
     (explicit) or in the new session `S'` (implicit and v1), and
     `GET /v2/messages` for that session returns exactly it.
  2. The fake raises `ThrottlingException`, then, in a second case, a read
     timeout: 200 with `CHAT_WELCOME_FALLBACK_TEXT`, persisted the same way,
     and `record_fallback` with `reason` `provider_rate_limited` and
     `timeout`. Every delete assertion of the matching normal case holds.
  3. `add_welcome_message` raises: 200 with the generated text, no
     `u/messages` document for its id, `record_fallback` with
     `to_mode='unpersisted'`.
  4. Explicit only: a latch holds the helper after settle, and
     `DELETE /v2/chat-sessions/{S}` runs to the end. The clear answers 200
     with the static text and `chat_session_id: null`, the fake saw no
     call, and no `u/messages` document exists for its id.
  5. Implicit only: `acquire_chat_session` raises: the same unpersisted
     answer.
  6. A claim that fails (500), a live lease (409) and a superseded worker
     (409): the fake saw no call and no message was written.
  7. A settle failure: 200 with a welcome, as in case 1.
  8. Store faults after the clear commits, one parameter each, for every
     entry it can reach: the explicit `get_chat_session_by_id` read raises
     (explicit), `acquire_chat_session`'s query or write raises (implicit,
     v1), the app lookup raises with a session `plugin_id` set (all three),
     the name read or the memory read raises (all three), `track_usage`'s
     flush raises (all three), a step 4 row-delete transaction raises (all
     three), and an unnamed `RuntimeError` injected into building the
     `Message` (all three). Each answers 200 with a body
     `ServerMessage.fromGeneratedWireJson` decodes, with the generated or
     static text the table names and exactly one `record_fallback` of the
     table's `to_mode`, and every delete assertion of the matching normal
     case holds.
  9. No history read after a clear: a spy on `get_messages` sees no call
     from any of the three entries, and a turn without attachments that
     landed after the claim is still returned by the next `GET /v2/messages`.
- `POST /v2/initial-message` keeps its contract: with the same faults
  injected, a raising store read, write or Bedrock call still answers 500
  with no `record_fallback`, the
  history spy sees one `limit=5` read, and the Bedrock call uses the
  default timeout and retries.
- `DELETE /v2/chat-sessions/{S}`: the body is exactly `{"status": "ok"}`, the
  fake Bedrock client saw no call, and no message or session was created,
  also when the settle raises.
- Flutter unit (`test/providers/`): `clearChat` on the implicit thread with
  a 200 welcome sets `cachedMessages` to that one message, and a following
  legacy load that returns `[]` shows the welcome, not the pre-clear
  history. A non-200 keeps the old list and the cache, and shows the
  snackbar.
- A row whose key is outside `{uid}/` stays pending and sends no
  `DeleteObjects` entry for that key. A row with `cleanup_pending_at` set
  refuses a new link, and its thumbnail route answers 404.
- Against the deployed bucket, an anonymous GET of the object's S3 URL returns
  403 and the stable route returns 401.
- Flutter widget test (`test/pages/chat/`): an API-origin URL gets the
  `Authorization` header and the `chat-thumb:<id>` cache key. A foreign-origin
  URL gets no header. A 401 re-resolves the header once and then falls back.

### Valkey: TLS on every client

`omi-valkey` has in-transit encryption `required` and an AUTH token.
ElastiCache allows AUTH only with in-transit encryption on, so a plaintext
client gets no connection. Production code builds Redis clients in several
places, and most of them never call `redis_connection_kwargs`. Adding `ssl`
to that helper alone would leave the bypass constructors failing on every
call. Each one catches the error and degrades quietly, so the loss would show
up only as wrong routing, admission or cache behaviour.

**Constructor census.** Every `Redis(` constructor outside `tests/` and
`testing/` (grep for `Redis(`, `StrictRedis(`, `from_url(`,
`ConnectionPool(`, `RedisCluster(`, `Sentinel(`, plus the aliased imports
`aioredis` and `from redis.asyncio import Redis`):

| Constructor | Kind | Reached in the MVP | Without TLS against `omi-valkey` |
| --- | --- | --- | --- |
| `database/redis_db.py:26` `r` | sync, through `redis_connection_kwargs` | yes: rate limits, auth fences, signed-URL cache, `/ready` | every call fails. `/ready` reports 503 |
| `database/redis_db.py:713` `get_async_redis_client` | async, through `redis_connection_kwargs` | yes: listen registry (`routers/listen/registry.py:56`) | listen bookkeeping fails |
| `database/redis_connection.py:20` `create_bounded_redis_client` | sync, through `redis_connection_kwargs` | yes: 22 call sites, among them `omi_flags`, `action_item_versions`, `rollout_membership_cache`, `fleet_telemetry` and `final_pass_sync` | each caller's fallback |
| `utils/stt/live_health.py:237` `_redis` | async, direct | yes: `main.py:242` starts `refresh_forever` on every boot; `live_chain.py`, `live_session.py` and `streaming.py` read it | the fleet snapshot never refreshes. `has_fresh_fleet_snapshot` stays false and each task routes on its own local scores |
| `utils/translation_core/cache.py:244` `_create_redis_client` | sync, direct | yes: every `/v4/listen` session builds a `TranslationService` (`routers/listen/transcripts.py:184`), which uses `get_default_translation_store` (`utils/translation.py:72`) when a translation language is set | `RedisError` is caught (78, 115, 125, 138), so every translation misses the cache and calls the LLM again |
| `utils/stt/demand_presence.py:91` | async, direct | conditional: demand routing (`routers/listen/demand_routing.py:134`) when the managed chain and session recovery are on | presence reports `unavailable` and keeps visible admission |
| `utils/stt/paid_admission.py:71` | async, direct | conditional: `STT_PAID_SPILLOVER_BUDGET_ENABLED` (default `false`, line 39) | every promotion is denied as `unavailable` |
| `utils/llm/vertex_reservation_state.py:75` | async, direct | no: Vertex reservations (desktop proxy, dream capacity, LLM gateway) | n/a in the MVP |
| `database/proactivity_redis.py:14` `_client` | sync, direct, own endpoint | no: only when `PROACTIVITY_REDIS_HOST` is set. Otherwise it returns `redis_db.r` | n/a in the MVP |
| `scripts/stt/reset_fleet_provider.py:39`, `scripts/reset_live_stt_cost_gate.py:23` | operator scripts, direct | run by hand against the serving environment | the script cannot connect |
| `scripts/redis/census.py:56` | operator script, `redis-cli` subprocess | run by hand | needs `--tls` |

**Seam.** `database/redis_connection.py` gains one function and one setting:

- `REDIS_DB_TLS=true` in the task environment. Unset or `false` keeps
  today's plaintext behaviour, so upstream and local stacks do not change.
- `redis_tls_kwargs() -> dict` returns `{}` when the switch is off. When it
  is on, it returns `ssl=True`, `ssl_cert_reqs='required'`,
  `ssl_check_hostname=True` and `ssl_ca_certs=certifi.where()`. The keys are
  the same for `redis.Redis` and `redis.asyncio.Redis` in redis 5.0.8.
- `redis_connection_kwargs` merges `redis_tls_kwargs()`, so `r`,
  `get_async_redis_client` and `create_bounded_redis_client` pick it up.

The explicit `ssl_check_hostname=True` is required. redis 5.0.8 defaults it
to `False` in both the sync `SSLConnection` and the async `RedisSSLContext`.
That default would encrypt the connection without checking that the
certificate names the endpoint. The endpoint's certificate is issued for
`*.cache.amazonaws.com`, so `REDIS_DB_HOST` must be the primary endpoint DNS
name, not an IP. `certifi==2026.10.18` is already pinned in
`backend/requirements.txt:23` but not in `pusher/requirements.txt`. The pusher
image copies `database/` (`pusher/Dockerfile:47`) and pins `redis==5.0.8`, so
`certifi` goes into both files (see "Python dependency closure").

Each direct constructor in the census keeps its own timeouts, retry and
`decode_responses` settings and adds the shared connection fields:

- `live_health.py:237`, `demand_presence.py:91`, `paid_admission.py:71` and
  `translation_core/cache.py:244` build from `redis_connection_kwargs()` and
  then override their timeouts. Their host, port and password reads move into
  the helper. These three async modules default the host to `localhost` when
  `REDIS_DB_HOST` is unset, so the helper keeps that fallback for them through
  a `default_host` argument.
- `vertex_reservation_state.py:75` adds `**redis_tls_kwargs()`. It stays off
  the MVP path, but it reads the same `REDIS_DB_*` endpoint, so it must not
  break when a later card enables it.
- `proactivity_redis.py:14` is the one intentionally distinct endpoint. It
  keeps `PROACTIVITY_REDIS_HOST`/`_PORT`/`_PASSWORD` and gains its own
  `PROACTIVITY_REDIS_TLS` switch, read through the same helper with a prefix
  argument. It does not inherit `REDIS_DB_TLS`, because its endpoint may be a
  different service.
- The two Python scripts add `**redis_tls_kwargs()`. `scripts/redis/census.py`
  passes `--tls` to `redis-cli` when `REDIS_DB_TLS` is true.

**Guard.** A unit test scans `backend/` outside `tests/` and `testing/` for the
constructor patterns above and fails on any match outside an allowlist of the
named call sites, each of which must reference `redis_tls_kwargs` or
`redis_connection_kwargs`. A new direct constructor therefore fails CI
instead of silently connecting in plaintext.

**Tests (implementation card).**

- Unit: with `REDIS_DB_TLS=true`, each named constructor (sync `r`, async
  `get_async_redis_client`, `create_bounded_redis_client`, `live_health`,
  `demand_presence`, `paid_admission`, `translation_core.cache`,
  `vertex_reservation_state`) builds a client whose connection pool uses
  `SSLConnection` (sync) or carries an `ssl_context` with
  `check_hostname=True` and `verify_mode=CERT_REQUIRED` (async). With the
  switch unset, each builds a plaintext pool, as today.
- Unit: `PROACTIVITY_REDIS_HOST` set with `REDIS_DB_TLS=true` and
  `PROACTIVITY_REDIS_TLS` unset builds a plaintext client to the proactivity
  host. The two endpoints stay separate.
- Integration: a local TLS Valkey container (`--tls-port`, a test CA,
  `--requirepass`) accepts each constructor with the test CA, and refuses a
  client built with the switch off. A certificate whose name does not match
  the host is refused.
- Deploy check: after the first boot, `/ready` returns 200,
  `live_stt_health.has_fresh_fleet_snapshot()` becomes true within one
  refresh period, and a repeated translation of the same segment reads the
  cache.

**Postgres, same rule.** The two Postgres constructors take a full DSN when
one is set: `database/jobstore/connection.py:46` `dial` (`psycopg.connect(dsn)`)
and `database/cells/serving.py:22` (`CELLS_PG_DSN`). Only the GCP
`iam_connector` (65) sets `sslmode`. The DSN built from the RDS secret for the
adapter, `CELLS_PG_DSN` and `JOBSTORE_PG_*` therefore carries
`sslmode=verify-full` with `sslrootcert` set to the RDS CA bundle baked into
the image, and the cluster parameter group sets `rds.force_ssl=1`. A
plaintext DSN is then refused by the server rather than accepted.

### Hosting

| Resource | Name / value |
| --- | --- |
| VPC | `omi-vpc`, `10.42.0.0/16`, 2 AZs. Avoids the existing `10.0.0.0/16` (x2) and `172.31.0.0/16` |
| Subnets | `omi-public-a/b` (tasks, ALB), `omi-isolated-a/b` (Aurora, Valkey). No NAT gateway |
| VPC endpoint | S3 gateway endpoint on the public route tables |
| ECS cluster | `omi-cluster` (Fargate, x86_64). Existing clusters `pihole-cluster` and `KeycloakStack` are untouched |
| ECS service / task | `omi-backend`. One task with containers `backend` (port 8080) and `pusher` (port 8081). Starting size 2 vCPU and 4-6 GiB (`UNVERIFIED`; measure the image's resident size first). Both images bind 8080 by default, so the `pusher` container definition overrides `command`, as described under "Pusher sidecar" |
| ECR | `omi/backend`, `omi/pusher` |
| ALB | `omi-alb`, internet-facing, HTTPS 443 only, idle timeout 3600 s (the client pings every 20 s; long chat streams need headroom) |
| Target group | `omi-backend-tg`, HTTP 8080, health check `GET /health` (`routers/desktop_core.py:77`) |
| ACM certificate | `omi.home.sauhsoj.wtf`, DNS-validated in zone `Z01865332JZ618N8XF2YM`, ap-southeast-2 |
| Route53 | `omi.home.sauhsoj.wtf` A/AAAA alias to `omi-alb` |
| Security groups | `omi-alb-sg` (443 from anywhere), `omi-task-sg` (8080 from `omi-alb-sg` only; 8081 not exposed), `omi-data-sg` (5432 and 6379 from `omi-task-sg`) |
| Aurora | cluster `omi-aurora`, PostgreSQL 16.3 or later, Serverless v2, min 0.5 ACU / max 4 ACU, one writer, database `omi` |
| Valkey | `omi-valkey`, `cache.t4g.micro`, one node, cluster mode disabled, TLS and AUTH on |
| Secrets Manager | see below |
| SQS | `omi-s3-object-created` (standard, SSE-SQS, 14-day retention, visibility 60 s, redrive to `omi-s3-object-created-dlq` after 5 receives; queue policy admits `s3.amazonaws.com` for the `omi-*` bucket ARNs in account 717494614307 only). Each `omi-*` bucket's notification configuration sends `s3:ObjectCreated:*` to it. `omi-task-role` gets `sqs:ReceiveMessage`, `DeleteMessage` and `GetQueueAttributes` on the queue. CloudWatch alarm `omi-s3-object-created-dlq-visible` on `ApproximateNumberOfMessagesVisible > 0`. Consumed by the late-object reaper ("S3 writes whose outcome is unknown") |
| Logs | CloudWatch log groups `/ecs/omi-backend` and `/ecs/omi-pusher`, 30-day retention. Metric filter and alarm `omi-s3-erased-prefix-sweep-stuck` on `/ecs/omi-backend`: the ledger sweep's tick line with `lag_seconds > 86400` or `failing_rows > 0` ("S3 writes whose outcome is unknown"). Metric filter and alarm `omi-merge-retired-source-tail-stuck` on `/ecs/omi-backend`: any `merge_retired_source_tail_owed` line, which `begin_recovery` logs from a merge job's fifth attempt while a retired source's cleanup is still owed ("Sibling paths that reuse the chain") |
| IaC | a new CDK app under `infrastructure/aws/`. The existing `infrastructure/opentofu` targets GCP only |

Tasks run in public subnets with public IPs so they reach Bedrock, Transcribe,
Cognito and GitHub without NAT. Inbound access is limited by `omi-task-sg`.
EC2 was rejected because it adds patching for no saving at this size. Lambda
cannot hold the `/v4/listen` WebSocket.

**Pusher sidecar.** Platform-key conversation finalization does not run on
pusher in this port. It runs on the backend container's in-process worker (see
"Durable finalization"), because with durable dispatch enabled
`request_finalization` routes platform-key jobs to the worker and skips the
pusher handoff (`utils/conversations/lifecycle.py:1246-1262`). Pusher still
runs, as a sidecar in the same task, for the work `/v4/listen` streams to it
over `/v1/trigger/listen` (`routers/pusher.py:2040`): the private-cloud-sync
audio archive (`upload_audio_chunks_batch`), transcript webhooks, speaker
samples, and BYOK finalization. The backend reaches it at
`HOSTED_PUSHER_API_URL=http://localhost:8081`. Pusher stays off the ALB,
because `/v1/trigger/listen` takes a `uid` query parameter without
authenticating it. A pusher restart can drop live archive frames for the
sessions open at that moment. It cannot strand a conversation, because no
finalization job depends on pusher.

Fargate tasks use `awsvpc` networking, so both containers share one network
namespace and one port space. Both images hard-code `--port 8080` in `CMD`
(`backend/Dockerfile:63`, `backend/pusher/Dockerfile:58`), so pusher cannot
keep its image default. The `pusher` container definition overrides `command`
with the image's arguments, changing only the port:

```json
["uvicorn", "pusher.main:app", "--host", "0.0.0.0", "--port", "8081",
 "--ws-ping-interval", "20", "--ws-ping-timeout", "20", "--loop", "uvloop",
 "--timeout-graceful-shutdown", "90"]
```

Its `portMappings` entry is `containerPort: 8081`, and its container health
check is `curl -fsS http://localhost:8081/health`. The image is unchanged, so
upstream's deployment keeps port 8080. The hosting card adds a synth-time
assertion that the `pusher` command contains `--port 8081` and that
`HOSTED_PUSHER_API_URL` names the same port.

**S3 buckets** (names are `omi-<purpose>-717494614307-apse2`; versioning off,
SSE-S3, public access blocked):

| Env var | Bucket | MVP use |
| --- | --- | --- |
| `BUCKET_PRIVATE_CLOUD_SYNC` | `omi-private-cloud-sync-717494614307-apse2` | live audio archive (private cloud sync defaults on) and the merged playback cache `merged/` (see "Playback audio: inline cold build") |
| `BUCKET_AUDIO_DERIVED` | `omi-audio-derived-717494614307-apse2` | derived audio artifacts |
| `BUCKET_SPEECH_PROFILES` | `omi-speech-profiles-717494614307-apse2` | `GET /v3/speech-profile` existence check |
| `BUCKET_CHAT_FILES` | `omi-chat-files-717494614307-apse2` | chat attachments, filmstrips and thumbnails, all under `{uid}/` and served only through owner-checked routes (see "Private chat thumbnails") |
| `BUCKET_POSTPROCESSING` | `omi-postprocessing-717494614307-apse2` | reprocess inputs |

Other `BUCKET_*` variables (`BUCKET_BATCH_PIPELINE`, `BUCKET_SCREEN_FRAMES`,
`BUCKET_FRAME_REQUESTS`, `BUCKET_FRAME_REQUESTS_TEMPORARY`,
`BUCKET_TEMPORAL_SYNC_LOCAL`, `BUCKET_MEMORIES_RECORDINGS`,
`BUCKET_DESKTOP_UPDATES`, `BUCKET_PLUGINS_LOGOS`, `BUCKET_APP_THUMBNAILS`) stay
unset for MVP. Leaving a bucket unset does not remove its routes. Every route
that reads one of these buckets is also removed by a cut switch: `screen_frames`
for screenshots, `frame_requests` for photo images, and `apps` for thumbnails
and logos. `BUCKET_CANONICAL_AUDIO` also stays unset, for a different reason:
no MVP path writes it, and its erasure guard is ported but not exercised (see
"Canonical audio: unset for MVP, guard ported").

**Lifecycle rules.** These carry the ceilings in
`deploy/storage-lifecycle/retention_contract.json`. Without them, S3 keeps the
objects forever, because the `expires_at` metadata only stops the code from
serving an object.

| Bucket | Rule |
| --- | --- |
| `omi-private-cloud-sync-…` | `merged/` expire after 3 days, `playback/` after 30 days |
| `omi-audio-derived-…` | `merged/` expire after 3 days, `playback/` after 30 days |
| every `omi-*` bucket | `AbortIncompleteMultipartUpload` after 1 day. This is a cost backstop for uploads made outside the adapter, not an erasure step (see "Single-request writes, no multipart") |

GCS resumable, streamed and composed uploads do not become S3 multipart
uploads. Every retained write is one PutObject or one CopyObject. The write
surface, the GCS generation and metageneration preconditions, listing metadata
and bucket posture checks are mapped in "Object storage: S3 identity, fences
and erasure guards".

**No public object URLs.** Every bucket blocks public access, so no storage
helper may return an object's bare URL to a client. `blob.public_url`,
`_blob_public_url` (`storage.py:149`) and `make_public` have no S3 meaning in
the new client: `public_url` raises and `make_public` is not implemented, so
a caller that still relies on them fails in tests instead of returning a
403 URL. On the MVP path the only such caller is the chat thumbnail, replaced
above. `upload_profile_audio` (309) also returns a public URL, but its route
`POST /v3/upload-audio` is cut. The others write buckets that stay unset.

**Presigned URLs.** GCS signed URLs become S3 presigned GET URLs. Two
details differ:

- A presigned URL signed with temporary credentials stops working when those
  credentials expire, whatever its own expiry says. The ECS task role's
  credentials rotate, so `_get_signed_url` (`storage.py:2284`) presigns with
  the task role and caps each URL's lifetime at the minimum of the requested
  minutes and the remaining credential lifetime minus 5 minutes.
- `_get_signed_url` caches each URL in Redis for its full lifetime (2296,
  `redis_db.cache_signed_url`). The cache TTL becomes that capped lifetime
  minus 60 s, so a cached URL is never handed out in its last minute. The
  same applies to the screen-frame path (2420-2427), which is cut.

The MVP routes that return presigned URLs are `GET /v1/users/people`,
`GET /v1/users/people/{person_id}` (speech samples, 60 minutes) and
`GET /v1/sync/audio/{conversation_id}/urls` (playback, 60 minutes). The
playback URLs are fetched on each play and not stored. The people list is
stored in `cachedPeople` (`backend/preferences.dart:1429-1437`), but its
sample URLs are played only from `pages/settings/person_detail_page.dart:137`,
which is outside the MVP, and `PeopleProvider.setPeople` (74-92) replaces the
cache with a fresh fetch on every load. The people settings card that brings
that page back must refresh before playing, or re-fetch on a 403. A unit test
presigns with credentials that expire in 10 minutes and asserts the URL and
its cache TTL both end before then.

**Secrets Manager entries** (prefix `omi/`):

| Secret | Consumer |
| --- | --- |
| `omi/encryption-secret` | `ENCRYPTION_SECRET` (per-uid HKDF key) |
| `omi/memory-v3-cursor-secret` | `MEMORY_V3_CURSOR_SECRET`, required by `utils/memory/universal_list_cursor.py` |
| `omi/sync-content-id-secret` | `SYNC_CONTENT_ID_SECRET` |
| `omi/valkey-auth` | `REDIS_DB_PASSWORD` (the AUTH token, sent as user `default`) |
| RDS-managed master secret for `omi-aurora` | Postgres DSN for the adapter, `CELLS_PG_DSN`, `JOBSTORE_PG_*`, each with `sslmode=verify-full` |
| `omi/github-token` (optional) | `GITHUB_TOKEN` for firmware release reads |

### Object storage: S3 identity, fences and erasure guards

The retained storage code relies on five GCS facts that S3 does not provide:
resumable and composed uploads that end in one object write, server-checked
generation and metageneration, metadata in listings, a module-name test for a
real bucket, and the posture checks on the canonical bucket. Each of them sits
on a write-fence or erasure path that the MVP keeps.

#### Single-request writes, no multipart

**Decision.** The `S3StorageClient` makes every object write a single request:
one PutObject for new bytes and one CopyObject for a copy or a metadata patch.
It has no multipart path. S3 sets an object's user metadata at
`CreateMultipartUpload`, holds the parts outside any object listing, and makes
the bytes visible at `CompleteMultipartUpload`. That is a three-stage writer,
and neither the identity minting nor the per-object lock below could cover it
without an upload-ID lifecycle of its own. The MVP does not need multipart: a
single PutObject or CopyObject carries up to 5 GiB, and the largest retained
object is a merged playback WAV, about 115 MB per hour of 16 kHz mono PCM.

The GCS write calls map as follows. The table covers every write call the
retained code makes on a storage blob or bucket:

| GCS call | Retained callers | S3 adapter |
| --- | --- | --- |
| `upload_from_string` | audio chunks (`storage.py:803`, 816), the merged playback WAV (1731), speaker and owner prompt embedding caches (1820, 1848, 1867), merge-failure markers (1927, 2089), archive captures (`archive_capture_bytes`, 2543) | One PutObject with `Content-Length` and the adapter-computed `ChecksumCRC32C` (see "Checksums" below), conditioned by "Destination state" below |
| `upload_from_filename` | `upload_multi_chat_files` (2363), `upload_postprocessing_audio` (483). The other file uploads in `storage.py` write buckets that stay unset | The file is read from disk and sent as one PutObject |
| `upload_from_file` | `cap_hold.upload_held_audio` (`utils/sync/cap_hold.py:121`), reachable only with STT cap dispatch, which stays off | The stream is read to its end and sent as one PutObject. `chunk_size` is ignored |
| `blob.open('wb')` | `upload_audio_chunks_batch` (`storage.py:1100-1107`) | A writer that spools into a `SpooledTemporaryFile` (8 MiB in memory, then a temporary file), feeds every written chunk to a `google_crc32c.Checksum`, and sends one PutObject on `close()`, under the same destination rules as `upload_from_string` (create-only when a span sets `if_generation_match=0`, create-or-replace otherwise). An exception inside the `with` block discards the spool and sends nothing, as an unfinished GCS resumable upload leaves no object |
| `copy_blob` | merge audio copy (`merge_conversations.py:778-782`: unconditional for a merge, `if_generation_match` 0 or the listed generation for a sync bridge at 822), frame-request promotion (cut) | One CopyObject with `MetadataDirective=REPLACE` and a fresh destination identity. The source is HEADed first, and a source over 5 GiB raises `ValueError`. Source and destination conditions are set separately (see "Copy to another key") |
| `patch()` | `_backfill_chunk_metadata` (`storage.py:839`), `link_archive_captures` (2642), `audio_packs.link_conversations` (321) | One CopyObject onto the same key (see "Object identity") |
| `compose` | `live_cap_staging.seal` (`utils/sync/live_cap_staging.py:551`), reachable only with STT cap dispatch | Raises `NotImplementedError`. Lifespan startup refuses `STT_CAP_DISPATCH_ENFORCEMENT=true` while the storage client is S3 |
| `create_resumable_upload_session`, `rewrite` | the object lake (`object_lake.py:280`, `BUCKET_OBJECT_LAKE` unset) and a migration script that is not deployed | Raise `NotImplementedError` |

A body over 5 GiB raises `ValueError` before any request is sent. Create-only
semantics carry over unchanged: `if_generation_match=0` on any of these calls
becomes `If-None-Match: *` on the one PutObject, or `IfNoneMatch: *` on the
one CopyObject. Every other caller precondition, and the absence of one, maps
as in "Destination state" below.

The adapter calls boto3 `put_object`, `copy_object`, `get_object`,
`head_object`, `delete_object`, `list_objects_v2`, `list_object_versions`,
the bucket-configuration reads and `generate_presigned_url`. For the purge
drain below it also calls `list_multipart_uploads`, `abort_multipart_upload`
and `list_parts`. It never calls `create_multipart_upload`, `upload_part`,
`upload_part_copy` or `complete_multipart_upload`. It never calls the managed
transfer methods `upload_file`, `upload_fileobj` or `copy`, because
`s3transfer` switches to multipart above 8 MB by default.

Enforcement, because IAM cannot tell a multipart upload from a single PUT
(`CreateMultipartUpload`, `UploadPart` and `CompleteMultipartUpload` all
authorize as `s3:PutObject`):

- A unit test registers a botocore `before-call` handler on
  `s3.CreateMultipartUpload`, `s3.UploadPart`, `s3.UploadPartCopy` and
  `s3.CompleteMultipartUpload` that fails the test. It then drives every
  adapter write method with a 64 MiB body, and each retained caller in the
  table, against moto.
- A static test asserts that `utils/other/s3_storage.py` is the only production
  module that builds an S3 client, and that no production module names one of
  those four operations or a managed transfer method.

Rejected: supporting multipart, with the identity metadata set at
`CreateMultipartUpload`, `CompleteMultipartUpload` sent under the per-object
lock with `If-Match` or `If-None-Match`, and every upload ID drained and
verified before a purge completes. No retained writer needs more than 5 GiB,
and that design adds an upload-ID lifecycle to every write and erasure path.

#### Object identity: generation and metageneration

GCS gives every object write a new `generation` and every metadata change a
new `metageneration`, and checks both in the same request. The retained code
depends on this:

- `audio_packs` reads, rewrites and deletes source, pack and manifest objects
  under `if_generation_match` (`utils/other/audio_packs.py:45-46`, 87-88,
  105-116, 151-228, 268-321).
- `archive_capture_bytes` creates under `if_generation_match=0`, then erases
  the generation it just wrote if a deletion intent arrived during the write
  (`storage.py:2543-2566`).
- `link_archive_captures` (2620-2645) patches `conversation_ids` under
  `if_metageneration_match`. `link_conversations` (`audio_packs.py:315-321`)
  patches capture metadata.
- `delete_owner_bucket_prefix` deletes each listed object under both
  preconditions (`database/account_deletion_operational_holds.py:47-66`).

S3 has no such counters. Its only object precondition is the ETag:
`If-Match` and `If-None-Match` on GetObject, HeadObject, PutObject and
DeleteObject, and `CopySourceIfMatch` plus `IfMatch` on CopyObject (the
`IfMatch` members in the botocore S3 service model). An ETag reflects content,
not metadata ([S3 Object API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Object.html)).
So `If-Match` alone cannot fence a replacement that has the same bytes, such as
a retried upload or a re-archived identical capture. It cannot fence a metadata
patch either, because that patch is an in-place CopyObject that keeps the
ETag. Two concurrent `link_archive_captures` calls would both pass and lose
one conversation link.

The `S3StorageClient` (`utils/other/s3_storage.py`, new) therefore mints and
checks the identity itself:

- **Minting.** Every PutObject, and every CopyObject onto a different key,
  sets `x-amz-meta-omi-generation` to a fresh random positive 63-bit integer
  (`secrets.randbits(63) or 1`), `x-amz-meta-omi-metageneration=1` and
  `x-amz-meta-omi-created` (ISO 8601). A first write, a replacement with the
  same bytes and a copy each get a generation that no earlier object at that
  key had, as GCS gives each a new one. A copy to another key never carries the
  source's `omi-*` values (see "Copy to another key"). A metadata patch is a
  CopyObject onto the same key with `MetadataDirective=REPLACE`, the same
  content type and storage class, the same `omi-generation` and `omi-created`,
  and `omi-metageneration` plus one. Caller metadata keys that start with
  `omi-` are refused. `Blob.generation`, `metageneration`, `time_created` and
  `metadata` come from HeadObject or GetObject response headers.
  `time_created` reads `omi-created`, because S3 `LastModified` resets on
  every copy.
- **Checksums.** The adapter computes the CRC32C itself and never asks
  botocore to. Every PutObject sends `ChecksumCRC32C`, the base64 of the
  big-endian CRC32C of the exact body, computed with `google-crc32c`
  (`google_crc32c.Checksum`, fed while the body is read or spooled). It never
  passes `ChecksumAlgorithm` to PutObject. PutObject's service model names
  `ChecksumAlgorithm` as its `requestAlgorithmMember`, so botocore's
  `resolve_request_checksum_algorithm` (`botocore/httpchecksum.py:327-362`,
  botocore 1.44.15) computes the value itself, and for CRC32C without `awscrt`
  it raises `MissingDependencyException` before any request is sent. A
  supplied `x-amz-checksum-*` header makes that resolver return at once
  (`has_checksum_header`), so no default CRC32 is added either. S3 checks the
  supplied value against the body and answers `BadDigest` on a mismatch; the
  adapter maps that to `ServiceUnavailable`, and the call can be retried from
  the same bytes or spool. CopyObject has no `httpChecksum` trait, so its
  `ChecksumAlgorithm=CRC32C` is only the `x-amz-checksum-algorithm` header,
  and S3 computes the destination's checksum from the source bytes. HeadObject
  and GetObject send `ChecksumMode=ENABLED`. HeadObject has no trait either.
  GetObject lists CRC32C among its response algorithms, and without `awscrt`
  botocore skips validating it and still returns the header, so the adapter
  reads `ChecksumCRC32C` and does not depend on SDK response validation.
  `Blob.crc32c` is that returned value, which is the format GCS uses. The sync
  bridge copy skips a destination whose `crc32c` and size equal the source's
  (`_same_object`, `merge_conversations.py:805-810`, and its `raced` branch at
  823-830). Without the checksum every repeat bridge copy would overwrite an
  identical destination and mint it a new generation. `md5_hash` stays `None`:
  an SSE-KMS ETag is not an MD5, and no retained caller decides on it.
  The dependency closure and the per-image serialization probe are under
  "Python dependency closure".

  Rejected: `boto3[crt]` (that is, `awscrt`) in both image locks so that
  `ChecksumAlgorithm=CRC32C` works on PutObject. It adds a native package to
  both images and to the macOS and Windows locks for one checksum, and once
  installed it changes botocore process-wide: the SigV4 and S3 presign
  signers of every client switch to their CRT versions (`AUTH_TYPE_MAPS`,
  `botocore/auth.py:1216-1219`), which would put the presigned playback and
  chat-file URLs on a different signer from the one the tests ran. `google-crc32c` is already in both locks.
- **Guarded read.** `download_as_bytes(if_generation_match=G)`, or a read of
  `Blob(name, generation=G)`, is one GetObject. The adapter compares the
  response's `omi-generation` with G before it returns the body, and raises
  `PreconditionFailed` on a mismatch. The body and the headers come from one
  response, so the check is exact and needs no lock.
- **Serialization.** Every adapter mutation runs inside a per-key lock:
  every PutObject (create-only included), every CopyObject and every
  DeleteObject, conditional or not. With multipart ruled out, these are the
  only adapter calls that change what a reader of a key sees. The lock is a
  short Aurora transaction: `SET LOCAL lock_timeout = '5s'`, then
  `SELECT pg_advisory_xact_lock(hashtextextended('<bucket>/<key>', 0))`. A
  CopyObject between two keys takes both locks in the same transaction, in
  ascending `<bucket>/<key>` order, so two opposite copies cannot deadlock. A
  lock timeout becomes `ServiceUnavailable`, which callers already retry. The
  transaction commits after the S3 response.

#### Destination state

Inside the lock the adapter sends HeadObject on the destination, except for
a create-only call, and chooses the S3 condition from two facts: the
precondition the caller passed, and whether the key exists. An absent key is
not an error in itself. Whether it is depends on the mode, as on GCS:

| Mode (GCS call) | Retained callers | Key absent (HEAD 404) | Key exists |
| --- | --- | --- | --- |
| Create-or-replace: no precondition | merged playback WAV (`storage.py:1731`, absent on every cold cache), owner and speaker prompt embedding caches (1820, 1848, 1867), merge-failure markers (1927, 2089), the overwrite after a create-only conflict on different bytes (816), chat files (2363), post-processing audio (483), `blob.open('wb')` with no span (1100-1107), the merge copy (`merge_conversations.py:778`) | Create: `If-None-Match: *` (CopyObject `IfNoneMatch: *`) | Replace: `If-Match: <HEAD ETag>` (CopyObject `IfMatch`) |
| Create-only: `if_generation_match=0` | chunk renditions (803), `blob.open('wb')` with a span (1097-1107), archive captures (2543), `audio_packs` packs and markers (105, 136), the bridge copy to an unlisted key (`merge_conversations.py:822`), `playback_cache` (79, 87), `audio_framed_projection` (46) | `If-None-Match: *` with no HEAD | S3 answers 412: `PreconditionFailed` |
| Guarded overwrite: `if_generation_match=G`, G ≠ 0, optionally `if_metageneration_match=M` | `audio_packs` manifest, pack and link rewrites (112, 116, 180, 224, 228, 275, 313), the bridge copy over a listed key (822) | `PreconditionFailed` and no S3 call, because GCS answers 412 for a nonzero generation on a missing object | A counter differs: `PreconditionFailed`. Both equal: `If-Match: <HEAD ETag>` |
| Patch: self-copy, any preconditions | `_backfill_chunk_metadata` (839), `link_archive_captures` (2642), `audio_packs.link_conversations` (321), the hold release (`account_deletion_operational_holds.py:212`) | `NotFound`: there is no object to patch | Compare the given counters, then CopyObject onto the key with `CopySourceIfMatch` and `IfMatch` both set to the HEAD ETag |
| Delete, any preconditions | `delete_owner_bucket_prefix` (60, by `VersionId`), the archive erase (2562), `audio_packs` (184), single-key deletes such as `delete_owner_prompt_embedding_cache` (1870) | `NotFound`, which these callers ignore or expect | Compare the given counters, then DeleteObject with `If-Match: <HEAD ETag>` |

`if_generation_not_match` and `if_metageneration_not_match` raise
`ValueError`. No retained caller passes either.

**Out-of-band changes.** With every adapter mutation of a key serialized, no
adapter write starts between the HEAD and the conditional call. A 412, a 404
at the call, or a 409 `ConditionalRequestConflict` therefore means a lifecycle
expiration, a writer outside the adapter, or an earlier adapter write whose
response was lost and that S3 completed later ("S3 writes whose outcome is
unknown"). The adapter then sends a fresh
HEAD and applies the table again, inside the same lock, at most twice. A
create-or-replace call asked for its bytes to land whatever was there, so it
retries until it lands. Every other mode answers from the table for what the
new HEAD found: for example, a guarded overwrite whose object expired meanwhile
becomes `PreconditionFailed`. A third conflict raises `ServiceUnavailable`.

#### Copy to another key

A GCS `copy_blob` reads the source's live generation, writes the destination
under the destination's own preconditions, and gives the copy a new generation
with the source's metadata. The adapter does the same in one CopyObject:

- **Source.** HEAD the source under its lock. A missing source raises
  `NotFound` before any destination check, as GCS answers 404. A source over
  5 GiB raises `ValueError`. `if_source_generation_match` and
  `if_source_metageneration_match` are compared with the HEAD when given; no
  retained caller passes them. The request sends
  `CopySourceIfMatch: <source HEAD ETag>`, so the bytes copied are the ones
  that HEAD described.
- **Destination.** The destination key follows "Destination state", with
  `IfNoneMatch: *` or `IfMatch: <destination HEAD ETag>`. A merge copies into
  a new conversation's prefix, so its destination is absent and it is a
  create. A repeated bridge copy over an existing identical key is skipped by
  its `crc32c` check before any request is sent.
- **Identity.** `MetadataDirective=REPLACE` with the source's content type and
  caller metadata, the source's `omi-*` keys removed, and a fresh
  `omi-generation`, `omi-metageneration=1` and `omi-created`. The copy and its
  source never share a generation, so a later guarded call on one cannot
  match the other.

A 412 on `CopySourceIfMatch` means the source changed out of band. It is
retried with a new source HEAD under "Out-of-band changes".

- **Merge job fence.** A merge copy carries its job's authority:
  `_copy_audio_chunks_for_merge` passes `fence=MergeWriteFence(job_id, lease_epoch)`
  through `_copy_chunk_with_backoff` and `_copy_bridge_chunk` to the
  adapter's `copy_blob`. Inside the per-key lock transaction, after the
  advisory locks and before any S3 request, the adapter reads the job
  document with `SELECT data FROM documents WHERE path = 'conversation_finalization_jobs/{job_id}' FOR SHARE`,
  decodes it with its own value codec, and refuses with `MergeLeaseLost`,
  sending nothing, unless `conversation_merge_jobs.owned(job, lease_epoch, now)`
  holds. The share lock is held until that transaction commits, which is after
  the S3 response. `begin_recovery` (`conversation_merge_jobs.py:197-249`)
  updates the same document to a new `lease_epoch` and `phase='recovering'`,
  and its commit waits for the row lock (a `lock_timeout` there surfaces as
  `Aborted`, which `@firestore.transactional` retries). So no fenced copy can
  start after recovery's commit, and a copy whose response the worker read
  before its lock transaction committed is settled before recovery lists
  anything. The lock does not settle a copy whose response was lost: a read
  timeout, a dropped connection, or a worker that died mid-call ends the
  lock transaction with the copy's outcome unknown. AWS documents that a
  CopyObject can still be in progress when it answers 200, and that
  disconnecting might cancel it, not that it does
  ([CopyObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CopyObject.html)).
  S3 can therefore complete such a copy after recovery has listed the
  target's prefix and found it empty, and `IfNoneMatch: *` does not stop
  it, because it tests only the destination. The fence claims nothing about
  these copies; "S3 writes whose outcome is unknown" settles them. Calls
  without `fence` (the sync bridge) are unchanged.

This holds because every writer goes through the adapter. Each `omi-*` bucket
policy denies `s3:PutObject`, `s3:DeleteObject` and `s3:AbortMultipartUpload`
to every principal except `omi-task-role`. The HEAD's `omi-generation` and
`omi-metageneration` therefore describe the object the conditional call acts
on, and the ETag condition is the backstop against an out-of-band change.
Lifecycle expiration is the only other deleter. The lock covers one key, or
two for a copy, so different keys never contend. At one user the cost is one
Aurora round trip per object mutation.

Rejected alternatives:

- ETag-only `If-Match`. It loses metadata updates and cannot tell a same-bytes
  replacement apart, as above.
- Sending create-or-replace PutObjects unconditionally and outside the lock,
  which is S3's default last-writer-wins. A same-bytes replacement landing
  between another call's HEAD and its `If-Match` keeps the ETag, so that call
  would act on an object whose `omi-generation` it never saw.
- Treating a HEAD 404 as `NotFound` for every mode. A create-or-replace caller
  such as the merged WAV cache expects the key to be absent on first use, and
  its swallowed error would leave playback `pending` for good.
- Bucket versioning with `VersionId` as the generation. An overwrite keeps the
  old version, so a pack rewrite during erasure would retain the erased bytes
  as a noncurrent version. Upstream's erasure contract requires versioning off.
- A Valkey lock. It has no transaction scope, a crashed holder keeps it until
  its TTL, and Valkey is not durable.

#### S3 writes whose outcome is unknown

A PutObject or CopyObject is settled only by a response the adapter parsed:
a success, or an S3 error answer (an error status, or the error body of a
200 CopyObject). A transport error, a read timeout, a cancelled call or a
worker that dies mid-call leaves the write unsettled, and S3 may complete it
at any later time. No AWS document bounds that time. Releasing the per-key
lock, a job's lease moving on, or a listing that finds the key absent settles
nothing. This matters only where the port claims a prefix is erased while a
write into it may be in flight: the conversation cascade (survivor, donors
and merge sources, step 6 and the donor branch of "Cascade conversation
delete"), merge rollback of a target ("Merge rollback"), and the account
wipe's `{uid}/` purge ("Owner write fence and owner purge"). Each of those
writers checks its fence before it sends (the merge job fence, the
tombstone check in `archive_capture_bytes`, `storage.py:2541`, and
`owner_storage_write_gate`, 174), so a
write that is still unsettled after the erasure began was sent before it.

**Erased-prefix ledger.** Before a purge lists a prefix it claims to erase,
it commits one row, `s3_erased_prefixes/{sha256(bucket + '/' + prefix)}`, with
`bucket`, `prefix`, `reason` (`conversation_delete`, `merge_rollback`,
`account_wipe`) and `recorded_at`. The collection is top level, so the
account wipe of `users/{uid}` does not delete it. Its rows hold ids and
paths, no content, as `account_deletions/{uid}` already does after a wipe.
Rows are never deleted, and a prefix recorded once is recorded for good: no
retained flow writes new data under an erased conversation id (ids are
minted once and tombstoned), or under an erased account's `{uid}/`, whose
marker denies access for good once its wipe starts
(`account_deletion_blocks_access` admits only `cancelled` and
`billing_failed`, `database/account_deletion_policy.py:11`, 65-67, and a
cancel is possible only before the wipe is claimed). A retained-capture retraction
(`retract_sync_bridge_source`, `retain_capture=True`) purges no audio and
records no row.

The seam is `utils/other/s3_storage.py::record_erased_prefix(bucket, prefix, reason, *, uid, conversation_id=None)`.
It makes one commit with two `create`s (an existing pair is kept): the
ledger row, which also holds `uid` and `conversation_id`, and its sweep
state document `s3_erased_prefix_sweep/{same id}` ("Ledger sweep" below),
also top level, which only `record_erased_prefix` creates and only the
sweep's `sweep_progress` updates (the same static test covers it).
A ledger row is the erasure's scope, and it is immutable: the adapter
refuses any `set`, `update`, `delete` or transform of an
`s3_erased_prefixes` document, for every caller and every authority, with
`ImmutableLedgerRow`, so only its `create` is ever written, and a static
test fails on any module other than `record_erased_prefix` that names the
collection. A ledger `create` that names a `conversation_id` is a write at
that conversation for the adapter's conversation write fence ("Merge
rollback", "a conversation write fence in the adapter", item 2), so a purge
of a pending merge target's prefixes is refused before the row commits and
therefore before anything is listed or deleted, unless the merge job's own
recovery runs it. The sweep state document names no conversation and holds
no scope, so the fence never checks it, and a fence that is `pending` or
`rolled_back` cannot stop the sweep from saving progress on a row that
was recorded before it. `delete_conversation_audio_files`
(`storage.py:1245`) calls it for each prefix before that prefix's first
listing, which covers the cascade survivor (step 6), every donor and merge
source (the donor branch) and the merge rollback's audio purge, and
`delete_owner_bucket_prefix` (`account_deletion_operational_holds.py:47-66`)
calls it before its first listing. Each caller is past its own point of no
return when it does: the cascade's tombstone (step 2), the rollback's
`begin_recovery` commit, the wipe's claim. A failure to record raises before
anything is listed or deleted, so the purge fails as any purge step fails
and is retried by its owner.

Each ledger `prefix` is recorded with its trailing `/`
(`chunks/{uid}/{cid}/`, `{uid}/`), so a recorded `…/{cid}/` never matches a
sibling id that merely starts with the same characters.

**Late-object reaper.** Every `omi-*` bucket sends
`s3:ObjectCreated:*` notifications to the SQS queue
`omi-s3-object-created` (SSE-SQS, 14-day retention, redrive to
`omi-s3-object-created-dlq` after 5 receives). A long-poll consumer in the
backend task, started beside the finalization dispatcher, handles each
record of each event as S3 shapes it
([event message structure](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html)):

1. It decodes `s3.object.key` with `urllib.parse.unquote_plus` before any
   match. S3 sends the key form-encoded, so `a b` arrives as `a+b` and a
   literal `+` as `%2B`; matching the raw string would miss any key with
   either.
2. It takes every ancestor of the decoded key that ends in `/`, reads their
   ledger ids in one BatchGet keyed by path, and when any is recorded
   deletes the object through the adapter under the per-key lock. With
   versioning off S3 sends `versionId` as `null` or omits it, so the
   consumer sends DeleteObject by key alone when `versionId` is absent or
   null, and by key and `VersionId` otherwise.
3. It then deletes the message. A key under no recorded prefix is left
   alone. A failure leaves the message for redelivery.

This needs no time bound on S3 while notifications arrive. Let L be the
moment a purge's listing starts; its ledger row committed before L. A write
that S3 completes before L is in the listing, and the purge deletes it. A
write that completes after L produces its notification after that, so the
consumer reads the ledger after the row committed and deletes it. The
purge's own success (a cascade 204, a merge job's `rolled_back`, a finished
wipe) still means "nothing remains that S3 had completed when the listing
ran"; the ledger, the reaper and the sweep below own the rest.

**Ledger sweep: no age cutoff, no head of line.** A notification can still be lost:
the task can miss it, or SQS can expire it after 14 days while the consumer
is down
([SQS message quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)),
and the DLQ alarm reports a message but cannot bring back one that was
never delivered or has expired. The ledger rows never expire, so the sweep
must not either. It visits every ledger row, whatever its `recorded_at`, and
it is the only recovery that does not depend on a notification, so no one
row may hold it up. Each row therefore carries its own schedule and its own
retry state, and there is no shared cursor for a failing row to sit on:

- Per-row schedule, kept apart from the ledger row in
  `s3_erased_prefix_sweep/{ledger id}`, which `record_erased_prefix`
  creates in the ledger row's own commit and only the sweep updates:
  `sweep_due_at` (the row's next visit; set to `recorded_at` on create),
  `sweep_attempts` (consecutive failed visits), `last_swept_at`,
  `last_error` and `list_token` (`{key_marker, version_id_marker}` for a
  listing cut short). It has no `bucket`, `prefix`, `uid` or
  `conversation_id`, and the sweep's one write is
  `sweep_progress(ledger_id, fields)`, an `update` of that document whose
  allowed fields are exactly those five; any other field raises before
  the commit. So a sweep write can save its place, its backoff and its
  next due time, and it cannot change what is erased. The adapter serves
  the query below from an expression index on `sweep_due_at`, declared
  beside the other indexes.
- On each reconciler tick (60 s) the sweep reads the due state documents,
  `sweep_due_at <= now` ordered by `sweep_due_at`, at most 20, reads their
  ledger rows in one BatchGet keyed by id, and visits them in that order
  with a budget of 20 ListObjectVersions pages for the tick and at most 4
  pages for one row. For a row, it takes `bucket` and `prefix` from the
  ledger row, never from the state document, resumes from `list_token` if
  one is saved, pages ListObjectVersions with that `Prefix`, and deletes
  through the adapter's per-key lock, exactly as the purge's own listing
  does, each listed version whose key starts with the ledger prefix, so a
  corrupt `list_token` can skip ahead but never reach outside it. Each
  visit ends in one `sweep_progress` write to that row's state document:
  - The listing finished: `sweep_due_at = now + 7 days`,
    `sweep_attempts = 0`, `last_swept_at = now`, and `list_token` and
    `last_error` are cleared.
  - The row's 4 pages or the tick's budget ran out first: `list_token` is
    saved and `sweep_due_at = now`. Every row that was already due sorts
    ahead of it, so a long listing is resumed after them, not before.
  - An S3 error on a list or a delete, or a lock timeout:
    `sweep_attempts += 1`, `last_error`, `list_token` kept (version deletes
    are generation-checked, so a resumed listing repeats nothing harmful),
    and `sweep_due_at = now + min(60 s × 2^sweep_attempts, 6 h)`. The row
    is never dropped and never deleted. Until its backoff passes it is not
    due, so the rows behind it are visited on the same tick and every tick
    after.
- A failing row therefore costs at most one visit per backoff period, at
  most one row's page share, and never blocks another row. When its fault
  clears, the first visit after its backoff (at most 6 hours later) lists
  and deletes what is under it.
- Each tick logs `s3_erased_prefix_sweep lag_seconds=…` (now minus the
  oldest due row's `sweep_due_at`) and `failing_rows=…` (rows with
  `sweep_attempts >= 5`). The metric filter alarm
  `omi-s3-erased-prefix-sweep-stuck` on `/ecs/omi-backend` fires when the
  lag passes one day or any row is failing ("Hosting").

Seven days is a target with stated conditions, not a guarantee. A row that
S3 answers is revisited within 7 days plus the sweep's lag while (a) the
backend task runs, (b) its own S3 calls succeed, and (c) the due work fits
the sweep's capacity of 20 pages a tick, 201 600 pages a week. At one user,
10 000 rows of one page each, years of use, need 10 000 pages a week, about
5% of that, so the lag stays near zero. When (a) or (c) fails the lag
grows and the alarm fires, and no row is skipped: rows are taken by due
time, so the oldest obligation is always next. When (b) fails for one row,
that row alone is late, it is retried every 6 hours at most, and the
failing-row alarm names it. Under those conditions every object version
that S3 ever completes under a recorded prefix is deleted within one visit
of becoming listable, whether or not its notification arrived, however long
after the erasure S3 completes it, and including after an account wipe,
whose `{uid}/` rows are kept. ListObjectVersions is strongly consistent, so
a completed version is in the next listing. The sweep needs no lifecycle
rule; none of the retention rules in "Hosting" expire `chunks/` or
`raw-live/`, and none is needed for erasure. Cost: about `row_count / 7`
list requests a day plus one per extra page and one state-document write per visit; at
10 000 rows that is roughly 1 430 requests and writes a day.

The sweep's deletes and the reaper's go through the same lock, so they
never race each other's generation checks.

This is not the SQS that "Durable finalization" rejects. There the producer
is the task itself, so the durable job rows record every unit of work and a
queue would add nothing. Here the producer is S3, outside the task, and the
queue is the only durable record that a late object exists: S3 can deliver
notifications only to SQS, SNS, Lambda or EventBridge, and only SQS buffers
them while the single task is down without adding a second compute surface.

Rejected alternatives:

- Waiting a fixed time before declaring a prefix erased. AWS states no bound
  on a disconnected copy, so any wait is a guess, and it would hold every
  cascade delete open for that long.
- Copying merge chunks into a staging prefix with a lifecycle rule and
  promoting them at the seal. Lifecycle bounds a late object by days, not by
  the purge, the promotion is a second unsettled copy, and the cascade and
  account purges, which have the same exposure, would gain nothing.
- A Lambda subscriber. It adds a second compute surface and IAM role for a
  check the task already makes through the adapter's lock.
- A sweep bounded by row age, such as the last 30 days. A write's outcome
  has no time bound, so an older row can still receive a late object whose
  notification was lost or expired, and nothing would ever list it.
- One forward cursor over the ledger in id order. A row whose listing keeps
  failing, for example on a persistent permission error in one bucket,
  holds the cursor, and every row after it, including healthy ones whose
  notification was lost, waits for as long as the fault lasts. Skipping the
  failed row to free the cursor drops its obligation until the next cycle
  with nothing recording that it is owed.
- Keeping the schedule on the ledger row and exempting sweep updates from
  the conversation write fence. The fence would then have to tell a
  progress write from a scope write by inspecting field masks on a row
  that names the conversation, and a merge-target rollback's rows are
  written before its fence turns `rolled_back`, so any gap in that
  inspection either traps the sweep behind the fence or lets an update
  re-point an erasure. A separate state document with no scope, and a
  ledger row the adapter never lets anyone update, need no such test.
- A daily S3 Inventory report joined against the ledger. It needs a report
  bucket and a second reader, and it lists every object in every bucket to
  find the rare one under an erased prefix, where the rotation lists only
  the erased prefixes.

**Tests** (the storage card), against moto S3 and SQS with a scripted stub in
front of S3, ordered with latches, no load: (a) an `archive_capture_bytes`
PutObject for a conversation passes its tombstone check, then the stub holds
the object and answers a read timeout; the cascade delete answers 204; the
stub materializes the object and emits its event; the reaper deletes it. (b)
The same with an owner-gated PutObject in flight across an account wipe's
`{uid}/` purge. (c) Every ledgered purge commits its row before its first
listing (write log), and a failed row `create` deletes nothing. (d) The
consumer's BatchGet is keyed by path against a stub that answers in reverse
order. (e) Events are fixtures in the documented S3 shape, one per
record list, not hand-built dicts with a decoded key: a key containing a
space (sent as `+`) and one containing a literal `+` (sent as `%2B`) under a
recorded prefix are both deleted, and a consumer that matches the raw key
fails the case; one event omits `versionId`, one sends it as `null`, and
both delete by key alone. (f) Aged ledger, lost notification: a ledger row
with `recorded_at` 400 days ago; the stub materializes a held object under
its prefix and its event is dropped. In a second run the event is delivered
but the queue is purged before the consumer starts, standing in for a
message SQS expired. In both, the object is deleted on the row's next sweep
visit, and a listing of the prefix, versions included, is then empty. (g)
Unrelated-prefix controls, in the same runs: an object under a live
conversation's `chunks/{uid}/{cid}/`, and one under
`chunks/{uid}/{cid}0/` beside a recorded `chunks/{uid}/{cid}/`, both
survive every sweep and every event. (h) Scheduling, with the tick budget
forced to one row: three due rows are visited in `sweep_due_at` order, one
a tick, and each then has `sweep_due_at` 7 days out; a new row is due at
its `recorded_at` and is visited on the next tick; a prefix whose version
listing needs more than 4 pages saves `list_token`, and the other two rows
are visited before it resumes. (i) Failing prefix, the head-of-line
control: row A's bucket answers `AccessDenied` to every ListObjectVersions
from a stub, and row B, recorded 400 days ago in a healthy bucket and due
after A, gets a held object whose event is dropped. A fails on its visit,
its `sweep_attempts` and `sweep_due_at` back off, and B is visited on the
next tick and its object deleted while A still fails; no tick ends with B
unvisited because of A. A second run fails a version delete under A
instead of the listing, with the same result. Then the fault is cleared:
A's next due visit lists from its saved `list_token`, deletes its held
object, and resets `sweep_attempts` to 0. A is present in the ledger
throughout, and the failing-row log line names it once `sweep_attempts`
reaches 5. A sweep with one shared cursor that resumes a failed row first
fails this case, and one that skips a failed row without recording it
leaves A's object behind once the fault clears. A sweep that filters rows
by `recorded_at` fails (f). (j) Fenced rows keep their schedule: a real
merge rollback (the "Copy before row" run under "Cascade conversation
delete") records the target's `chunks/` and `raw-live/` rows under
`recovery` authority, and `finish_recovery` then sets the target's fence
to `rolled_back`. The stub gives the target's `chunks/` prefix enough held
versions for 9 pages, and row C, a healthy row in another bucket recorded
400 days ago with a dropped event, is due after both rollback rows. With
the fence `rolled_back`, the first visit to the long rollback row saves
`list_token` after 4 pages, the second resumes from it, and the third
finishes and sets it due in 7 days; a stub `ServiceUnavailable` on the
other rollback row's listing saves its backoff; every one of these
`sweep_progress` writes commits, and C is visited and its object deleted
on the first tick. Mutation controls: the same run with the schedule kept
on the ledger row raises `ConversationWriteFenced` on the first save, the
rollback rows stay due at their old time and keep re-listing page one,
and the case fails. Scope is immutable: a `sweep_progress` call that also
names `prefix`, `bucket` or `conversation_id` raises before its commit;
an `update`, `set(merge=True)` or `delete` of a ledger row, made with
no authority, with `recovery` authority and with `account_wipe`
authority, each raises `ImmutableLedgerRow`; a state document whose
`list_token.key_marker` is set past the prefix ends the listing and
deletes nothing outside the prefix, and a live object beside it
survives. The merge rollback case is under "Cascade conversation
delete".

#### Owner write fence and owner purge

`_uses_real_gcs_bucket` (`storage.py:160`) decides by module name whether a
bucket is real. An `S3Bucket` does not come from `google.cloud.storage`, so
without a change both of the following would silently weaken the
account-deletion fence for every S3 bucket:

- `owner_storage_write_gate` (174) would yield without calling
  `external_write_fence` (`database/legal_holds.py:906`, which reads
  `account_deletions/{uid}` and `legal_hold_deletion_gates/{uid}`).
- `_delete_owner_bucket_prefix` (206) would pass `real_gcs=False`, so the purge
  would skip version listing and delete unconditionally.

The port renames the function `_uses_real_object_store_bucket` and returns true
for `google.cloud.storage` buckets and for `utils.other.s3_storage.S3Bucket`.
Test fakes stay hermetic, as today. `delete_owner_bucket_prefix`
(`database/account_deletion_operational_holds.py:47-66`) gains one call, made
twice: before its first listing and again before its verification re-list it
calls `bucket.drain_incomplete_uploads(prefix)` when the bucket has that
method, which only `S3Bucket` does. The rest of its body is unchanged, and the
adapter maps what it calls:

- `list_blobs(versions=True)` becomes ListObjectVersions over the prefix. A
  bucket that ever had versioning on cannot hide noncurrent versions or delete
  markers from the purge or from its post-purge re-list. Each version's
  `delete(if_generation_match=…, if_metageneration_match=…)` deletes by
  `VersionId` under the lock above. With versioning never enabled, every
  `VersionId` is `null`.
- `drain_incomplete_uploads(prefix)` erases incomplete multipart uploads and
  proves they are gone. The adapter never starts one, so any it finds came from
  outside the adapter under `omi-task-role`, for example an operator's
  `aws s3 cp`. Their parts hold bytes that no object listing shows. AWS notes
  that a part upload in flight during `AbortMultipartUpload` may still succeed,
  so one abort can leave bytes behind, and it recommends aborting again and
  checking with ListParts
  ([AbortMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_AbortMultipartUpload.html)).
  The drain therefore runs in rounds, at most 5, with 1, 2, 4 and 8 s between
  them:
  1. Page through `ListMultipartUploads(Prefix=prefix)`. The round's work set
     is what it lists plus every upload the previous round kept, because an
     aborted upload can drop out of that listing while ListParts still shows
     parts. If the work set is empty, the drain is done.
  2. For each `(Key, UploadId)`, send `AbortMultipartUpload`. `NoSuchUpload`
     counts as aborted.
  3. For each, send `ListParts`. `NoSuchUpload`, or an empty part list,
     means that upload is drained. Any listed part keeps it for the next
     round.

  An upload still in the work set after the last round raises
  `ServiceUnavailable('incomplete multipart upload remains')`.
  `delete_owner_bucket_prefix` then raises. In an account wipe that is a
  `required_failures` entry (`services/users/account_deletion.py:212-214`),
  so the wipe stays unfinished and is run again. In the
  cascade delete the purge runs inside the request before any row is deleted
  (step 6 and the donor branch of "Cascade conversation delete"), so the route
  answers 503, the conversation stays listed, and the user's retry drains the
  prefix again. A
  `CompleteMultipartUpload` that raced an abort turns its parts into an object
  version. Because the drain runs before the version listing, that version is
  deleted with the others, and if it appeared later, the verification re-list
  raises `owner storage purge left objects` as it does today. The 1-day
  lifecycle rule only bounds the cost of an upload abandoned outside a purge.
  It is not part of erasure.

  Single-key deletes, such as a chat file or a linked original, do not drain.
  Nothing in the adapter creates an incomplete upload, and the conversation
  and account purges drain every prefix they purge.
- `assert_no_protected_object_hold` reads GCS hold fields. The adapter fills
  `event_based_hold` from `ObjectLockLegalHoldStatus == 'ON'`,
  `retention.mode` and `retain_until_time` from `ObjectLockMode` and
  `ObjectLockRetainUntilDate`, and sets `temporary_hold=False`. No `omi-*`
  bucket enables Object Lock, so the check passes, but it reads real fields
  instead of attributes that never exist.

#### Listings carry no metadata

A GCS listing returns each object's metadata and generation. ListObjectsV2
returns only key, size, ETag, `LastModified` and storage class. Retained
callers read metadata from listings:

- The linked-original filter in `delete_conversation_audio_files`
  (`storage.py:1262-1270`) reads `conversation_id` and `conversation_ids` to
  pick the `raw-sync/` and `raw-mobile-batch/` originals to erase.
- `list_packs` (`raw_audio_read.py:49-95`) reads the capture clock, codec and
  generation for playback.
- `list_audio_chunks` with `source_metadata` (`storage.py:1219-1222`).
- The `audio_packs` source filters (`audio_packs.py:182-190`, 315-321).

With empty listing metadata, the erasure filter would match no linked original,
and the conversation's original audio would survive a cascade delete without
any error. The adapter's `list_blobs` therefore sends HeadObject for each key
before it yields the blob, page by page, with at most 8 HEADs in flight per
listing. It skips a key whose HEAD answers 404, which is what a GCS listing
taken a moment later would show.

#### Canonical audio: unset for MVP, guard ported

**Decision.** `BUCKET_CANONICAL_AUDIO` stays unset for MVP. Upstream
production has not provisioned it either
(`deploy/storage-lifecycle/retention_contract.json:117-123`, "not
provisioned"; `deploy/storage-lifecycle/FORWARD.md` is a "review proposal; not
applied"). No in-tree writer creates canonical objects. `audio_packs` is
reached only by `delete_conversation`, `link_conversations` and the account
purge, and the packer `scripts/pack_canonical_audio.py` that `FORWARD.md`
names is not in the tree. With the variable unset, all three retained callers
skip the canonical branch:

- The cascade delete takes no `sync_merged_from` snapshot
  (`routers/conversations.py:1632`), and `delete_privacy_conversation_audio`
  (`storage.py:2675`) goes straight to `delete_conversation_audio_files`.
- A merge donor skips `link_conversations` (`storage.py:1247`).
- The account purge skips the bucket (`storage.py:265`, `if not bucket_name`).

Rejected: provisioning a Sydney canonical bucket now. It would add an erasure
dependency, and a failed cascade delete if misconfigured, for a bucket that
nothing writes.

**Enablement is a separate card.** The port's inline step 6 calls
`delete_conversation_audio_files` directly, under the held
`explicit_memory_deletion` gate. The canonical branch of
`delete_privacy_conversation_audio` takes an `audio_conversation_deletion`
gate, and `destructive_operation_gate` refuses a nested gate of another kind
(`DestructiveOperationInProgress`, `database/legal_holds.py:623-627`), so it
cannot run inline as written. Lifespan startup therefore refuses a set
`BUCKET_CANONICAL_AUDIO` until the card that enables it gives the canonical
erase a place in the request, or a record that owes it. The guard below is the
part of that card that does not depend on the choice.

**Guard port.** Setting the variable later must not weaken the upstream
checks. `get_canonical_audio_bucket` (`storage.py:2653`) requires
location `us-central1`, versioning off and soft delete off. An S3 bucket has no
`soft_delete_policy` and is not in `us-central1`, so it would raise on every
call. Upstream calls it in the cascade delete's background task after the
route has answered 204, before `audio_packs.delete_conversation` and before
the private and derived purge. The port keeps the GCS branch verbatim and adds
an `S3Bucket` branch that calls `bucket.erasure_posture()`. Every call in it
passes `ExpectedBucketOwner=717494614307`.

| Upstream check | S3 check |
| --- | --- |
| Name set, and not `BUCKET_PRIVATE_CLOUD_SYNC` | Unchanged, and also not equal to any other configured `BUCKET_*` |
| Location `us-central1` | `GetBucketLocation` answers `ap-southeast-2`, a code constant for the fork rather than an env var |
| Versioning off | `GetBucketVersioning` returns no `Status`, so versioning was never enabled. `Suspended` also refuses, because a suspended bucket can still hold noncurrent versions |
| Soft delete off | `GetObjectLockConfiguration` answers `ObjectLockConfigurationNotFoundError` (no retention lock), and `GetBucketReplication` answers `ReplicationConfigurationNotFoundError` (no copy outside erasure) |

Any other answer, `AccessDenied` included, raises and is not cached. A pass is
cached for 300 s, as upstream. The task role gains `s3:GetBucketLocation`,
`s3:GetBucketVersioning`, `s3:GetBucketObjectLockConfiguration` and
`s3:GetReplicationConfiguration` on that bucket only. When the variable is set,
lifespan startup calls the validator once and fails the boot on any error, so
a misconfigured bucket fails the deploy rather than a conversation delete.

**Tests** (the storage card):

- MVP configuration, against Sydney S3 buckets (moto for unit tests, and once
  against the deployed `omi-*` buckets): a conversation with `chunks/`,
  `audio/`, `merged/`, `playback/`, `raw-live/` and `audio-outbox/` objects in
  both `BUCKET_PRIVATE_CLOUD_SYNC` and `BUCKET_AUDIO_DERIVED`, plus a linked
  `raw-sync/` original whose link exists only in object metadata. Run
  `DELETE /v1/conversations/{id}?cascade=true`. Assert that it answers 204,
  that no background task was queued, and that every one of those objects is
  gone by the time the response returns, including the linked original. Assert that an unrelated
  conversation's objects survive.
- Single-request writes: the botocore `before-call` guard from "Single-request
  writes, no multipart" is armed for the whole storage suite, so any
  multipart call fails the run. A 64 MiB `blob.open('wb')` write and a 64 MiB
  `upload_from_file` each send exactly one PutObject. An exception inside
  `blob.open('wb')` sends nothing and leaves no key. `compose`,
  `create_resumable_upload_session` and `rewrite` raise, and startup with
  `STT_CAP_DISPATCH_ENFORCEMENT=true` on S3 fails.
- Drain, against a scripted S3 stub (moto cannot interleave a part upload with
  an abort):
  - An upload under `merged/{uid}/{cid}/` whose first `ListParts` after the
    abort still lists one part, standing for a part upload that landed after
    the abort. The drain aborts a second time, the next `ListParts` answers
    `NoSuchUpload`, and the cascade purge completes. Assert two aborts and
    that the purge reports success only after the second.
  - An upload whose parts list after every round. The drain raises after 5
    rounds and `delete_conversation_audio_files` raises. The same stub under
    `delete_all_user_storage_objects` raises too, and the account wipe stays
    unfinished. A second run against a stub that has drained succeeds.
  - A completion that wins the race: the abort answers `NoSuchUpload`, and
    the upload's key now has an object version. The version pass deletes it.
    When the stub instead adds that version only after the version listing,
    the verification re-list raises.
  - Account purge (`delete_all_user_storage_objects`) with an incomplete
    upload under each of `chunks/{uid}/` in `BUCKET_PRIVATE_CLOUD_SYNC` and
    `{uid}/` in `BUCKET_CHAT_FILES`. Both are drained and verified before the
    purge returns.
- Canonical guard, exercised directly because startup refuses the variable
  in the port: lifespan startup with `BUCKET_CANONICAL_AUDIO` set fails. With
  the variable set in the test only, on a Sydney bucket with no versioning,
  Object Lock or replication, the validator passes. Seed a source, a pack and
  its manifest for the conversation plus an unaffected capture, then call
  `delete_privacy_conversation_audio` outside any gate, as upstream's
  background task does. Assert that `audio_packs.delete_conversation` erases
  the affected source, rewrites the pack, publishes a `complete` manifest whose
  `pack_generation` equals the rewritten pack's `omi-generation`, and keeps
  the unaffected capture. Assert that the private and derived purge then runs.
- Negative posture cases, each raising before any object call: region
  `us-east-1`, versioning `Enabled`, versioning `Suspended`, an Object Lock
  configuration, a replication configuration, `AccessDenied` on any check, and
  a name equal to `BUCKET_PRIVATE_CLOUD_SYNC` or `BUCKET_AUDIO_DERIVED`. Startup
  with any of them fails.
- Identity: a same-bytes overwrite between a reader's HEAD and its
  `if_generation_match` read raises `PreconditionFailed`. Two concurrent
  `link_archive_captures` calls both land, and the object ends with both
  conversation ids and `omi-metageneration=3`. A delete under a stale
  `if_metageneration_match` refuses. `owner_storage_write_gate` calls
  `external_write_fence` for an `S3Bucket` and not for a test fake.
- Write modes, one case per row of "Destination state", with the fence
  engaged throughout (moto, plus a scripted stub where moto cannot answer 409):
  - First write: `_upload_to_cache` onto an absent `merged/` key sends one
    PutObject with `If-None-Match: *` and no `If-Match`, raises nothing, and
    leaves an object with a fresh `omi-generation` and `omi-metageneration=1`.
    The same holds for `upload_from_filename` (a chat file) and for an
    unconditional `blob.open('wb')`.
  - Overwrite: the same call onto an existing key with identical bytes sends
    `If-Match` with the old ETag and leaves a different `omi-generation`.
  - Out of band: a stub that answers the first conditional PutObject 404
    (lifecycle removed the key after the HEAD) and then accepts. The write
    lands, created with `If-None-Match: *`. A stub that answers 409 three
    times raises `ServiceUnavailable`.
  - Create-only onto an existing key raises `PreconditionFailed`, and the
    chunk writer's fallback (`storage.py:816`) then replaces it with `If-Match`.
    A span `blob.open('wb')` onto an existing key raises at `close()` and leaves
    the existing `omi-generation` unchanged.
  - Guarded overwrite: a nonzero `if_generation_match` on an absent key, and a
    stale one on an existing key, raise `PreconditionFailed` and send no
    PutObject. The current one replaces the object.
  - Patch and delete on an absent key raise `NotFound` and send no request
    after the HEAD.
  - Copy: a merge copy into an absent key sends `CopySourceIfMatch` with the
    source ETag and `IfNoneMatch: *`. The copy has the source's content type
    and caller metadata, `omi-metageneration=1`, and an `omi-generation` that
    differs from the source's. A copy onto an existing key sends `IfMatch`. A
    bridge copy with `if_generation_match=0` onto an identical existing key
    raises `PreconditionFailed` inside the helper and counts `raced`, and a
    repeat bridge copy over an identical listed key sends no CopyObject. A
    missing source raises `NotFound` before any destination call. Copies A→B
    and B→A started together both finish.

### Cascade conversation delete: the synchronous chain

`DELETE /v1/conversations/{conversation_id}?cascade=true` answers 204 with no
body (`routers/conversations.py:1436`). The released app treats exactly 204 as
success, retries only 409 within its budget, and shows any other answer as a
failed delete (`app/lib/backend/http/api/conversations.dart:331-332`). The port
keeps that contract. Everything below runs before the 204, the audio
erasure included. Upstream runs that erasure as a background task after the
204; the port moves it into the request (step 6).

**Retry authority.** Without Cloud Tasks there is no obligation runner, so
the only handle a retry can start from is what the chain has not yet deleted:
the survivor's row with its `sync_merged_from` donor list, which the app keeps
showing after any answer other than 204 (`conversation_provider.dart:1650-1661`
restores it), and for a merge, the merge job's record. The port orders the
chain so that every step that erases stored content either finishes before
that handle is deleted, or reruns from what survives it. A step that fails
before the survivor row is deleted answers 5xx with the row and its donor list
intact, so the user's retry, or the merge job's recovery, runs the step again.
Upstream has four places where a failure is swallowed or runs after the handle
is gone. The port changes all four: the survivor's audio purge (step 6), every
donor step ("Donor branch"), the transcript corrections, Review journal and
second sweep, which upstream deletes after the row or never (step 8d.1,
"Transcript corrections and the Review journal"), and the top-level merge
source ("Sibling paths that reuse the chain"). The steps that still run after
the survivor row is deleted are listed under "Inherited best-effort steps",
each with what it can leave behind in the port.

A handle's absence is never read as evidence. A cleanup that a durable
record owes is keyed by the ids that record names, and it runs every step
for them whether or not a row with that id exists, because effects in other
stores (S3 objects, subcollections, action items) can precede the row or
outlive it. The record is finished only by a cleanup attempt in which every
step succeeded. The merge job applies this to its sources ("Row gone" in
"Sibling paths that reuse the chain") and to its rollback target ("Merge
rollback").

Two more rules follow from the same idea. First, ownership of a record is
enforced where its writes land, not at the routes the design happens to
list: a route census misses writers that take ids from a body, a list or a
sweep. The merge target's fence is therefore in the adapter's `commit`
("Merge rollback", "a conversation write fence in the adapter"), with
route-level checks kept only for a clean status code. Second, work moved
past an irreversible step needs a durable record of what is still owed,
written in that step's own commit and settled before anything that assumes
it is done. The merge seal records `target_processing='pending'`, and no
source is deleted until a run settles it ("the seal records a processing
obligation"). A recovery that owes an obligation without an end date, such
as erasing whatever S3 later completes under an erased prefix, keeps a
recovery without an end date: the ledger sweep visits every row whatever
its age ("S3 writes whose outcome is unknown").

Seven more rules came out of review of those mechanisms:

- Authority is checked at the first durable effect, not the last. An
  erasure's first commit that names its conversation (the
  `u/deleted_conversations` tombstone, or an `s3_erased_prefixes` row's
  `create`) is a
  fenced commit, and every S3 delete and memory or action-item retraction
  comes after it. A check at the final row delete would refuse after the
  irreversible work was done ("a conversation write fence in the adapter",
  item 2).
- Admission or readiness metadata is not proof that an owner is working. A
  timestamp stamped when a row is created says nothing about whether any
  processor ever started; a deferral is bound to a claimed attempt and to a
  renewal that attempt made ("the seal records a processing obligation",
  step 3).
- A shared recovery path never waits on one item. A recovery that is the
  only backstop for many independent obligations keeps per-obligation
  state and takes due work in due order, so one obligation that keeps
  failing is retried without holding up the rest ("Ledger sweep: no age
  cutoff, no head of line").
- A fence on new destructive intent does not fence the bookkeeping of
  intent already recorded. An erasure's scope is written once and never
  changed, and the progress of the recovery that carries it out lives
  where no fence applies and no scope can be written: the ledger row is
  create-only and the sweep saves its place in a separate state document
  ("Erased-prefix ledger", "Ledger sweep"). A fence that turns
  `rolled_back` after its rollback recorded prefixes therefore stops any
  new erasure intent for that conversation and never stops the sweep of
  the old one.
- Settling one copy's processing is not authority to retire another copy.
  A merge source is retired only while a live target holds its content,
  decided in a commit serialized with the target's delete ("Custody of
  the sources"). A target that is deleted, absent or unusable ends the
  job without success, keeps every source not yet retired, and never
  writes a row at the target id. Processing outcome is a separate
  question: a `failed` or `degraded` target still holds the merged
  transcript and audio, so it is a live holder.
- A receipt of an irreversible intent is not proof its cleanup finished.
  A source tombstone commits before the strict tail that erases the
  source's row, audio and linked data, so the job records each tail's
  end separately (`cleanup_settled`) and ends only on those entries. A
  terminal outcome that stops new erasures (a deleted target) still
  drains every erasure already committed before it settles, a replay of
  a retirement the job committed is never refused, and a job that still
  owes one
  is retried without an attempt cap rather than handed to manual
  recovery ("Custody of the sources").
- A fence of one scope is not a grant of a broader one. A tombstone says
  that some delete decided to hide a conversation and erase it to that
  delete's own scope; it carries no scope and no owner, and the user's
  `DELETE` writes the same tombstone whether or not it cascades. A merge
  job's authority to run its strict tail on a source, and to record that
  tail settled, is its own `retired_sources` entry, which only the
  commit that creates the source's tombstone writes. A tombstone the job
  did not write cedes the source to the delete that wrote it, and a
  missing row is not read as the full tail having run ("Custody of the
  sources"; "Row gone" in "Sibling paths that reuse the chain").

The chain keeps upstream's cleanup steps even where the port disables the
provider that feeds them. Disabling a route or a writer does not disable the
cleanup that a retained route calls, so each step below says what it reads in
the port and why it is inert or real.

**One client for every plane.** The chain uses four Firestore client seams.
All four resolve to the Aurora adapter, so no step needs a second adapter or a
no-op:

- `database._client.db` and `get_firestore_client()` are the adapter itself.
- `get_data_plane_firestore_client()` (`database/_client.py:345`) returns
  `get_firestore_client()` when `OMI_FIRESTORE_DATA_PLANE_PROJECT` is unset and
  the service name does not contain `desktop-backend`
  (`_build_data_plane_firestore_client`, 289-311). The port leaves that
  variable and `FIRESTORE_EMULATOR_HOST` unset, and its ECS service is
  `omi-backend`.
- `account_deletion_firestore_client` (`database/account_deletion_marker.py:15`)
  and `space_keys.space_key_firestore_client` (`utils/other/space_keys.py:104`)
  both call that data-plane seam.

The batch-pipeline, lake-candidate and deletion-marker collections are
therefore ordinary collections in the adapter's `documents` table. A unit test
asserts that, with the port's environment, all four seams return the same
client object.

**Mode.** `is_conversation_batch_purge_dispatch_configured()`
(`utils/cloud_tasks.py:260`) is false, because `ACCOUNT_DELETION_TASKS_QUEUE`
is unset. So `accepts_conversation_deletes()` is false. The route never takes
the accepted, deferred path (`_accept_conversation_delete`), it waits up to
20 s for a busy gate (`CONVERSATION_DELETE_GATE_WAIT_SECONDS`), and
`deferred_batch_purges` (1478) yields without arming an obligation. As a
result, `record_deletion` purges batch rows inline.

| Step (source) | Port store and provider | Disabled-provider behavior | Failure answer |
| --- | --- | --- | --- |
| 1. Account gate: `destructive_operation_gate(kind='explicit_memory_deletion', wait_seconds=20)` (`conversations.py:1456-1467`, `database/legal_holds.py:608`) | `account_deletions/{uid}`, `legal_hold_deletion_gates/{uid}` and the gate document, through the data-plane seam | n/a | Busy after 20 s, takeover, or legal hold: 409 with `Retry-After` (`utils/other/account_gate_http.py:13`), which the app retries |
| 2. `conversation_tombstones.record_deletion` (1577, `database/conversation_tombstones.py:120-159`) | Reads `u/conversations/{id}`, creates `u/deleted_conversations/{id}` (an `AlreadyExists` on retry is kept). `purge_chunks` deletes `u/from_segments_chunks/{id}-000` to `-127` in one batch commit. The adapter treats a delete of an absent document as a no-op, as Firestore does | n/a | Adapter error: 500. The tombstone is committed first, and a retry runs the step again. The tombstone `create` is checked by the conversation write fence ("Merge rollback", item 2): for a merge target not yet sealed it raises `ConversationWriteFenced` (409) with nothing written, after the handler's own fence read has already answered 409 |
| 2a. `purge_batch_owner(uid, conversation_id=…)` (`database/batch_pipeline_purge.py:161-218`), called from `record_deletion` | Data-plane seam. Checks the tombstone, then for `batch_pipeline_prod` and `batch_pipeline_dev` pages `owner_key ==` over `jobs`, `results`, `artifacts`, `projections`, `intakes`, `shadow_jobs`, `coalesce_groups`, `coalesce_sources` and `coalesce_heads`, plus the `artifacts` `owner_id ==` fallback: 20 equality queries with `start_after` and `limit(100)` | Batch admission is off and no port path writes these collections, so every query returns no rows. `delete_batch_object` is never called, and `BUCKET_BATCH_PIPELINE` is never read. `purge_jobstore_owner` and `mirror_refresh` return at once, because `BATCH_JOBSTORE_MODE` is unset (`database/jobstore/dual_store.py:742-752`) | Adapter error: 500, retried as step 2 |
| 3. `delete_owner_prompt_embedding_cache` (1579, `utils/other/storage.py:1870`) | `BUCKET_PRIVATE_CLOUD_SYNC` is set, so this is one adapter DeleteObject of `audio/{uid}/{cid}/owner-prompt-embeddings.v1.enc` under the per-object lock. A HEAD 404 becomes `NotFound`, which the helper ignores | n/a | S3 error or lock timeout: 500 |
| 4. Memory retraction: `retraction_can_be_skipped`, then `retract_conversation_memories` (1587-1610) | `u/memory_items`, `u/memory_operations` and the canonical ledger documents, through the route's `db` client | n/a | `ConversationReplacementConflictError`: 503. Gate errors: 409 |
| 5. Linked action items (1612-1628) | Read, then delete, `u/action_items` for the conversation (`delete_conversation_documents`, `database/action_items.py:1686-1716`). After the batch commit it runs `purge_source_items(source_kind='action_item')` for each deleted id (1713; the query and transaction are described in step 8d.3) and bumps the list-cache version in Valkey (`bump_action_items_list_version`, fail-open). For each open dated item, `sync_action_item_reminder` calls `_send_to_user` (`utils/notifications.py:246`), which reads `account_deletions/{uid}` and the user's tokens | No port path creates proactivity items (step 8d.3), so each per-item query returns nothing. Push is cut, no token is stored, so `_send_to_user` returns 0 before any FCM call. `delete_action_item_vectors_batch` returns at `index is None` (`database/vector_db.py:1215`) | Adapter error: 500. The proactivity purge and the reminder call are not wrapped. A retry does not revisit item ids whose rows the failed attempt already deleted, so this per-item purge is inherited best-effort (see "Inherited best-effort steps") |
| 6. Canonical snapshot and audio purge (1632-1640) | `BUCKET_CANONICAL_AUDIO` is unset, so no `sync_merged_from` read here. Port change: when `accepts_conversation_deletes()` is false, `_delete_conversation_under_gate` calls `delete_conversation_audio_files(uid, conversation_id)` (`storage.py:1245`) inline here instead of queuing `delete_privacy_conversation_audio`, and queues no audio background task. That is the call the task made with the canonical bucket unset: the six prefixes in `BUCKET_PRIVATE_CLOUD_SYNC` and `BUCKET_AUDIO_DERIVED` through `delete_owner_bucket_prefix` (drain, versions, verification re-list), and the linked `raw-sync/` and `raw-mobile-batch/` originals. With the obligation runner configured, upstream's accepted path is unchanged | n/a | Legal-hold or gate errors: 409. Any other error, including `ServiceUnavailable` from the drain and `owner storage purge left objects`: 503 "Conversation storage deletion is busy, please retry". Nothing after this step has run, so the row, its donor list and the frames are intact, and the retry runs the purge again |
| 7. `delete_conversation_screen_frames` (1650, `utils/screen_frames/store.py:54`) | Reads `u/conversations/{id}/screen_frames` and deletes its documents | The `screen_frames` router is cut and nothing writes that subcollection, so it is empty and no storage call is made. `BUCKET_SCREEN_FRAMES` would matter only for an existing frame | Adapter error: 500 |
| 8a. Frame evidence inventory (`services/conversation_frame_evidence.py:58-68`) | `u/conversations/{id}/photos` storage ids and `frame_requests` storage ids, then `persist_conversation_frame_deletion_outbox` | `frame_requests` is cut and the necklace has no camera, so both lists are empty and the outbox write loops zero times. The pixel-delete loop (81-86) never reaches the unset `BUCKET_FRAME_REQUESTS*` | Adapter error: 500 |
| 8b. Raw inventory: `get_conversation_raw_snapshot` (71-75) | `u/conversations/{id}`, read for `sync_merged_from` donors | n/a | Any error becomes `LakeFetchError`: 503 "Conversation storage deletion is busy, please retry" |
| 8c. Lake teardown: `lake_wipe.purge_conversation_lake_objects` (`utils/other/lake_wipe.py:43-74`) for the conversation and each donor | Data-plane seam. `_fence_conversation_uploads` runs a transaction on `u/deleted_conversations/{id}`: it exists after step 2, and for a donor it is created. `delete_entity_upload_candidates` (`utils/other/object_lake.py:590-635`) then runs one key-range query on `lake_upload_candidates` for its only data class (`key >= v1/spaces/{uid}/transcript/{id}/` and `<` its successor) | `BUCKET_OBJECT_LAKE` is unset, so `delete_space_entity` is skipped. The candidate purge still runs, as upstream requires ("An absent bucket must not strand existing owner-derived Firestore intents", `lake_wipe.py:37`). No lake writer is admitted (`write_admitted`, `config/object_lake.py:72-81`), so every query is empty, and no storage, resumable-session or KMS call is made | Any adapter error becomes `LakeFetchError`: a retryable 503, not an inert cut. The app shows a failed delete, and the user's retry runs the chain again |
| 8d. `delete_conversation_with_sync_sources` (`utils/conversations/merge_conversations.py:929-975`) | Donor branch below. Then `conversations_db.delete_conversation` (`database/conversations.py:2594-2631`) for the survivor. Port change in `delete_conversation`: the row is deleted last, in one adapter transaction that also deletes the transcript corrections, the Review journal entries and any late child (8d.1, with the second sweep 8d.4 inside it), so the order is 8d.1, 8d.2, 8d.3, 8d.5. Every donor is finished before this call ("Donor branch"), so the survivor row and its donor list are the last handle the chain deletes. Then `record_survivor_deleted` (a metric that never raises) and the folder count refresh (`u/folders`, errors logged) | n/a | A donor failure: 503 for `ServiceUnavailable` or an S3 `ClientError` (port change in `delete_conversation_and_frame_evidence`, beside its `LakeFetchError` mapping), 500 for any other error, both before the survivor's row is deleted. Survivor sub-steps as below |
| 8d.1. Row and children (2603-2620), ending in the port's final transaction | As upstream: `speaker_auto_enroll.retract_conversation` (a `u/people` transaction under `external_write_fence`), `leave_capture_group` (errors logged), then the first sweep: every subcollection through `list_collection_ids` and a recursive delete. Port change: then one `SERIALIZABLE` adapter transaction. Its read phase reads the row and `u/transcript_corrections/{id}`, every `u/review_changes` entry their overlays name (one `get_all`), and the row's descendants (the second sweep, 8d.4). Only then does its write phase stage the deletes of the conversation's journal entries and their `u/review_do_not_redo` markers, the overlay, the descendants and the row itself, all in one commit ("Transaction order"; "Transcript corrections and the Review journal"). After the commit, `stop_quiet_check_for_conversation` (`conversation_finalization_jobs`, fail-open, `database/quiet_check_retirement.py:105`) | `processing_backlog.remove` is skipped, because STT cap dispatch is off | Adapter error, an undecodable overlay or journal entry, or a serialization failure that outlasts the adapter's retries: 500 before the commit, with the row, its overlay and its journal entries intact. The retry runs the transaction again |
| 8d.2. `invalidate_people_stats_cache(uid)` (2621, `database/people_stats_cache.py:201-210`) | One Valkey `SET` of the uid's people-stats generation key with its TTL, through `create_bounded_redis_client` (TLS as in "Valkey: TLS on every client") | `REDIS_DB_HOST` is set, so it runs | Best effort: a Valkey error is logged and counted by `_record_uncached`, never raised. Entries under the old generation then expire by TTL |
| 8d.3. `purge_source_items(source_kind='conversation')` (2622-2624, `database/proactivity.py:711-727`) | Through the route's `db` client, so the Aurora adapter. Streams `u/proactivity_items` where `source_id == {id}`. For each hit, one transaction reads the item and `u/conversations/{id}` (already deleted, so not visible), then rewrites the item with `content` removed, `state='suppressed'` and `terminal_reason='source_deleted'`. The content-free row stays as cost evidence | No port path creates items: `claim_item` (`database/proactivity.py:100`) is reached only through `utils/proactivity.py`, which only `llm_gateway/gateway/proactivity_budget.py` imports, and the port does not deploy the LLM gateway (see "LLM: Bedrock through `langchain-aws`"). The query runs on every delete anyway and returns no rows | Not wrapped. An adapter error on the query or in a transaction raises, and the route answers 500 after the row is gone. The app restores the conversation in its list, so a retry from that list runs the chain again (the row read is empty and `delete_conversation` reruns), but nothing durable owes it: once the app reloads the list from the server, the conversation is gone and no retry comes. Inherited best-effort (see "Inherited best-effort steps") |
| 8d.4. Second subcollection sweep (2625-2630, inside 8d.1's transaction in the port) | The transaction's read phase reads the row's descendants (one key-range read, "Transcript corrections and the Review journal"), and its write phase deletes any it found, for a child that a writer committed after reading the parent just before the delete. Nothing of it runs after the row delete | n/a | As 8d.1: 500 before the commit |
| 8d.5. `_delete_conversation_search_index` (2631, 831-840) | `delete_conversation_index_doc` returns at `typesense_configured()` (`utils/conversations/typesense_index.py:329`) | `TYPESENSE_HOST` is unset, so no Typesense call | Fail-open: any error is logged |
| 8e. Frame-request rows: `delete_frame_requests_for_conversation` (87) | `frame_requests` rows for the conversation (none) | Cut as 8a | Adapter error: 500 |
| 9. Vectors (1657-1658) | `delete_vector` returns at `index is None` (`vector_db.py:328`). `delete_transcript_chunk_vectors` returns before `_account_external_data_write` touches Firestore (`vector_db.py:73-74`, 1375) | Pinecone cut | none |
| 10. `record_product_event`, then 204 | Best-effort in-process metric (`utils/product_metrics.py:235`) | n/a | none |

**Donor branch.** A survivor of a smart merge or a sync bridge lists its donors in `sync_merged_from`, and step 8d purges each one before the
survivor. Donors exist in the port even with offline sync cut. Live smart merge
defaults to `merge` (`DEFAULT_SMART_MERGE_MODE`,
`config/conversation_smart_merge.py:38-51`), the durable finalizer calls
`smart_merge_step` for a pendant conversation (`utils/conversations/finalizer.py:563`),
and `absorb_conversation` folds the new conversation into its predecessor and
writes the union of donors to the survivor's `sync_merged_from`
(`utils/conversations/smart_merge.py:642-668`). The donor keeps its own
`chunks/` and `raw-live/` objects under its id.

Upstream, without `merged_into`, swallows every donor failure except memory
retraction: the tombstone write (`merge_conversations.py:952-955`), the action
items (1045-1048), the photos (1071-1075), the audio purge (1077-1086, logged
unless `merged_into`) and the donor's row delete (1093-1107). The survivor's
row and donor list are then deleted and the route answers 204, so a transient
S3 failure leaves the donor's audio with no handle that reaches it again.

**Port change: every donor step that erases stored content raises.**
`delete_conversation_with_sync_sources` lets a `record_deletion(donor)`
exception propagate, and calls
`_delete_conversation_and_related_data(donor, purge_sync_sources=False, merged_into=merged_into, strict=True)`.
With `strict=True` the action-item read and delete, the photos delete, the
audio purge and the raw `delete_conversation` raise. Upstream raises on the
audio purge and the raw delete when `merged_into` is set (1083-1085,
1104-1106), but logs action-item and photo failures even then (1045-1048,
1071-1075). So the port also derives the flag inside the helper,
`strict = strict or merged_into is not None`: every merge caller is strict
without opting in ("Sibling paths that reuse the chain"). The reminder
cancels and the vector deletes stay logged: they hold no stored content in
the port (push and Pinecone are cut).

The strict donor branch does not depend on the route's `cascade`. Steps 7
to 9 (`routers/conversations.py:1650-1658`) run after
`_delete_conversation_under_gate`'s `if cascade:` block (1581-1640), so a non-cascade `DELETE` reaches
the same helper through `delete_conversation_and_frame_evidence`
(`services/conversation_frame_evidence.py:71-78`, with the raw inventory
as `conversation_row`). Upstream also runs the donor branch in both modes,
only without raising. In the port a donor failure under `cascade=false`
gets the same answer as under `cascade=true`: 503 or 500, before the
survivor's row is deleted, with the survivor's row and `sync_merged_from`
still in place. `cascade=false` keeps only the survivor's own memories,
action items and audio (steps 4 to 6 are skipped). Its donors are erased
strictly in either mode. No test may assume a non-cascade `DELETE` logs a
donor failure and goes on to delete the survivor's row.

For each donor, in order:

1. `record_deletion(donor)`: steps 2 and 2a again.
2. Memory retraction (raises upstream already), linked action items (step 5),
   `delete_conversation_photos`.
3. `delete_conversation_audio_files(uid, donor)`, synchronously, through the
   same drain, version pass and verification re-list as step 6.
4. `delete_vector`, then a raw `delete_conversation` for the donor in the
   port order (8d.1 with 8d.4 inside its transaction, then 8d.2, 8d.3, 8d.5).

All of it runs before the survivor's `delete_conversation`. A failure at any
of these steps raises out of step 8d. The route answers 503 for a storage
error (step 8 maps `ServiceUnavailable` and S3 `ClientError` from the donor
purge as it maps `LakeFetchError`) and 500 for an adapter error, with the
survivor's row and donor list still in place. The retry walks the donor list
again. Every step above is idempotent: the tombstone `create` keeps an
`AlreadyExists`, the retraction skips when nothing is left, the queries
return nothing, an emptied prefix purges cleanly, and `delete_conversation`
on an absent row reruns its tail (`speaker_auto_enroll.retract_conversation`
returns on an absent row, `database/speaker_auto_enroll.py:244-255`).

The tombstones stay. `record_deletion` creates `u/deleted_conversations/{id}`
for the survivor and each donor, and no step of the chain deletes them: they
are the fence that refuses a late write for a deleted id. The lake teardown
relies on them (`_fence_conversation_uploads`, `lake_wipe.py:58-74`, which
creates a missing one and never removes one), and so does the archive writer
(`archive_capture_bytes`, `storage.py:2540` and 2556, which refuses a custody
capture for a tombstoned conversation and erases the generation it just wrote
if the tombstone appeared during the write). A tombstone holds no transcript or
audio: `_tombstone_payload` (`conversation_tombstones.py:50-58`) keeps only
the conversation id, `deleted_at`, `created_at` and the from-segments client
session id.

The donors' lake candidates are fenced and checked in step 8c.

**Transcript corrections and the Review journal.** The retained manual-edit
route (`PATCH /v1/conversations/{id}/segments/text`, `edit_user_segment`,
`database/review_transcript_changes.py:273`) works with Review and Dream off.
Each edit commits its `record_change` transaction (29-134), which writes the
corrected text into four documents keyed to the conversation:

| Document | Holds | Upstream erase |
| --- | --- | --- |
| `u/conversations/{id}`, field `transcript_correction_overlay` | The encrypted overlay rows, each with `before`, `after` and `change_id` | With the row |
| `u/transcript_corrections/{id}` | The same rows (133) | After the row (`conversations.py:2620`) |
| `u/review_changes/{sha256(change_id)}` | `change` (before and after, up to 4000 characters each) and `transcript_overlay` (the corrections in full), both encrypted (`database/review_store.py:338-348`). `created_at` and `edit_key` are plain (134) | Never |
| `u/review_do_not_redo/{sha256(edit_key)}` | Written by Undo (`set_undone`, 236-241): `edit_key` and `change_id`, no text | Never |

The memory-ledger mutation of each edit carries only `change_id` and
`edit_key`. Its post-commit projections, `sync_conversations` and
`sync_transcript_chunks`, reach Typesense and Pinecone, which are both cut.

The journal cannot be queried by conversation, because its conversation id
is inside the encrypted `transcript_overlay`. The overlay rows are its index:
`record_change` writes each new row's `change_id` into the overlay in the same
transaction as its journal entry, Undo keeps the row and flips `undone`, and a
merge (`review_overlay_merge.transfer`, 85-104 and 130-165) copies the rows to
the destination's overlay and rewrites each moved entry's
`transcript_overlay.conversation_id` to the destination.

**Port change: one transaction erases every copy with the row.** After the
first sweep, `delete_conversation` runs one `SERIALIZABLE` adapter
transaction (step 8d.1), `@firestore.transactional` with the SDK's default
five attempts, in the two phases of "Transaction order":

Read phase. Nothing is staged until every read below has returned.

1. `transaction.get_all([row, u/transcript_corrections/{id}])`, each
   snapshot taken by its `reference.path`. Decode both overlays and take the union of their `change_id`s.
2. One `transaction.get_all` of `u/review_changes/{safe_id(change_id)}` for
   every id in that union, with each snapshot matched to its id by
   `snapshot.reference.path`, never by position. Decode each entry. If its
   `transcript_overlay.conversation_id` is this id, the entry and its
   `u/review_do_not_redo/{safe_id(edit_key)}` marker go on the delete list.
   If it names another id, a merge moved it, and it stays with the
   destination's overlay. An absent entry is skipped. The marker is not read:
   deleting an absent marker is a no-op.
3. `transaction_descendants(transaction, row)` (below): every document still
   under the row (step 8d.4).

Write phase. Only staged deletes, in this order:

4. Each listed journal entry and its marker.
5. `u/transcript_corrections/{id}`.
6. Each descendant from step 3.
7. The row.

Then the commit. A serialization failure (`Aborted`) reruns the attempt from
step 1, so a retry decides from what is committed then, never from the
previous attempt's reads. Nothing is deleted before the commit. Any failure
answers 500 with the row, its overlay and every journal entry still in place, so the conversation is
still in the server's own list, not only in the app's restored item, and the
retry runs the transaction again. Each read is idempotent: an absent overlay
lists nothing, and an absent entry is skipped. At one user the transaction is
small: `record_change` caps an overlay at 700 000 bytes.

A racing edit cannot strand a copy, and needs no new fence. `record_change` and
`set_undone` read and update the row in their own transactions, and the delete
transaction deletes it, so the adapter commits one and fails the other with a
serialization error (`Aborted`), which each retries. An edit that commits
first is in the overlay that the delete transaction reads on its retry. An
edit that retries after the delete finds no row: `edit_user_segment` returns
`not_found` (291) and writes nothing.

The descendant read is one port seam, `database/_client.py::transaction_descendants(transaction, document_ref)`.
It is a read and belongs to the read phase. Under the adapter it is one range
read on the `documents` primary key, `path >= '{doc}/' AND path < '{doc}0'`
(`0` is the code point after `/`), run on the Aurora connection that the
adapter's `begin_transaction` bound to the SDK transaction's id
(`transaction._id`), so it is inside the same `SERIALIZABLE` transaction as
the SDK reads and the commit. It returns `DocumentReference`s for the write
phase to delete. The seam takes its transaction id from
`_helpers.get_transaction_id(transaction)`, so a descendant read after a
staged delete raises `ReadAfterWriteError` exactly as an SDK document read
would ("Transaction order"). The key column
uses `COLLATE "C"`, so the range is byte order, and serializable isolation locks the range. A child writer that reads the
parent in its own transaction, which is the case upstream's second sweep
exists for (`conversations.py:2625-2628`), is serialized against it: either
its child is in the range, or it retries and finds no parent. A child written
without reading the parent after the commit is outside this fence, as it is
outside upstream's second sweep. That is upstream's exposure, unchanged by the
port, and it is not a cleanup step that can fail.

**Inherited best-effort steps.** These run after the survivor's row is
deleted, or after the rows they key from are deleted, and no record owes a
retry of them. Each is kept as upstream wrote it because in the port it can
leave no stored content behind:

| Step | Can leave behind | Why that is nothing in the port |
| --- | --- | --- |
| 5, per-item `_purge_proactivity_source` after the action-item batch commit (`database/action_items.py:1713`), and the same post-commit purge in every other action-item delete | A `u/proactivity_items` row keyed to a deleted item, with `content` | No port path creates one (step 8d.3) |
| 8d.2, people-stats generation bump | Stale cache entries | Valkey only; they expire by TTL |
| 8d.3, `purge_source_items` for the survivor | As step 5 | As step 5 |
| After 8d.1, `stop_quiet_check_for_conversation` | A `listen_quiet_check` scheduling row for the id | Fail-open (`quiet_check_retirement.py:105`, 130-134). The row holds ids, timing and status, no transcript (`database/conversation_quiet_checks.py:114-123`), and when it fires on the missing conversation it settles as `missing_conversation` (198) |
| 8d.5, Typesense hook | A search document | `TYPESENSE_HOST` is unset |
| Folder count refresh | A stale count | Derived, recomputed on the next folder write |

A guard keeps the first and third rows true. A static import-closure test,
beside the runtime-image contract tests, asserts that `database.proactivity.claim_item`
is not reachable from `main.py` or `pusher/main.py`. A card that deploys a
proactivity producer, or sets `TYPESENSE_HOST`, fails that test or this table,
and must first move those purges ahead of the row delete or give them a
record that owes the retry.

Rejected: short-circuiting steps 2a and 8c when `BUCKET_BATCH_PIPELINE` or
`BUCKET_OBJECT_LAKE` is unset. Their rows are Firestore rows that can exist
without the bucket, and upstream keeps both purges running for that reason. A
no-op would also make a later enablement inherit an erasure that skips them. At
one user the cost is 21 empty indexed queries and one 128-delete batch for
the conversation and for each donor.

**Adapter requirements this chain adds.** Equality `FieldFilter` with
`start_after` and `limit`, two range filters on one field, a transactional
`create`, `list_collection_ids` under a document, and a batch delete of absent
documents. All are in the RPC list under "Adapter shape". The final
transaction of step 8d.1 also needs the port seam `transaction_descendants`, a
primary-key range read inside a `SERIALIZABLE` transaction, which needs the
`path` key column declared `COLLATE "C"`, bound to the SDK transaction's
id, and called in the read phase. The merge job fence needs the S3 adapter's
per-key lock transaction to read one `documents` row `FOR SHARE` and decode
it with the document adapter's value codec. Each queried field
also needs an expression index: `owner_key` and `owner_id` on the batch
collections, and `key` on `lake_upload_candidates`.

**Sibling paths that reuse the chain:**

- Merge (`POST /v1/conversations/merge`): the job deletes each top-level
  source with `_delete_conversation_and_related_data(source, merged_into=new)`
  (`merge_conversations.py:464`), and recovery replays it through
  `delete_merged_source` (1194-1196). Upstream gives that source neither the
  donor branch's strictness nor a tombstone. Its action-item and photo
  failures are logged (1045-1048, 1071-1075), so a source action-item outage
  lets the job complete with the source's items left behind. And no call
  writes its tombstone: `record_deletion` in the helper targets only the
  source's own `sync_merged_from` donors (952-955), and the merge seal
  (`review_overlay_merge.py:153-160`) only marks the source row
  (`transcript_corrections_moved_to`) before the raw hard delete.

  **Port change: the top-level source takes the donor branch, fence first.**
  At both entry points, the job loop and `delete_merged_source`, each source
  runs:

  1. `record_deletion(uid, source, merge_custody=(job_id, epoch))`,
     unwrapped, so any failure raises (steps 2 and 2a: the tombstone
     `u/deleted_conversations/{source}`, the staged chunk purge and the
     batch purge). This is the source's fence and its custody transaction
     (item 6 of the processing obligation, "Custody of the sources"). It
     commits before any destructive step of that source, and it creates
     the tombstone only together with the job's `retired_sources` entry
     for the source. A replay of the job's own entry writes nothing but
     the lease renewal. A tombstone the job did not write cedes the
     source to the delete that wrote it, and steps 2 and the settle do
     not run for it. The call returns `Retired(donor_ids)` for a new
     retirement or a replay, where `donor_ids` is the `list[str]` stored
     in the job's entry (possibly empty), or `Ceded`.
  2. `_delete_conversation_and_related_data(source, merged_into=new,
     retired_donor_ids=donor_ids)`, which
     is strict because `merged_into` is set ("Donor branch"): retraction,
     action items, photos and the audio purge raise, `delete_vector` is
     logged (Pinecone cut), then
     `delete_conversation_with_sync_sources(source, merged_into=new,
     retired_donor_ids=donor_ids)` purges
     the source's own donors under the strict branch and runs the source's
     `delete_conversation`. **Port change:** `retired_donor_ids` is a new
     keyword of `delete_merged_source`, `_delete_conversation_and_related_data`
     and `delete_conversation_with_sync_sources`, typed
     `Optional[Sequence[str]]` and passed down unchanged. It is a donor
     list, never a row: the existing `conversation_row` keyword stays
     `Optional[Mapping]`, keeps its one caller (the lake purge's raw
     inventory), and the merge path never passes it. When
     `retired_donor_ids` is not `None`, the helper still reads the live
     row as upstream does (`get_conversation(...) or {}`, so `{}` when
     the row is gone) and keeps that mapping for `folder_id` and
     `record_survivor_deleted`, and it walks the order-preserving union
     of `retired_donor_ids` followed by the live row's
     `sync_merged_from`, deduplicated, instead of `sync_merged_from`
     alone. An empty list is a value, not an absence: it never selects
     the upstream fallback, and with the row gone the walk is empty. With
     the row gone, `{}` has no `folder_id`, so the folder count refresh
     is skipped (the delete that removed the row ran it with the live
     row, and it is a best-effort derived count, "Inherited best-effort
     steps"), and `survivor_age_bucket({})` returns `None`, so the
     survivor metric is not counted twice
     (`utils/conversations/smart_merge_audit.py:38-47`). When
     `retired_donor_ids` is `None` (every non-merge caller), the helper
     selects donors exactly as upstream does, from `sync_merged_from`
     alone. Only that selection matches upstream: a donor failure still
     raises, with or without `cascade` ("Donor branch"). The source's
     `delete_conversation` includes 8d.1's final transaction, which
     erases the source's stale overlay and keeps the journal entries the
     merge moved to the new conversation. It does not call steps 7 or 8c.

  The fence must follow the seal. `renew` with a phase
  (`database/conversation_merge_jobs.py:147-169`) and `admit` (59-63) refuse a
  job whose source has a tombstone, so a tombstone written during
  `preparing`, `target_started` or `source_retraction` would fail the merge's
  own next checkpoint and leave it to rollback. `transfer` commits the seal
  (`phase='source_cleanup'`, `review_overlay_merge.py:52-54`) or raises; it
  has no other return (121-122, 164-165), and it runs before the source loop
  (`merge_conversations.py:428-437`). After the seal the job renews only
  without a phase (the 30 s heartbeat and `checkpoint()` in the loop), and
  `begin_recovery` sends a sealed job to `resume_cleanup`
  (`conversation_merge_jobs.py:216-235`), never to rollback. So a
  tombstoned source is never released, and a rollback before the seal finds
  no source tombstone.

  Any failure from step 1 or 2 raises out of the job, which then answers
  `recovery_pending`, not `completed`, and `dispatch_merge_completed` does
  not run. `reconcile` answers `cleanup_requeued`, and the resumed run's
  `continue_sealed_merge` first settles the seal's processing obligation
  ("Merge rollback") and then runs the source loop of
  `resume_source_cleanup` (`merge_conversations_job.py:105-123`), which
  walks `job['conversation_ids']`:

  Each listed source goes through step 1's custody transaction first,
  whether or not its row exists. It decides from the job's own
  `retired_sources` entry, never from the tombstone alone: a source the
  job retired is a replay, a source with no entry and no tombstone is a
  new retirement, and a source with no entry and a tombstone is ceded to
  the delete that wrote it, so nothing below runs for it and it is not
  settled. For a source the job retired:

  - Row present: it checks the `merge_job_id` and
    `transcript_corrections_moved_to` binding, as upstream does, and replays
    `delete_merged_source(owner, cid, target, retired_donor_ids=donor_ids)`,
    which runs step 2 again with the donor list from the custody call's
    `Retired(donor_ids)`.
  - Row gone: upstream skips the source (`if source is None: continue`,
    117-118), so a failure after the source's row delete was never retried.
    **Port change:** it runs the same strict tail with the same call,
    `delete_merged_source(owner, cid, target, retired_donor_ids=donor_ids)`,
    where `donor_ids` is the `list[str]` the custody commit stored in
    `job['retired_sources'][cid]`. The list travels only as
    `retired_donor_ids` (step 2), never as `conversation_row`, whose
    consumer reads `.get('sync_merged_from')` and `.get('folder_id')`
    from a mapping (`merge_conversations.py:929-975`). Then it records the
    source in the job's `cleanup_settled` and continues. A missing row
    shows only that some delete removed it, not which steps ran first: the
    job's own tail removes it last, but a user's `DELETE` of the source
    that met the job's tombstone (`AlreadyExists`, kept) removes it
    without the merge's retraction, action-item and audio steps when it
    does not cascade. So the job never runs a cheaper tail on that
    evidence. Every step of `_delete_conversation_and_related_data`
    works without the row: memory retraction and the action-item query
    key on the conversation id, `photos` is streamed under the id, the
    audio purge works by prefix (`utils/other/storage.py:1245-1269`), the
    stored donor list stands in for the absent row's `sync_merged_from`
    (the union in step 2 with an empty live row), and deleting
    an absent row is a no-op. A rerun after the job's own tail finished
    finds nothing to retract or delete. The tail needs no binding check:
    the id came from the job's own record, and the source's tombstone
    fences the late writers that check it (`archive_capture_bytes`, the
    lake fence, `admit` and `renew`). It does not refuse an ordinary row
    write, and none is needed: after the seal no merge writer targets a
    source id.

  The job record is the retry authority until every source settles, and
  after five attempts `begin_recovery` dead-letters it for manual recovery
  (`conversation_merge_jobs.py:216-226`), with one port exception. A source
  whose tombstone the job itself committed is listed in the job's
  `retired_sources` (never one whose tombstone another delete wrote, which
  the job cedes), and one whose strict tail has finished is listed in
  `cleanup_settled` ("Custody of the sources", item 6 of the processing
  obligation). While `retired_sources` names an id that `cleanup_settled`
  does not, the cap does not apply: `begin_recovery` requeues the job as
  for any `source_cleanup` attempt (`reconcile_after_at = now + LEASE`,
  600 s), without a limit, as its rollback branch already does (237-249).
  A committed tombstone is an irreversible decision to erase that source,
  and manual recovery cannot undo it; dead-lettering would leave the
  erasure owed with no runner. From the fifth attempt on, `begin_recovery`
  logs `merge_retired_source_tail_owed` with the job id and attempt count,
  and the metric-filter alarm `omi-merge-retired-source-tail-stuck`
  (Hosting) fires on it. The uncapped retry assumes the tail's input is
  well formed, so the tail takes the stored entry only as a typed donor
  list (`retired_donor_ids`, step 2), and the "Row gone" control and its
  empty-list variant settle a replay in tests; a tail that fails the same
  way on every run is what the alarm surfaces. The cap still dead-letters a job whose owed set is
  empty, which leaves only untombstoned sources, each intact. Recovery reaches
  `resume_source_cleanup` through `reconcile` and the in-process dispatcher
  ("Durable finalization"). Before the deletes, the job copies each source's
  chunks into the new conversation's `chunks/` prefix
  (`merge_conversations.py:741`). Those keys are absent, so each copy is a
  CopyObject create with `IfNoneMatch: *` and its own fresh `omi-generation`,
  and each carries the merge job fence (see "Copy to another key"). The
  sources' tombstones stay.
- Merge rollback (`cleanup_failed_merge_target`, `merge_conversations.py:1110-1144`),
  which `reconcile` runs for an unsealed job (`merge_conversations_job.py:89-99`).
  Upstream has two gaps. First, the helper returns `True` after logging any
  photo, audio, vector or row-delete failure, and never deletes the target's
  action items, which `reprocess` can write (`process_conversation.py:2127`).
  Second, `reconcile` calls it only when `target.get().exists` (94), and
  otherwise goes straight to `finish_recovery`. But the worker writes target
  state before the target row exists: after `checkpoint('target_started')`
  (300) it copies every source chunk into `chunks/{uid}/{merge_target_id}/`
  (307, 741), and it creates the provisional row only at 385. A copy fault
  after earlier copies, a failed row write, or a worker that stops between
  the two leaves copied user audio under a target id with no row, and
  `reconcile` then finishes the job record, the only handle that names that
  id. Row presence is not evidence of which target effects exist.

  **Port change: cleanup is keyed by the job-owned id, never by the row.**

  1. `reconcile` drops the `exists` gate and always calls
     `cleanup_failed_merge_target(uid, job['merge_target_id'])`. Every step
     works for a missing row: memory retraction and the action-item query
     key on the conversation id, the `photos` subcollection is streamed
     under the id (a subcollection outlives its parent in Firestore and in
     the adapter's `documents` table), the audio purge works by prefix
     (`utils/other/storage.py:1245-1269`), and deleting an absent row is a
     no-op. For a job that never reached `target_started` every step finds
     nothing and the helper returns `True`.
  2. The helper is strict. After the retraction it reads and deletes the
     target's action items, then deletes photos, audio and the row, in that
     order, and returns `False` on any failure. The vector delete stays
     logged (Pinecone cut). On `False`, `reconcile` answers
     `cleanup_pending` and does not call `finish_recovery`: the job keeps
     `phase='recovering'`, its sources stay `merging` and bound to it, and
     `begin_recovery`'s rollback branch (`conversation_merge_jobs.py:237-249`,
     no attempt cap) takes it again once `reconcile_after_at` passes. Recovery
     finishes only after one attempt in which every step returned without
     error, not when the row is found absent.
  3. Outstanding write authority. Rollback runs only after `begin_recovery`
     has committed a new `lease_epoch` with `phase='recovering'`, which
     every later `checkpoint` and `renew` of the old worker refuses (`owned`,
     126-134). The old worker can still be between two checkpoints, so each
     of its pre-seal target writes is fenced on the job document itself:
     - every chunk copy, by the merge job fence of "Copy to another key"
       (a share lock on the job document, held across the S3 call). The
       fence stops a copy from starting after recovery's commit. It does not
       settle a copy that started before it and whose response was lost:
       S3 may still complete that copy later. The rollback therefore records
       the target's prefixes in the erased-prefix ledger before it lists
       them, and the late-object reaper deletes any object that lands under
       them afterwards, or the ledger sweep does if its
       notification is lost ("S3 writes whose outcome is unknown");
     - the provisional row (385) and its photos (401,
       `store_conversation_photos`, already one transaction) become one
       transaction. Its read phase reads the job document and checks
       `owned`; its write phase renews the lease as `renew` without a phase
       does and creates the row and the photos. Because it writes the job
       document, it conflicts with `begin_recovery`'s write: if recovery
       committed first, this transaction aborts, rereads, and raises
       `MergeLeaseLost` with nothing written; if it committed first,
       recovery retries and its cleanup finds the row and photos.
     - the processor. Upstream runs step 8 (`process_conversation` under
       `processing_admission_guard` with `reprocess`, or
       `lifecycle_service.complete` without it, `merge_conversations.py:403-423`)
       before `transfer` seals the job (425-437). That processor has no
       job authority at all. With `reprocess`, which the app always sends
       (`conversations.dart:1485-1495`), it commits the target as
       `completed` (`process_conversation.py:2902-2959`) and only then
       extracts memories and writes action items, inline or queued on
       `postprocess_executor` (3127-3150). `create_documents` checks the
       account generation, not the merge epoch or the target's status
       (`database/action_items.py:1474-1505`). Its heartbeat renews
       `processing_admitted_at` only while the row is `processing`
       (`conversation_finalization_jobs.py:3134-3152`) and stops for good
       on one renewal error (`lifecycle.py:496-508`) while the processor
       runs on. A fresh-lease check in the rollback helper is a liveness
       observation, not a fence: it cannot see the derived-effects tail
       after the `completed` commit, a queued action-item write, or a live
       processor whose heartbeat died.

       **Port change: step 8 runs after the seal.** The worker calls
       `transfer` (the seal) directly after the provisional row and photo
       transaction, and step 8 runs only once `transfer` has returned,
       inside the sealed continuation below. `transfer`
       does not depend on step 8: it reads the target's transcript, which
       step 8 does not rewrite, and the placements computed at step 2. A
       sealed job is never rolled back (`begin_recovery` sends it to
       `resume_cleanup`, `conversation_merge_jobs.py:216-235`), so every
       processor effect, including the post-`completed` tail and any queued
       write, lands on a conversation the job keeps, and none can land
       under a rollback. The rollback helper loses its fresh-lease deferral
       and reads no lease. Step 8 now sees the moved correction overlay on the
       target. That is the state of any reprocess of a corrected
       conversation: the persist payload (`_normal_persist_payload`,
       `process_conversation.py:2363-2392`) is the `Conversation` model,
       which has no overlay field, and the persist path keeps the exact
       committed transcript blob of a row with `has_transcript_corrections`
       (`_reapply_current_manual_assignments`, `database/conversations.py:863-869`,
       called from `persist_processing_result_with_lifecycle` at 1518), so
       the moved anchors stay valid. `enqueue_conversation_artifact_build`
       (389-397) stays before the seal and is not called, because
       `AUDIO_MERGE_DISPATCH_MODE` is unset (`utils/cloud_tasks.py:162-163`).

       **Port change: the seal records a processing obligation, and every
       sealed run settles it before any source is deleted.** Upstream ran
       step 8 before the seal, so a sealed job never owed it. In the port
       the seal comes first, and a stop between the seal's commit
       (`phase='source_cleanup'`) and step 8 would reach upstream's
       `resume_source_cleanup` (`merge_conversations_job.py:105-123`, chosen
       by `run` at 43-52), which deletes the sources and dispatches
       completion without step 8. The crash-orphan sweep is not a
       substitute. `_complete_orphan_conversation_txn` writes only
       `status='completed'` and a deterministic title
       (`conversation_processing_recovery.py:155-181`), with no summary,
       memories or action items, and the sweep skips discarded rows
       (`conversation_finalization_jobs.py:2782-2786`). A discarded target
       is a real case: `validate_merge_compatibility` admits completed
       discarded sources (`merge_conversations.py:185-194`), and
       all-discarded sources give a discarded target (333). Upstream's
       `lifecycle_service.complete` (`lifecycle.py:408-422`) cannot close
       that target either: both of its claims go through
       `_conversation_claim_matches`, which refuses a discarded row unless
       `allow_discarded` is set (`database/conversations.py:3003-3009`), and
       the `processing` claim does not set it. The app swaps the merged
       conversation in for its sources only once it reads it as
       `completed` (`conversation_provider.dart:2257-2263`), so a target
       left in `processing` never replaces them.

       1. Record. `seal()` writes, in the seal's own commit,
          `target_processing='pending'` on the job document, and on the
          target it replaces `merge_target_pending` with
          `merge_processing_job=<job_id>`.
       2. One continuation. `continue_sealed_merge(job)` (new, in
          `merge_conversations_job.py`) is the only code that runs after the
          seal. The worker calls it once `transfer` returns, and `run` calls
          it for a job claimed in `source_cleanup`, where upstream calls
          `resume_source_cleanup`. It runs, in order: settle processing
          (step 3), the held created webhooks collected in this run, the
          source loop of `resume_source_cleanup` with its port changes
          ("Sibling paths that reuse the chain"), and
          `dispatch_merge_completed`. While `target_processing` is
          `pending` or `running` no source is deleted and no completion
          is sent. A settle that ends at `target_deleted` runs only item
          6's drain, which finishes the strict tail of every source the
          job's own `retired_sources` lists, cedes a source whose
          tombstone another delete wrote without running any tail for
          it, and touches no other source, and then
          ends the job: no webhook, no new source retirement and no
          completion (item 6).
       3. Settle processing. The target's `processing_admitted_at` cannot
          say whether a processor is running: `create_processing_conversation`
          stamps it when the provisional row is created
          (`lifecycle.py:176-187`), before the seal and before any step 8.
          A freshness check on it alone would defer every ordinary merge on
          its first continuation, and with the 10-minute merge lease
          (`conversation_merge_jobs.py:21`) against the 15-minute orphan
          cutoff (`DEFAULT_ORPHAN_RECONCILE_STALE_SECONDS`,
          `conversation_finalization_jobs.py:91`) its first recovery too. So
          each step 8 run is a claimed attempt, recorded on the job before
          it starts, and only a renewal made after that claim counts as a
          live processor. After a `checkpoint`, the continuation reads the
          job and the target and acts on what it finds:
          - `target_processing` is `settled` or `degraded`: nothing to
            settle; the source loop runs under item 6's custody check.
          - The target is deleted: the job carries `target_deleted_at`
            (item 6), the target row is absent or `deleted`, or
            `u/deleted_conversations/{merge_target_id}` exists. The user
            deleted the merged conversation after the seal, an ordinary
            delete of a kept conversation, and the job can no longer
            retire anything new. Step 8 does not run, and the job goes
            to item 6's target-deleted outcome, which first drains the
            cleanup of the sources already retired and then ends the job
            without success. This case is checked first, whatever
            `target_processing` holds, and it never skips the drain.
          - `target_processing` is `pending` and the target is
            `processing`: no attempt was ever claimed,
            whatever the stub's timestamp says. It claims one and runs step
            8 at once. A first continuation from the worker therefore never
            defers, and neither does a recovery after a stop between the
            seal and the claim.
          - `target_processing` is `running` and the target is `processing`:
            an earlier run claimed an attempt. It defers only if that
            attempt is live: `processing_admitted_at` is later than the
            attempt's `started_at`, so the attempt's admission heartbeat
            (`lifecycle.py:511`) renewed it at least once, and it is younger
            than twice the renewal interval
            (`_processing_lease_renewal_interval()`, `lifecycle.py:473-482`,
            225 s by default, so 450 s). Then it raises
            `MergeProcessingInFlight`, the run answers `recovery_pending`,
            nothing is deleted, and the job comes due again. A recovery
            comes at the earliest one merge lease (600 s) after the old
            worker's last renewal, longer than that window, so an attempt
            that crashed before or after its first renewal reads as dead on
            the first recovery and is claimed again. The deferral stops one
            live processor from being paid for twice. It is not an erasure
            fence; nothing of the target is erased after the seal.
          - `target_processing` is `running`, the target is `processing`
            and the attempt is not live: it claims a new attempt and runs
            step 8. If the old processor was in fact alive with a dead
            heartbeat (`lifecycle.py:496-508`), both runs may write derived
            memories and action items to the kept target, as two
            concurrent reprocesses do upstream; nothing is erased.
          - The target is `completed` or `failed`: a step 8 committed before
            the stop, and it does not run again. The stopped worker's tail
            after that commit (memory extraction, queued action items) may
            be lost, which is upstream's exposure for every processor that
            stops after its terminal commit. The transcript stays on the
            target, so `POST /v1/conversations/{id}/reprocess` recovers it.

          Claim. One transaction reads the job (`owned` at its epoch) and
          the target, and writes on the job `target_processing='running'`
          and `processing_attempt={'epoch': <lease_epoch>, 'started_at':
          <now>}`, with the lease renewal. `started_at` and
          `processing_admitted_at` come from the same clock, the backend
          task's, because the port runs one task. Run. Step 8 runs as
          upstream does, on the target as `conversations_db.get_conversation`
          returns it with its photos: with `job['reprocess']`,
          `process_conversation` under
          `processing_admission_guard(rollback_on_failure=False)`, falling
          back to `complete` on an exception; without it, `complete`. No
          step 8 has committed a result when an attempt is claimed, and the
          processor's memory and action-item writes come only after that
          commit (`process_conversation.py:2902-2959`, 3127-3150).

          If the target is still `processing` after that (a discarded
          target that `complete` refused, or a processor that returned
          without a terminal commit), it closes it with the new
          `lifecycle_service.complete_merge_target`, which claims
          `processing` to `completed` with `allow_discarded=True`, as
          `complete`'s `merging` claim already does, and so keeps a
          discarded verdict. It then calls `record_fallback(component='other',
          from_mode='conversation_merge', to_mode='complete_without_processing',
          reason='other', outcome='degraded')`. Last, one settle transaction
          reads the job (`owned` at its epoch) and the target, refuses
          unless the target is `completed` or `failed` (a deleted target
          goes to item 6 instead), and writes
          `target_processing='settled'`, or `'degraded'` when either
          fallback ran, with the lease renewal on the job. It keeps
          `merge_processing_job` on the target, which now also marks it
          as the holder the job's sources depend on (item 6), until the
          job ends. Any failure raises, the run answers
          `recovery_pending`, and the next run settles again.
       4. `finish` (`conversation_merge_jobs.py:182-194`) also refuses a job
          whose `target_processing` is `pending` or `running`, so no path
          marks the job `completed` while processing is owed, and a job
          with an id in `conversation_ids` that neither `cleanup_settled`
          nor `ceded_sources` lists, so no path marks it `completed`
          while a source's cleanup is owed. The target-deleted dead-letter
          (item 6) likewise refuses while `retired_sources` names an id
          that `cleanup_settled` does not.
       5. The crash-orphan sweep yields to the obligation.
          `get_stale_processing_orphan_candidates` and
          `_complete_orphan_conversation_txn` skip a row whose
          `merge_processing_job` names a job that is not terminal, read as
          `_has_active_processing_job` reads `finalization_job_id`
          (`conversation_processing_recovery.py:18`). Only a job that
          dead-letters after five sealed attempts (`begin_recovery`,
          `conversation_merge_jobs.py:216-226`, manual recovery, with its
          fallback record) leaves the target to the sweep.
       6. Custody of the sources. The seal marks each source
          (`transcript_corrections_moved_to`, `review_overlay_merge.py:110-121`)
          and leaves it bound to the job, but marking is not retiring:
          until a source's tombstone commits, its row, audio and
          correction state are a recoverable copy. Upstream's
          `resume_source_cleanup` keeps them when the survivor is absent
          or `deleted` (`MergeLeaseLost('merge survivor unavailable; retain
          remaining sources')`, `merge_conversations_job.py:111-113`) and
          reaches manual recovery after five attempts. But it checks the
          survivor once, before its loop, so a target delete that lands
          between two sources lets the loop retire the rest against a
          deleted target. Settling step 8 says nothing about this. The
          port keeps the guard and makes it hold at each source:
          - The target's delete marks the job. `record_deletion(uid, cid)`
            (step 2 of the chain) reads the conversation row in its
            tombstone transaction. When the row carries
            `merge_processing_job=J` and J is not terminal, the same
            transaction writes `target_deleted_at=<now>` on J's
            document. That is the delete's first durable effect, so
            every later step of the cascade comes after it. A row
            without the marker costs one more read and nothing else.
          - Each source's retirement checks the job, and only the job's
            own receipt is authority to erase a source. The first commit
            of a source's retirement, its tombstone `create` (step 1 of
            "Sibling paths that reuse the chain"), runs as
            `record_deletion(uid, source, merge_custody=(job_id, epoch))`.
            Its transaction reads the job document and checks `owned` at
            the epoch, then reads the source's entry in the job's
            `retired_sources` map (source id to the `list[str]` of
            that source's donor ids), the source's tombstone
            `u/deleted_conversations/{source}`, and the source row's
            `sync_merged_from`. It decides from the entry first and from
            the tombstone second:
            - Listed in `retired_sources`: this job already decided to
              erase the source, in the commit that created its
              tombstone. It is a replay. It does not check the target,
              writes only the lease renewal, and the retirement runs its
              strict tail to the end whatever the target's state and
              whether or not the source row still exists ("Row present"
              and "Row gone" in "Sibling paths that reuse the chain").
              Refusing here would strand a committed erasure halfway:
              the tombstone fences the source's late writers, but its
              row, audio, photos, action items and memories would stay.
            - Not listed, no tombstone: a new retirement. It refuses
              with `MergeTargetDeleted`, writing nothing, when
              `target_deleted_at` is set, or when the target row it
              reads is absent or `deleted`. Otherwise one commit creates
              the tombstone (steps 2 and 2a as before), adds the source
              to `retired_sources` with the donor ids it read from
              `sync_merged_from` (an empty list when the row is gone),
              and renews the lease. No other commit writes a
              `retired_sources` entry, so an entry exists only if this
              job created that tombstone in the same commit. The donor
              list is read now, while the row exists, for the same
              reason `accept_deletion` reads it
              (`conversation_tombstones.py:84-95`): another delete may
              remove the row before the tail runs.
            - Not listed, tombstone exists: another delete wrote it.
              After the seal that is a user's `DELETE` of the source,
              with the scope that request chose. The route defaults
              `cascade` to false and writes the same tombstone before it
              branches on `cascade` (`routers/conversations.py:1436-1445`,
              1577), the tombstone carries identity only, with no scope
              and no owner (`conversation_tombstones.py:47-54`), and a
              non-cascade delete keeps the conversation's memories and
              action items by design (`docs/memory/domain_model.md`,
              "Delete / privacy matrix") and its audio (no
              `delete_privacy_conversation_audio` task outside the
              `if cascade:` branch, `routers/conversations.py:1581-1640`). So the tombstone
              is no grant of the merge's broader erasure. The job never
              adopts it: one owned transaction adds the source to the
              job's `ceded_sources` with the lease renewal, and the job
              runs no tail for that source, never lists it in
              `retired_sources` or `cleanup_settled`, and leaves its
              erasure to the delete that wrote the tombstone, which the
              user's retry of that request carries to that request's
              scope ("Retry authority"). The rule is the same whether
              the target is live or deleted: a live target already
              holds the source's content, so the merge is correct
              without erasing the source further.
            The target's delete writes the job document too, so a new
            retirement's commit and the delete conflict on it in the
            adapter's `SERIALIZABLE` transactions: the second to commit
            aborts with `Aborted`, and the SDK retry rereads the job and
            the tombstone. A source tombstone that commits first was
            decided while the target held the source's content, and that
            source's retirement runs to the end. A target delete that
            commits first makes every later new retirement refuse. A
            user's `DELETE` of the source races the new retirement on
            the tombstone document itself: if the user's `create`
            commits first, the job's commit aborts, and its retry finds
            a tombstone with no entry and cedes the source; if the job's
            commit is first, the user's `create` meets `AlreadyExists`,
            keeps the job's tombstone and runs its own steps, and the
            job's tail runs its own scope as well, which it decided
            first.
          - Each source's tail settles on the job. When a source's strict
            tail returns (step 2 of "Sibling paths that reuse the
            chain", in the "Row present" or the "Row gone" branch),
            one owned transaction adds the source to the job's
            `cleanup_settled` with the lease renewal. That transaction
            refuses a source that `retired_sources` does not list, so
            only a tail of this job's own retirement can settle, and
            `cleanup_settled` is always a subset of `retired_sources`.
            The tombstone records a decision; only this entry records
            that the job's cross-store cleanup finished. The tail is idempotent ("Donor
            branch"), so a stop before this commit reruns it. The tail
            does not need the target: `BUCKET_CANONICAL_AUDIO` is unset,
            so `merged_into` only selects the strict branch and is passed
            down (`storage.py:1245-1247`), and 8d.1's transaction skips
            the journal entries the merge moved to the target, which the
            target's own delete already erased (absent entries are
            skipped).
          - Outcome. On `MergeTargetDeleted`, or when step 3 finds the
            target deleted, the run settles in three owned steps.
            1. Mark. One owned transaction writes
               `target_processing='target_deleted'` on the job, which
               stays sealed (`phase='source_cleanup'`) and not terminal,
               so the job record keeps its retry authority.
            2. Drain. The run walks `job['conversation_ids']` in order
               and sends each source through the custody transaction
               above. A source that `retired_sources` lists is a replay:
               unless `cleanup_settled` already lists it, it runs its
               strict tail (the "Row present" or "Row gone" branch, with
               the binding check as there) and then its
               `cleanup_settled` commit. A source with no entry and no
               tombstone refuses with `MergeTargetDeleted` and nothing
               written, and the drain leaves it untouched and moves on.
               A source with no entry and a tombstone is ceded to the
               delete that wrote it, with no tail. Any failure raises, the
               run answers `recovery_pending`, nothing becomes terminal,
               and the job comes due again without an attempt cap while
               the owed set is not empty ("Sibling paths that reuse the
               chain").
            3. End. Only when `cleanup_settled` lists every id in
               `retired_sources`, one owned transaction ends the job and
               removes `merge_processing_job` from the target row if it
               still exists. If every id in `conversation_ids` is in
               `cleanup_settled` or `ceded_sources`, every source was
               either retired while the target held its content or
               deleted by the user's own request, nothing is left for
               manual recovery, and the job's duty is done: `finish`
               records `completed`. Otherwise it writes
               `status='dead_letter'` and
               `failure_code='merge_target_deleted'`, and the run calls
               `record_fallback(component='other',
               from_mode='conversation_merge', to_mode='manual_recovery',
               reason='other', outcome='degraded')` and answers
               `manual_recovery`, the terminal state upstream reaches
               after five refused attempts, reached on the first.
            Either way no held webhook and no `dispatch_merge_completed`
            is sent, so no completion names a target that no longer
            exists (the app's pending-merge watch refetches its list
            instead, `conversation_provider.dart:2202-2236`). Nothing is
            written at the target id; its tombstone stays and its delete
            chain finishes as for any conversation. Every source not yet
            tombstoned keeps its row, `merging` status, binding,
            `chunks/` and `raw-live/` audio, as upstream's dead-letter
            keeps them, for manual recovery. A source retired before the
            delete is erased in full, with the target that held its
            content, as if the user had deleted the merged conversation
            after the merge completed. A ceded source is erased by the
            delete that tombstoned it, to that delete's scope, and no
            further.
          - Deleted after the last source: a delete that lands after
            every source's tombstone committed is the same outcome with
            nothing left to refuse. Tombstones alone do not end the job:
            the drain finishes any tail still owed, and `completed` is
            recorded only once every source is in `cleanup_settled` or
            `ceded_sources`.
          - `finish` removes `merge_processing_job` from the target row
            in its own commit when the row exists.
          - A second merge that names this target as a source would
            retire it while this job still depends on it. `admit` refuses
            a source whose row carries `merge_processing_job` naming a
            job that is not terminal, in the same check and with the
            same `None` it returns for any unavailable source
            (`conversation_merge_jobs.py:47-57`), so the second merge is
            refused until this job ends.

          Rejected alternatives: releasing the remaining sources
          automatically (status back to `completed`, binding and seal
          marks cleared). The seal moved their correction journals to
          the target, which the target's delete erased (8d.1), so a
          released source would show an overlay whose journal and Undo
          no longer exist, and the server cannot tell whether the user
          meant to keep the sources by deleting the merge; upstream's
          manual recovery owns that call. Re-reading the target before
          each source in its own read: the read and the delete's
          tombstone are separate commits on different documents, so a
          delete can land between the check and the source's tombstone.
          Only a write that both commits make orders them.

       Created webhooks are held in memory, as upstream holds them, so a
       stop after a step 8 that is not rerun sends none; upstream loses
       them the same way on a stop after the seal.
     - other writers of the target id. `POST /v1/conversations/merge`
       returns `merged_conversation_id` before the worker runs
       (`routers/conversations.py:2696-2702`), so the app can address the
       provisional row, and every sweep over `conversations` can meet it.
       A check at chosen route shapes misses writers that take ids from a
       body or a query. The bulk move takes its ids from the body, does its
       own deleted and locked checks (`routers/folders.py:201-223`), and
       commits `folder_id`, `folder_user_set` and the folder counts in its
       own batches (`database/folders.py:422-450`). The stale-processing
       sweep finds the provisional row, which is `processing` with no
       `finalization_job_id`, and fences only the job binding and the
       admission stamp, so after `stale_after` it would terminalize and
       title a target that a strict rollback is still retrying
       (`conversation_processing_recovery.py:146-180`,
       `conversation_finalization_jobs.py:2782-2796`). And
       `collection_group('conversations')` queries run in a dozen other
       modules. The port therefore enforces the boundary where every one of
       these writes ends, the adapter's `commit`, and keeps the
       route-level answers for a clean status code.

       **Port change: a conversation write fence in the adapter.**

       1. Fence document. `admit` (`conversation_merge_jobs.py:36-89`),
          which mints `merge_target_id`, creates
          `conversation_write_fences/{uid}:{merge_target_id}` in its own
          commit, with `uid`, `conversation_id`, `job_id` and
          `state='pending'`, so the fence exists before any write to the
          target. `seal()` deletes it in the seal's commit.
          `finish_recovery` sets `state='rolled_back'` in the commit that
          dead-letters the job, after a cleanup attempt has emptied the
          target. A `rolled_back` fence is never deleted; the id is never
          minted again. Only these three functions write the collection,
          and a static test fails on any other module that names it.
       2. Check. For every write in a `commit` (create, set, update,
          delete or transform; alone, in a batch or in a transaction) that
          is at a conversation, the adapter reads that conversation's fence
          row `FOR SHARE` in the commit's SQL transaction. A write is at
          conversation `(uid, cid)` when its document path is
          `users/{uid}/conversations/{cid}` or below it, when it is the
          sibling tombstone `users/{uid}/deleted_conversations/{cid}`, or
          when it is the `create` of an `s3_erased_prefixes` row whose data
          names that `uid` and `conversation_id` (the only write that
          collection admits: its rows are immutable, "S3 writes whose
          outcome is unknown"). The sweep's `s3_erased_prefix_sweep`
          state documents name no conversation, so a sweep saving its
          place, backoff or next visit on a row recorded before the fence
          turned `rolled_back` is never refused; it adds no scope, and it
          cannot change any. The last two are the first durable
          effects of every conversation erasure (item 7), so a refused
          erasure stops before it records intent, retracts anything or
          touches S3, not at its final row delete. No row: the write goes ahead. `rolled_back`: the
          commit fails. `pending`: the commit goes ahead only under the
          job's authority (item 3), and otherwise fails. A failed check
          raises `ConversationWriteFenced`, a `FailedPrecondition`, before
          any write of that commit applies, and a handler in `main.py`
          answers it with 409. Callers that catch `GoogleAPICallError` map
          it as they map any precondition failure; whatever they answer,
          nothing was written. Because the check is in `commit`, it covers
          the bulk move's batches, the orphan sweep's transaction, a
          `set(merge=True)` that would recreate a rolled-back row, a
          subcollection write, and any writer added later. Reads are not
          checked. Cost: one primary-key read per write at a conversation
          path.
       3. Authority. The three merge writers of a pending target run inside
          `merge_target_authority(job_id, epoch, role)`, a context variable
          the adapter reads: the row and photo transaction (`worker`),
          `transfer`'s seal (`worker`) and `cleanup_failed_merge_target`
          under recovery (`recovery`). The adapter accepts it only if, in
          the same SQL transaction, the job document read `FOR SHARE` is
          the fence's `job_id` and is, for `worker`, `owned` at `epoch`
          (leased, that epoch, not `recovering`, lease unexpired by the
          database clock), or, for `recovery`, at `phase='recovering'` and
          `lease_epoch=epoch`. An old worker's authority dies with its
          epoch, as its checkpoints do, and no route or sweep holds any.
          The account wipe is the one other erasure that must be able to
          reach a pending target, because it erases everything under the
          uid. `users_db.delete_user_data` and the wipe's purges run inside
          `merge_target_authority(role='account_wipe')`, which the adapter
          accepts at a `pending` or `rolled_back` fence only if
          `account_deletions/{uid}`, read `FOR SHARE` in the same SQL
          transaction, blocks access (`account_deletion_marker_blocks_access`,
          as `admit` and `begin_recovery` read it). In the same read the
          adapter refuses `worker` authority while that marker blocks
          access, so once the wipe has claimed the account no merge worker
          can write the target or seal, and `begin_recovery` already
          answers `account_pending_deletion` for the job.
       4. Order. `FOR SHARE` on the fence row orders every checked commit
          against the seal's delete and `finish_recovery`'s update, which
          lock it for update. A write that commits before the seal met a
          pending fence and so carried authority. One after the seal meets
          no fence and is an ordinary write to a conversation the job
          keeps. One after `rolled_back` is refused for good. The seal also
          refuses a conflicting erasure that reached the target by any
          other path: its transaction reads
          `users/{uid}/deleted_conversations/{merge_target_id}` and, if it
          exists, raises `MergeTargetDeleted` with nothing written, so the
          job rolls back instead of adopting a target that a delete has
          already begun to erase. With item 2 such a tombstone can only
          come from outside the adapter; the check keeps the seal from
          trusting that.
       5. Clean answers at the owners, ahead of the fence:
          - `DELETE /v1/conversations/{id}` does not call the shared
            lookup. Its handler (`routers/conversations.py:1436`) first
            reads the fence row, before the account gate and before
            `record_deletion`: `pending` answers 409 with `Retry-After`
            (the app retries 409, `conversations.dart:331-332`), and
            `rolled_back` answers 404. That read is only for the status
            code. The serialization point is the tombstone `create` in
            `record_deletion` (step 2 of the chain), which item 2 checks
            under the same `FOR SHARE` lock the seal takes for update, so a
            delete racing the seal either commits its tombstone after the
            seal, on a conversation the job keeps, or is refused with
            nothing written.
          - `_get_valid_conversation_by_id` (`routers/conversations.py:178`,
            29 call sites in `routers/`) and the transcript `record_change`
            and `set_undone` (`database/review_transcript_changes.py:29`,
            154) answer 409 for a row that carries `merge_target_pending`.
          - `bulk_move_conversations` answers 409 in its validation loop
            (`routers/folders.py:215-220`) when any listed row carries
            `merge_target_pending`, before any batch. The fence refuses the
            move regardless. A target created between that loop and a
            batch makes the fence refuse that batch; for a list over 450
            ids an earlier batch may have committed, which is upstream's
            outcome for any failed batch in that loop, and the refused one
            writes nothing.
          - The stale-processing sweep: `get_stale_processing_orphan_candidates`
            skips a row that carries `merge_target_pending`, and
            `_complete_orphan_conversation_txn` returns `False` for one, so
            a pending target is never terminalized, titled or stamped by
            the legacy migration. It belongs to the merge job: rollback
            deletes it, or the seal hands it to the processing obligation.
          - Any other sweep meets the fence as a refused row, which the
            sweeps already count and skip (for example
            `services/conversation_finalization.py:560-566`).
       6. After the seal nothing changes: there is no fence row and no
          `merge_target_pending`, and every writer behaves as upstream
          does, except that a delete of the target marks its job
          ("the seal records a processing obligation", item 6). Only the
          orphan sweep, the settle step and `record_deletion` read
          `merge_processing_job`.
       7. Erasure entries. Every retained path that erases a
          conversation's content makes a checked commit (item 2) before
          its first irreversible effect:
          - the cascade survivor: the tombstone `create` in
            `record_deletion` (step 2) precedes `purge_chunks`, the batch
            purge, the prompt-embedding DeleteObject (step 3), memory and
            action-item retraction (steps 4-5), and the ledger rows and S3
            purge (step 6);
          - each donor, in the donor branch and in the lake teardown's
            `_fence_conversation_uploads` (8c): its tombstone create or
            transaction, before its retraction and audio purge;
          - each merge source after the seal: `record_deletion` for the
            source, first, as "Sibling paths that reuse the chain" already
            orders it. A source is never a pending target: `admit` admits
            only `completed` sources, and a pending target is
            `processing`;
          - merge rollback: `cleanup_failed_merge_target` holds `recovery`
            authority, and its ledger rows are checked like any other;
          - the account wipe: `account_wipe` authority (item 3); its
            `{uid}/` ledger rows name no conversation and are not checked.
          `delete_conversation_audio_files` and `record_erased_prefix`
          are also reachable without a tombstone first, for example from
          a test or a future caller; there the ledger row for a
          conversation prefix is itself the checked commit, so no listing
          or delete runs for a pending target without authority.

       S3 writes under the target's prefixes are not adapter commits; the
       precache WAV in `merged/` is one. A write that the rollback's
       listing sees is purged with it, and a later one is deleted by the
       reaper or the ledger sweep, because the rollback records those
       prefixes before it lists them ("S3 writes whose outcome is
       unknown"). A record outside the conversation path that only names
       the id, such as an action item created through its own route with
       `conversation_id` in the body, holds what the client sent, not
       merged content. The rollback's action-item query deletes one written
       before it; one written later names an id that is fenced and never
       becomes a conversation.

     So once recovery's commit is visible, no row or photo for the old epoch
     can land after the purge that follows it, no other writer can write
     under the target's path before a seal or at all after a rollback, no
     delete can record intent for, retract from or purge a pending target
     before it is refused, the seal never adopts a target a delete has
     tombstoned, no processor effect for the target can land before a
     seal, every sealed
     run settles step 8 before it deletes a source, no source is retired
     after the target's delete has committed, no source is erased by the
     merge beyond the scope of a delete that tombstoned it first, and a
     copy whose
     outcome is still unknown is deleted by the reaper or the sweep
     whenever S3 completes it.
- `erase_accepted_conversation` (`conversations.py:1544`): reached only when
  `accepts_conversation_deletes()` is true, so not in the port.
- `routers/developer.py:2521-2530` repeats steps 2 and 8. The `developer`
  router is cut.
- `retract_sync_bridge_source` (`merge_conversations.py:919`) uses
  `retain_capture=True` and returns before photos, audio and the lake.

**Tests** (the conversations card), with the port's environment against the
adapter and moto S3:

- A conversation with memories, two linked action items (one open and dated),
  a staged `from_segments_chunks` row, an owner prompt embedding object, one
  merge donor, and two real manual edits made through
  `PATCH /v1/conversations/{id}/segments/text`, one of them then undone with
  `set_undone`, so the overlay, two journal entries and one Undo marker
  exist. Seed one
  `u/proactivity_items` row with `content` for the conversation, one for the
  donor and one for the open action item. The delete answers 204. Assert that
  the survivor and donor rows and their subcollections, both action items, the
  chunk row, `u/transcript_corrections/{id}`, both `u/review_changes` entries,
  the `u/review_do_not_redo` marker and the embedding object are gone, and that
  each proactivity row remains with no `content`, `state='suppressed'` and
  `terminal_reason='source_deleted'`. Assert that `u/deleted_conversations`
  still holds the survivor's and the donor's tombstones. Assert that no FCM,
  Pinecone, KMS, Typesense or GCS call was made, that the people-stats
  generation key changed in Valkey, and that the batch and lake queries ran
  and returned nothing.
- Late write after the delete: an `archive_capture_bytes` call with
  `custody_schema='audio_custody_v1'` for the survivor's id, and one for the
  donor's, each raise `CaptureDeleted` and leave no `raw-live/` object. A
  second `purge_conversation_lake_objects` call keeps both tombstones.
- The same delete with `BUCKET_BATCH_PIPELINE` and `BUCKET_OBJECT_LAKE` unset,
  and with two seeded rows for the conversation: a `batch_pipeline_prod_jobs`
  row with no object reference, and a `lake_upload_candidates` row with no
  pending attempt whose recorded bucket is a moto bucket holding its object.
  Assert that the delete answers 204, that the batch row is erased, and that
  the candidate's object and row are both gone. This pins that the unset
  buckets do not skip these purges.
- Fault injection, one run each: an adapter `ServiceUnavailable` on the
  `lake_upload_candidates` query answers 503, and on the raw snapshot read
  answers 503. A held gate answers 409 after 20 s. An adapter
  `ServiceUnavailable` on the survivor's `proactivity_items` `source_id` query
  answers 500 with the row already deleted and the tombstone kept, and on the
  item's purge transaction likewise. In both, assert that the second sweep ran
  inside the row's transaction: a child that a stub commits under the
  conversation after the first sweep is gone. A client retry then answers 204 and the seeded item
  ends scrubbed. This pins the best-effort path as far as it goes; nothing
  asserts a retry without the client. A Valkey error on the people-stats bump
  does not change the 204.
- Manual-edit erase fault and restart: make one real edit through
  `PATCH .../segments/text`, then delete with the adapter failing the final
  transaction once at its `u/review_changes` delete. The delete answers 500.
  Assert that the row, `u/transcript_corrections/{id}`, the journal entry and
  the row's `transcript_correction_overlay` are all present, and that nothing
  of the transaction committed. Then discard the app process and its
  provider state, start a fresh backend process on the same database, and read
  `GET /v1/conversations` from it: the conversation is listed by the server,
  not from an optimistic client list. A `DELETE` from that fresh client
  answers 204, and the row, the overlay, the journal entry and every
  descendant are gone while the tombstone remains.
- Read-before-write, pinned SDK: run 8d.1's transaction body through a real
  `firestore_v1.Client` over the in-memory GAPIC stub of "Transaction
  order" (BatchGet answered in reverse request order), seeded with the state that two real edits (one undone) and one late child leave:
  an overlay and a corrections document naming two `change_id`s, two
  `u/review_changes` entries for this conversation, a third entry that a
  merge moved to another conversation, one Undo marker and one descendant.
  The attempt raises nothing, and its staged writes are exactly the deletes of
  the two owned entries, their two markers (one absent), the corrections
  document, the descendant and the row, with every read logged before the
  first staged write. Mutation control: the same body with the journal reads
  moved inside the delete loop, and again with the descendant read moved
  after the overlay delete, each raises the SDK's `ReadAfterWriteError`
  before the stub receives the read. A third control pairs the step-2
  snapshots with the requested ids by position and, against the reversed
  stub, deletes the moved entry: the test fails it. Retry on the
  stub: with an `Aborted` injected on the first commit, the second
  attempt reads again, an edit committed between the two attempts is in its
  delete list, and the route answers 204.
- Racing edit and late child, ordered with latches, no load: (a) an edit
  whose `record_change` transaction is held after its reads and released
  after the delete's first sweep. Whichever commits second gets `Aborted` and
  retries. When the edit commits first, the delete's retried transaction
  erases its overlay and journal entry and answers 204. When the delete
  commits first, the edit answers `not_found` and writes no overlay or
  journal entry. (b) A stub child writer that reads the parent in its
  transaction and commits a child after the first sweep: the child is gone
  after the 204. (c) In both, a reload from a fresh process lists no
  conversation, and the adapter holds no document under its path.
- Merged journals stay with the merge: merge a source holding an edit into a
  new conversation, then let the job delete the source. The source's
  overlay is gone, the moved journal entry remains and names the new
  conversation, and `set_undone` on it still succeeds against the new
  conversation. Deleting the new conversation then erases that entry.
- Survivor audio fault: the scripted S3 stub answers `ServiceUnavailable` once
  on the survivor's `raw-live/` purge. The delete answers 503, and the
  survivor's row, its `sync_merged_from`, its frames and its `chunks/` objects
  in the other bucket are all still there (steps 7 onward did not run). No
  background task was queued. The retry answers 204, and every prefix is
  empty. A drain that never finishes ("Drain" tests) answers 503 the same way.
- Donor faults, one run each, on a survivor with one smart-merge donor that
  `absorb_conversation` created (not a sync bridge), holding `chunks/` and
  `raw-live/` objects: an S3 `ServiceUnavailable` on the donor's `chunks/`
  purge answers 503; an adapter fault on the donor's tombstone `create`, on its
  action-item query and on its `proactivity_items` query each answer 500. In
  each run, assert that the survivor's row and its `sync_merged_from` still
  list the donor, so the conversation is still listed. The retry answers 204,
  both donor prefixes are empty, the donor row is gone, the donor's seeded
  proactivity item is scrubbed, and both tombstones remain. Upstream's
  swallowing branch fails this test: it answers 204 with the donor's objects
  still present.
- A merge job over two sources, one with a sync donor. Assert that each source
  and donor goes through the donor branch, that the source and donor
  tombstones all exist afterwards, and that each copied chunk in the new
  conversation was created with `IfNoneMatch: *` and has an `omi-generation`
  different from its source's. Assert the order from an adapter write log:
  the seal's `phase='source_cleanup'` commit, then each source's tombstone
  `create`, then that source's first destructive write. Faults, one run each:
  - Top-level source action-item failure: an adapter `ServiceUnavailable` on
    one source's `u/action_items` delete. The job returns `recovery_pending`,
    not `completed`, and `dispatch_merge_completed` has not run. Assert that
    the source's tombstone exists and its row is still present with its
    `merge_job_id` binding, and that its items are still there. `reconcile`
    answers `cleanup_requeued`, and the replayed `delete_merged_source`
    keeps the original tombstone (same `deleted_at`), deletes the items and
    the row, and the job completes with one `dispatch_merge_completed`.
    Upstream fails this test: the job completes with the items left behind.
    The same run with the fault on the source's `photos` delete.
  - Source post-row failure: an adapter `ServiceUnavailable` on one source's
    `proactivity_items` query, which runs after that source's row is deleted.
    Before recovery, assert that the source's tombstone exists. The job
    returns `recovery_pending`; `reconcile` answers `cleanup_requeued`;
    `resume_source_cleanup` finds the source row gone, its custody
    transaction finds the job's own `retired_sources` entry and writes only
    the lease renewal (the tombstone keeps its `deleted_at`), and the full
    strict tail reruns keyed by the id. Assert that the source's seeded
    proactivity item ends scrubbed,
    that a later custody `archive_capture_bytes` write for the source's id
    raises `CaptureDeleted`, and that `dispatch_merge_completed` ran once. With upstream's
    `continue` the item keeps its `content`, so the test fails.
  - Unsealed failure: `transfer` raises `ReviewConflict`. No source
    tombstone exists, `reconcile` rolls back, and both sources are released
    and can be merged or deleted again.
  - Rollback fault: in that rollback, an S3 `ServiceUnavailable` on the
    target's `chunks/` purge. `reconcile` answers `cleanup_pending`, the job
    stays due with `phase='recovering'`, and both sources are still
    `merging` and bound to it. The target's action items and photos are
    already gone, because the helper deletes them before the audio, while
    the target row and the unpurged `chunks/` objects are still present. The
    next `reconcile` empties the prefix, deletes the row, and answers
    `rolled_back`, and only then are the sources released.
  - Copy before row: the worker copies both sources' chunks, then the
    adapter fails the provisional row transaction (385) once and the worker
    stops, so no target row exists and `chunks/{uid}/{merge_target_id}/`
    holds the copies. After the lease, the first `reconcile` meets an S3
    `ServiceUnavailable` on that purge: it answers `cleanup_pending`, the
    prefix still lists the copies, the job is still `recovering` and the
    sources are still bound. The next `reconcile` answers `rolled_back`, and
    before its `finish_recovery` commit (a write-log assertion) a listing of
    the prefix, versions included, is empty. Upstream fails this test: its
    first `reconcile` sees no row, skips cleanup, answers `rolled_back` and
    leaves the copies.
  - Outstanding copy, ordered with latches, no load: the worker is held
    inside a fenced copy's lock transaction after the S3 response and before
    its commit. With the lease due, `reconcile`'s `begin_recovery` commit
    waits on the job document until the latch releases; the copy commits,
    then recovery. The worker's next copy raises `MergeLeaseLost`, and the S3
    stub logs no request for it. The rollback purges the copy that landed,
    and the prefix ends empty. A second run holds the worker at the read
    phase of the row transaction instead: recovery commits first, the
    released transaction aborts, rereads, raises `MergeLeaseLost`, and no
    target row or photo is ever written.
  - Lost copy response, ordered with latches, no load: the scripted S3 stub
    accepts one fenced CopyObject, holds the object back, and answers the
    worker with a read timeout, so the lock transaction ends with the
    outcome unknown and the worker stops. With the lease due, `reconcile`
    commits `begin_recovery`, records the target's prefixes in
    `s3_erased_prefixes` (a write-log assertion that each row precedes that
    prefix's first listing), finds the prefix empty, and answers
    `rolled_back`. The stub then materializes the held object and emits its
    `ObjectCreated` event. The reaper deletes that version through the
    adapter, and a versioned listing of the prefix is empty. A second run
    kills the worker inside the copy instead of timing it out, with the same
    result. A third run drops the event: the ledger sweep deletes the
    object on the row's next visit. Controls: an `ObjectCreated` event under a prefix
    with no ledger row (a live conversation's `chunks/`) deletes nothing,
    and with the reaper and the sweep both disabled the late object
    survives, so the test fails without them. Upstream has no ledger and fails the first run.
  - Processor after the seal, write-log order: with `reprocess`, the seal's
    `phase='source_cleanup'` commit and the deletion of the target's
    `merge_target_pending` precede the first write `process_conversation`
    makes and any `lifecycle_service.complete` call. A spy on
    `process_conversation` records no call in any run that stops before the
    seal (the copy-before-row, outstanding-copy and lost-response runs), and
    in each of those no `u/action_items` row and no memory with the
    target's id exists before or after `rolled_back`.
  - Processor tail, ordered with latches, no load: hold the processor (a)
    after its `completed` commit and before `_extract_memories`, (b) before
    a queued `_save_action_items` runs on `postprocess_executor`, and (c)
    with the admission heartbeat's `renew_processing_lease` raising once, so
    the heartbeat stops while the processor runs. In each, stop the job's
    heartbeat so its lease comes due. `begin_recovery` sends the sealed job
    to `resume_cleanup`, never to rollback: the target row stays, the
    released processor's memories and action items land on it and remain,
    and the sources end deleted. No run purges any target prefix. In (c)
    the heartbeat dies before its first renewal, so `processing_admitted_at`
    is never later than the attempt's `started_at`; the resumed run reads
    the attempt as dead, claims a new one and calls `process_conversation`
    a second time (spy), the held first processor is then released, and
    both runs' derived items land on the kept target. Nothing of the
    target is purged and the sources end deleted after the settle.
  - Live attempt, deferral: the heartbeat renews normally (its `wait` is
    driven by the test, renewing at 225 s and 450 s of test clock) while
    the processor is held before its `completed` commit, and the job's own
    lease renewal is stopped. At 600 s `begin_recovery` resumes the job;
    the run finds `target_processing='running'`, a renewal after
    `started_at` and younger than 450 s, answers `recovery_pending` and
    deletes nothing. After the processor is released, the next run
    settles without a second `process_conversation` call.
  - Fresh, uninterrupted merge, the control for the deferral: with
    `reprocess=true` and no clock advance and no stop, the worker's own
    continuation claims an attempt and calls `process_conversation` once,
    inside the same run, records `settled`, deletes the sources and sends
    `dispatch_merge_completed` once. No run answers `recovery_pending`, and
    `reconcile` is never needed. A continuation that defers on the stub's
    fresh `processing_admitted_at` fails this case.
  - Crash before the processor starts, stub not aged: (a) the worker stops
    after the seal commits and before the claim; (b) it stops after the
    claim commits and before `process_conversation` is called. The test
    clock advances only by the merge lease (600 s), so the stub's
    `processing_admitted_at` is still younger than the 900 s orphan
    cutoff. In both, the first recovery run calls `process_conversation`
    once and settles; it does not answer `recovery_pending`.
  - Stop right after the seal, `reprocess=true`: the worker stops after the
    seal commits and before `continue_sealed_merge` starts. The job holds
    `target_processing='pending'` and the target `processing` with
    `merge_processing_job`. The clock advances 600 s, so the admission is
    not stale; the stale-processing sweep, run anyway with its cutoff
    forced to 0, leaves the target alone (its job is not terminal).
    `reconcile` answers `cleanup_requeued`; the resumed run calls
    `process_conversation` once (spy), the target ends `completed` with a
    generated summary, its memories and action items, the job records
    `settled`, and only then are the sources deleted and
    `dispatch_merge_completed` sent once. A write log shows the first
    source delete after the settle commit. Upstream's
    `resume_source_cleanup` fails this test: it deletes the sources and the
    target keeps no summary.
  - Stop around settlement: (a) after `process_conversation`'s `completed`
    commit and before the settle transaction, the resumed run makes no
    `process_conversation` call, records `settled` and deletes the sources;
    (b) after the settle commit and before the first source delete, the
    resumed run makes no call and deletes the sources; (c) with
    `process_conversation` raising, upstream's fallback `complete` runs,
    the job records `degraded`, one fallback record is emitted, and the
    sources are deleted. In every case `finish` refuses while the job holds
    `pending` or `running` (a direct call in the test returns `False`).
  - Target delete versus source custody, ordered with latches, no load.
    Three sources A, B and C. In every run the `DELETE ?cascade=true` on
    the target is the actual route and chain and answers 204 (no fence
    after the seal), and its tombstone transaction writes
    `target_deleted_at` on the job (write log).
    - Before settlement: the worker stops after the seal commits and
      before the claim, and the target is deleted. The recovery run makes
      no `process_conversation` call, records `target_deleted`,
      `status='dead_letter'` and `failure_code='merge_target_deleted'`,
      emits one `manual_recovery` fallback record and answers
      `manual_recovery`. A, B and C keep their rows, `merging` status,
      `merge_job_id` and seal marks, and their `chunks/` and `raw-live/`
      objects; no source tombstone exists; no row exists at the target
      id afterwards (`GET` answers 404); no `dispatch_merge_completed`
      and no created webhook is sent. A settle that requires a terminal
      target row retries forever and fails this case, and one that goes
      on to the source loop deletes the sources and fails it.
    - Before the first source tombstone: the run settles, then is held
      before A's custody transaction while the target is deleted. A's
      `record_deletion` raises `MergeTargetDeleted` with nothing written,
      and the outcome is the one above, with all three sources intact.
    - After partial cleanup: A is retired fully, the loop is held before
      B's custody transaction, and the target is deleted. B's check
      refuses, B and C are intact, A's tombstone stays and its row and
      audio are gone, and the job dead-letters as above.
    - Racing commits: B's custody transaction is latched after it reads
      the job document and before its commit, and the target's
      tombstone transaction runs. (a) Released so that B commits first:
      the delete's transaction aborts on the job document, retries and
      commits; B's retirement runs to the end, and C's check refuses and
      C is intact. (b) Released so that the delete commits first: B's
      commit aborts, its retry reads `target_deleted_at` and refuses, and
      B and C are intact. Neither run ends with a source tombstone
      committed after the target's.
    - Deleted after the last source: the loop retires A, B and C, then
      the target is deleted before `finish`. The job records
      `completed`, and `dispatch_merge_completed` is not sent.
    - Restart after a tombstone, before its tail: A's custody commit
      returns (tombstone written, `retired_sources={A: []}`), and an
      injected stop ends the worker before A's step 2, so no purge,
      retraction or row delete has run. The target is then deleted
      (204, `target_deleted_at` written). The recovery run finds the
      target deleted, writes `target_processing='target_deleted'` and
      drains. A's custody transaction is a replay and does not raise
      (spy). A's tail runs: `GET` on A answers 404, the S3 stub lists no
      object or version under A's `chunks/` and `raw-live/` prefixes,
      and A's photos, action items and memories are gone. Then
      `cleanup_settled=[A]`. B's and C's custody transactions raise
      `MergeTargetDeleted`, and the write log shows no tombstone and no
      write for either; their rows, `merging` status, bindings and audio
      are intact. The job ends `dead_letter` with
      `merge_target_deleted`, one `manual_recovery` fallback record is
      emitted, and no webhook or `dispatch_merge_completed` is sent.
      Failing-tail variant: the S3 stub raises on A's audio purge. Each
      run answers `recovery_pending`, the job stays sealed and not
      terminal, and `cleanup_settled` stays empty. The clock is advanced
      through seven recoveries: `begin_recovery` requeues every one,
      never writes `dead_letter`, and logs
      `merge_retired_source_tail_owed` from the fifth on; B and C are
      untouched throughout. The fault is cleared, and the next run
      drains A and ends as above.
    - Restart after the last tombstone, before its tail: A and B are
      retired and in `cleanup_settled`; C's custody commit returns, and
      the worker stops (a) before C's step 2, or (b) after C's
      `delete_conversation` returns and before C's `cleanup_settled`
      commit. The target is then deleted. The recovery run drains C
      only (spy: no tail call for A or B), C's row and audio are gone,
      `cleanup_settled` lists A, B and C, and the job records
      `completed` with no `dispatch_merge_completed`.
    - Ordinary source DELETE, target already deleted: A is retired and
      in `cleanup_settled`; B and C each have a canonical memory, an open
      dated action item, a photo and `chunks/` and `raw-live/` objects.
      The loop is held before B's custody transaction and the target is
      deleted (204, `target_deleted_at` written). Then
      `DELETE /v1/conversations/{B}` with no `cascade` query (false) runs,
      latched right after its `record_deletion` returns (step 2 of the
      chain), so B's tombstone exists and B's row is present. The worker is stopped and the recovery run
      drains. B's custody transaction finds no `retired_sources` entry
      and a tombstone: it adds B to `ceded_sources` and writes nothing
      else (write log). Spies show no `retract_conversation_memories`,
      `delete_action_items_for_conversation`,
      `delete_conversation_audio_files` or `delete_conversation` call for
      B from the job, and B is absent from `retired_sources` and
      `cleanup_settled`. C refuses and is intact. The job ends
      `dead_letter` (C remains) with no completion. The latch is then
      released: the user's delete removes B's screen frames and row, and
      B's memory, action item and `chunks/` and `raw-live/` objects are
      still there afterwards, as a non-cascade delete leaves them. Row-gone variant: the user's
      non-cascade delete of B finishes before the recovery run, and the
      run gives the same result for B (ceded, no tail call, not
      settled, linked data retained).
    - Ordinary source DELETE, target live: same fixture with no target
      delete. B is ceded as above with its linked data retained, A and C
      are retired and settled, and the job records `completed` and sends
      `dispatch_merge_completed` once.
    - Job-owned tombstone control: B carries one sync donor D
      (`sync_merged_from=[D]`, D with a row, a photo and `chunks/`
      objects). B's custody commit returns
      (`retired_sources={A: [], B: [D]}`) and the worker stops before B's
      step 2. The target is deleted. The row-gone state is then set up
      through a fixture seam, not a route. The user's `DELETE` cannot
      produce it with D still stored, because the donor branch is strict
      in both cascade modes ("Donor branch"; see the route variant
      below). The test deletes only the
      `u/conversations/{B}` document through the adapter fixture's raw
      document delete, which runs no donor branch, retraction or purge.
      Before the recovery run, the test asserts that B's tombstone still
      has the job's `deleted_at`, that `GET` on B answers 404, and that
      D's row, D's photo and D's `chunks/` objects are all still present.
      The recovery run takes B's "Row gone" branch as a replay; a spy on
      `delete_conversation_with_sync_sources` records
      `retired_donor_ids=[D]` and `conversation_row=None`, and the run
      raises no `AttributeError`. It runs the full strict tail: B's
      memory is retracted, its action item and photo are gone, its
      reminder cancel is sent, the S3 stub lists no object under B's
      prefixes, and D's tombstone exists, `GET` on D answers 404 and no
      object is listed under D's prefixes. Then B is in
      `cleanup_settled`.
      Route variant, row present: instead of the fixture delete,
      `DELETE /v1/conversations/{B}` with no `cascade` query runs, with
      the S3 stub answering `ServiceUnavailable` once on D's `chunks/`
      purge. Its `create` meets `AlreadyExists` and keeps the job's
      tombstone. D's strict donor branch raises, so the route answers
      503. Then B's row and `sync_merged_from=[D]` are still present,
      and so are D's row and `chunks/` objects. D's photo may already be
      gone, because the donor order deletes photos before the audio. The
      recovery run takes B's row-present replay. The spy records
      `retired_donor_ids=[D]`, and the run ends as in the control above:
      B and D erased, and B in `cleanup_settled`.
      Empty-list variant: B has no donor, so the custody commit stores
      `retired_sources[B]=[]`. B's row is removed through the same
      fixture seam. The same run passes
      `retired_donor_ids=[]`, walks no donor, raises nothing, and puts B
      in `cleanup_settled`, with no donor tombstone or donor delete
      written.
    - Normal sealed-merge control: no delete. Every source is retired,
      the job records `completed`, `merge_processing_job` is removed from
      the target in `finish`'s commit, and `dispatch_merge_completed` is
      sent once with a target the app fetches as `completed`.
    - Re-merge while held: with the loop held before B, a merge naming
      the target and an unrelated conversation is refused by `admit`,
      binds neither, and the held job then completes as in the control.
    Mutation controls: a custody check that reads the target in its own
    transaction instead of writing the job document lets racing run (b)
    retire B after the delete, and a loop that checks the survivor only
    once before it starts (upstream's shape) retires B and C in the
    partial-cleanup run; both fail. Four more for the restart cases: a
    continuation that ends at `target_deleted` before the drain leaves
    A's row and audio in the first restart case; a custody transaction
    that checks `target_deleted_at` before it reads the job's
    `retired_sources` entry refuses A's replay with the same result; an
    end rule that reads tombstones
    (every source tombstoned means `completed`) records `completed` with
    C's row still present in run (a) of the second; and the five-attempt
    cap applied while a tail is owed dead-letters the failing-tail
    variant with A's audio still stored. All four fail. Three more for
    ceded sources: a custody transaction that treats any existing
    tombstone as a replay retracts B's memory and purges B's audio in the
    ordinary-DELETE case; a settle that accepts a source missing from
    `retired_sources` marks B settled in its row-gone variant; and a
    "Row gone" replay that runs only `delete_conversation` settles B in
    the job-owned control with B's memory and audio still stored. All
    three fail. Three more for the donor list: a replay that passes
    `job['retired_sources'][B]` as `conversation_row` raises
    `AttributeError` on `.get('sync_merged_from')` in every run, so B
    never reaches `cleanup_settled` in the job-owned control or in its
    empty-list variant; and a row-gone replay that drops the stored list
    and walks only the absent row's `sync_merged_from` settles B with
    D's row and objects still stored; and a donor branch that logs
    failures when `merged_into` is unset (upstream's shape) answers 204
    in the route variant and deletes B's row while D's `chunks/` objects
    are still stored. All three fail.
  - All-discarded control: two completed discarded sources, run with and
    without `reprocess`, each stopped right after the seal and resumed. The
    target ends `completed` and still `discarded`, the job records
    `settled` or `degraded`, and the stale-processing sweep never selects
    it. With upstream's `complete` alone the target stays `processing`, so
    the case fails without `complete_merge_target`.
  - Pre-seal writes through other owners: with the worker held between the
    row transaction and `transfer`:
    - `PATCH .../segments/text` and `POST .../reprocess` on
      `merged_conversation_id` each answer 409 and write nothing.
    - `DELETE /v1/conversations/{merged_conversation_id}?cascade=true`,
      the actual route and chain, answers 409 with `Retry-After`. The
      write log and the S3 stub's call log show no
      `u/deleted_conversations/{target}` create, no `s3_erased_prefixes`
      row, no `from_segments_chunks` delete, no memory or action-item
      write, and no ListObjectVersions, DeleteObject or HEAD under the
      target's prefixes; the copied `chunks/` objects are all still
      present. With the route's fence read bypassed, `record_deletion`
      raises `ConversationWriteFenced` at the tombstone `create` and
      nothing after it runs, and a direct
      `delete_conversation_audio_files(uid, target)` raises at its first
      `record_erased_prefix` before any listing. A tombstone inserted
      for the target by raw SQL, outside the adapter, makes the released
      worker's seal raise `MergeTargetDeleted`, and the job rolls back
      instead of deleting its sources. Ordering: with the seal's
      transaction latched after it locks the fence row, a concurrent
      `record_deletion` waits on `FOR SHARE`, then commits after the seal
      against no fence, and the ordinary delete chain answers 204 on a
      conversation the job keeps. Account wipe: with the account's
      deletion claimed, `delete_user_data` deletes the pending target's
      row under `account_wipe` authority, and the held worker's next
      authorized write raises.
    - `POST /v1/folders/{folder_id}/conversations/bulk-move` listing the
      target and a normal conversation answers 409 and moves neither, and
      neither `folder_id` nor any folder count changes. With the route's
      validation loop bypassed, the adapter refuses the batch with
      `ConversationWriteFenced` and the write log shows no applied write.
    - The stale-processing sweep, with the target's admission older than
      `stale_after` and a strict rollback failing its first `chunks/`
      purge: no candidate is the target, `_complete_orphan_conversation_txn`
      called on it directly returns `False`, and the row keeps
      `status='processing'` and no title until the rollback deletes it.
    - A raw `set(merge=True)`, a batch update and a `photos` subcollection
      create at the target's path, made with no authority, each raise
      `ConversationWriteFenced`. The same writes under `worker` authority
      at a stale epoch, and under `recovery` authority before
      `begin_recovery`, also raise.

    Recovery rolls back; afterwards the same route calls answer 404 and
    each raw write raises against the `rolled_back` fence. A control runs
    the same writes after a successful seal: the bulk move answers 200 and
    moves the target, the patch and reprocess succeed, the cascade delete
    answers 204 with its full chain, and the sweep may select the target
    once its obligation is settled.
  - Donor-of-source S3 failure: `ServiceUnavailable` on the sync donor's
    `chunks/` purge. The source's row is still present, recovery replays
    `delete_merged_source` for it, and the donor's prefix ends empty.
- Closure guard: the static test in "Inherited best-effort steps" passes on
  the port tree, and fails on a fixture tree in which `main.py` imports
  `utils.proactivity`.

### Playback audio: inline cold build

`AUDIO_MERGE_DISPATCH_MODE` stays unset, which selects `inline`
(`utils/cloud_tasks.py:162-163`). The rejected `cloud_tasks` mode enqueues
`enqueue_conversation_audio_merge` to Cloud Tasks and serves only prebuilt
artifacts (`utils/sync/playback.py:261-336`, 424-445). The port has no Cloud
Tasks. `AUDIO_ARCHIVE_REGIONAL_CACHE_ENABLED` stays unset (false), so
`audio_archive.regional_bucket` (`config/audio_archive.py:97`) returns
`BUCKET_PRIVATE_CLOUD_SYNC` for the merged cache.

Both retained routes first load `u/conversations/{id}` (404 when deleted, 402
when locked, `routers/sync.py:462-505`). Neither route only signs a URL:

- **`POST /precache`** (`precache_audio_files`, `playback.py:157-181`) submits
  one job to `postprocess_executor` and answers `{"status": "started"}` at
  once, or `no_audio`. The job runs `precache_audio_file` for each file on
  `storage_executor`, with at most 4 at a time (`_PRECACHE_FILE_SEM`,
  `storage.py:95`).
- **`GET /urls`** (`_get_audio_urls_inline`, `playback.py:340-406`) asks
  `get_merged_audio_signed_url` for each file. It builds the first file that
  misses inline on the request thread (`caller='sync_urls_first'`) and signs
  it. Every later miss is answered `pending` and built on
  `postprocess_executor`. The response is `{"audio_files": [...]}` with no
  `conversation_audio` and no `poll_after_ms`. The client re-polls every 3 s
  inside its 90 s player budget (`widgets/conversation_bottom_bar.dart:503-509`)
  or 60 s download budget (`services/audio_download_service.dart:36-48`).

The cold build for one file (`get_or_create_merged_audio`,
`storage.py:1645-1741`):

1. **Coalescing.** `coalesce_rebuild` (`utils/other/audio_singleflight.py`,
   `COALESCE` always admitted) joins concurrent builds of the same key in this
   process.
2. **Cache check.** HeadObject `merged/{uid}/{cid}/{file}.wav`. A hit has an
   unexpired `expires_at` in its metadata.
3. **Sources.** `download_audio_chunks_and_merge` (1369) calls
   `list_audio_chunks`. That lists `chunks/{uid}/{cid}/` in
   `BUCKET_PRIVATE_CLOUD_SYNC`, the same prefix in `BUCKET_AUDIO_DERIVED`
   (1203-1210, set and distinct here), and the `raw-live/{uid}/{cid}/` packs
   (`list_packs`, archive `READ` on by default). Each listed key is HEADed by
   the adapter (see "Listings carry no metadata").
4. **Decode.** Bounded downloads, decoded by extension
   (`download_and_decode_chunk_blob`, 1273). `.enc` chunks decrypt with the
   per-uid key derived from `ENCRYPTION_SECRET`. Raw packs go through
   `read_pack`, which checks the `sha256` metadata. The PCM is merged with gap
   fill, then `pcm_to_wav`.
5. **Write.** `_upload_to_cache` runs inline (`COALESCE` admitted). It sets
   metadata `expires_at` (now plus 3 days) and `audio_file_id`, and writes
   inside `owner_storage_write_gate`. On S3 that gate now calls
   `external_write_fence`, which reads `account_deletions/{uid}` and
   `legal_hold_deletion_gates/{uid}` in Aurora. The call has no precondition,
   so it is a create-or-replace (see "Destination state"): on a cold cache the
   HEAD finds no object and the PutObject is sent with `If-None-Match: *`; over
   an expired WAV it is sent with `If-Match` on that WAV's ETag. Either way it
   runs under the per-object lock and gets a fresh `omi-generation`. An upload
   failure is logged, not raised. The signer then finds no object and the file stays
   `pending`.
6. **Sign.** `_get_signed_url` (2284) checks the Valkey URL cache
   (`get_cached_signed_url`), presigns with the task role at the capped
   lifetime (see "Presigned URLs"), and stores the URL with
   `cache_signed_url`.

A build that finds no chunks raises `FileNotFoundError`. `precache_audio_file`
logs it, and the file stays `pending` until the client's budget runs out. The
lifecycle rule on `merged/` (3 days) removes the cache objects that
`expires_at` only stops the code from serving.

**Tests** (the storage card): with an empty `merged/` prefix and seeded
`chunks/` objects (one `.enc`) plus one `raw-live/` pack, `GET /urls` returns
the first file `cached` with a presigned S3 URL. The merged WAV was created by
one PutObject with `If-None-Match: *`, it has `expires_at` and
`omi-generation`, and the URL is in Valkey. The second file
is `pending` and is cached after the executor drains. `POST /precache` on the
same empty cache answers `started`, and afterwards every file's WAV exists.
A second `GET /urls` then answers every file `cached` without listing chunks.
With one WAV's `expires_at` moved into the past, the next `GET /urls` rebuilds
it and replaces it with `If-Match` on the old ETag, and the new object has a
different `omi-generation`.
An account deletion in progress makes the write refuse and leaves the file
`pending`.

### Durable finalization

Upstream has two listen-finalization modes (`backend/docs/listen_finalization_jobs.mdx`,
"Configuration and rollout"). `inline` hands each job to pusher over the live
WebSocket. `cloud_tasks` wakes a dedicated worker through a Cloud Tasks queue.
In both modes the job row in `conversation_finalization_jobs`, with its
`dispatch_generation` and lease epoch, is the source of truth, and the queue
only carries the opaque wake `{job_id, dispatch_generation}`. Every durable
recovery path is gated on the `cloud_tasks` mode or on a configured Cloud Tasks
binding, so `inline` silently disables all of them:

| Recovery path | Gate | Effect in `inline` |
| --- | --- | --- |
| Stale `in_progress` admission, `reconcile_stale_in_progress_conversations` | `services/conversation_finalization.py:124`, mode check | Returns `mode: off`. A content-bearing conversation whose live session died is never finalized |
| Queued and leased job replay, `reconcile_listen_finalization_jobs` | `services/conversation_finalization.py:231-232`, `replay_enabled()` and `is_listen_finalization_tasks_configured()` | Returns before scanning. A queued job whose pusher handoff was lost stays queued |
| Self-heal admission | `services/conversation_selfheal.py:598-607`, `request_finalization(..., require_cloud_tasks=True)` | Raises `FinalizationDispatchUnavailable`, logged as `dispatch_unavailable` |
| Quiet finalization checks | `utils/conversations/quiet_finalization.py:34` (wake) and `:100` (run) | No wake is sent, and a replayed check raises |
| Merge recovery, `merge_conversations_job.reconcile` | `utils/conversations/merge_conversations_job.py:76` calls `enqueue_listen_finalization_job` directly | Raises, because the binding is empty |
| `POST /v1/conversations` | `routers/conversations.py:512` | Takes the legacy synchronous path instead of the exact-ID outbox (`finalize_conversation`, `routers/conversations.py:629`) |

The port therefore keeps the durable design and replaces only the transport.

**Decision.** Add a third mode, `LISTEN_FINALIZATION_DISPATCH_MODE=in_process`.
The backend container runs one bounded asyncio dispatcher. It replaces the
Cloud Tasks hop and keeps every other part of the durable path.

| Seam | Change |
| --- | --- |
| `utils/cloud_tasks.py:328` `is_listen_finalization_dispatch_enabled` | True for `cloud_tasks` or `in_process` |
| `:341` `is_listen_finalization_dispatch_configured`, `:346` `is_listen_finalization_tasks_configured` | In `in_process`, true with no GCP binding. The `cloud_tasks` regex checks are unchanged |
| `:649` `enqueue_listen_finalization_job` | In `in_process`, hands `(job_id, dispatch_generation, schedule_at)` to the dispatcher instead of `enqueue_named_task`. This is the only enqueue seam: live admission (`lifecycle.py:1262`), the reconcilers (`services/conversation_finalization.py:414`), quiet checks (`quiet_finalization.py:37`) and merge recovery (`merge_conversations_job.py:76`) all call it, so none of them changes |
| `routers/conversation_finalization.py:106` `run_listen_finalization_job` | Extract the body after payload parsing into `handle_listen_finalization_wake(job_id, dispatch_generation, retry_count)`, returning the same status and body. The HTTP route keeps calling it. Its OIDC dependency answers 403 when `LISTEN_FINALIZATION_TASKS_HANDLER_URL` is unset (`verify_configured_cloud_tasks_oidc`, `utils/cloud_tasks.py:669`), so the route stays closed on the ALB |
| New `utils/conversations/finalization_dispatcher.py` | A delay heap and an `asyncio.Semaphore(2)`, started from the `main.py` lifespan beside `_periodic_listen_finalization_reconcile` (278). A wake with `schedule_at` waits until that instant. A 2xx result drops the wake. A 409 or 500 re-arms the same wake after 30 s, 60 s, 120 s, then 300 s, until `LISTEN_FINALIZATION_TASKS_MAX_ATTEMPTS` (default 5) is reached. After that the wake is dropped, and the reconcilers own the job. The retry count passed to the handler is the in-memory attempt number. The handler already takes `max(task_retry_count, failed_attempts)` from the job row (`routers/conversation_finalization.py:82`), so a restart that resets the counter does not reset the budget |
| Shutdown | The dispatcher stops taking wakes when lifespan shutdown starts. Wakes still in its heap are lost on purpose, because the reconcilers replay them |
| `scripts/runtime_env_durable_dispatch_contracts.py` | Unchanged. It enforces `cloud_tasks` for `prod` only, and the fork runs `OMI_ENV_STAGE=dev` |

Duplicate wakes are safe for the same reasons they are under Cloud Tasks. The
handler checks `dispatch_generation`, takes the per-job Redis run lock
(`try_acquire_job_run_lock`), and claims a lease epoch in a transaction, so a
wake from the dispatcher and a replay from the reconciler cannot both run one
job.

**Loss bounds.** Producers, the dispatcher and the reconcilers are all in the
backend container. No wake producer runs in pusher.

| Failure | Recovery | Bound |
| --- | --- | --- |
| Wake lost before it runs (container restart, dispatcher crash, attempts exhausted) | The startup drain (`main.py:386`, `_drain_listen_finalization_jobs`) or the periodic reconciler re-enqueues a queued job once it is older than `LISTEN_FINALIZATION_RECONCILE_STALE_SECONDS` (default 300, `database/conversation_finalization_jobs.py:85`) | About 6 minutes: 300 s staleness plus one 60 s tick |
| Container killed while a job holds its lease | The lease expires after `DEFAULT_LEASE_SECONDS=1500` (`database/conversation_finalization_jobs.py:84`), then the reconciler reclaims it with a new epoch | About 26 minutes. This is the same bound Cloud Tasks gives, because its dispatch deadline is also 1500 s |
| Live session lost before admission (backend restart, socket drop) | `reconcile_stale_in_progress_conversations` admits the content-bearing `in_progress` row with `SERVER_RECOVERY` through the 5-minute content-due scan, and its legacy cursor handles markerless rows after `STALE_AFTER` (2 h) | 5 to 6 minutes for indexed rows. 2 hours for markerless rows |
| Quiet check wake lost | `_reconcile_quiet_candidate` (`services/conversation_finalization.py:173`) replays due checks from their indexed due instant | One reconcile tick after the due instant |
| Repeated handler failure | The existing budget: one delayed requeue, then the job row records `dead_letter` | Five attempts, as upstream |
| Aurora data loss | None. The job rows are the record | Out of scope. Aurora backups apply |

No admitted job is lost while Aurora keeps its rows. The cost is latency after
a restart, and the bounds above are the accepted latency.

**Rejected: SQS.** A standard queue plus a DLQ and a long-poll consumer in the
backend container would replace Cloud Tasks one to one. It needs a
15-minute `DelaySeconds` cap with self-deferral for later quiet checks, an
1800 s visibility timeout above the 1500 s deadline, and IAM for five SQS
actions. With one task, the consumer runs in the same container as the
producers and the reconcilers. When that container dies, the queued messages
wait for the same restarted container that the reconcilers would replay from.
SQS therefore adds a service, a DLQ to inspect and an IAM surface without
shortening any bound above. Revisit when the backend runs more than one task,
or finalization moves to its own service. Then the extracted handler is the
SQS consumer's body, and only `enqueue_listen_finalization_job` changes again.
The port's one queue, `omi-s3-object-created`, is not this: its producer is
S3, not the task, so no job row could record its events ("S3 writes whose
outcome is unknown").

**Other paths that call Cloud Tasks directly.** These were checked for the
same gap. None is on the MVP path in `in_process` mode:

- Demand processing: `postpone` and `_wake` call `enqueue_named_task`
  (`utils/conversations/demand_processing.py:92`, `:276`). It stays off
  (`DEMAND_PROCESSING_ENABLED` defaults false, `config/demand_processing.py:12`),
  so `schedule` returns `False` before any wake (`demand_processing.py:116`).
- Enrichment outbox (`utils/enrichment/outbox.py:288`, `:334`): it owns no
  runtime outside `prod` or the Firestore emulator, so it is inert in `dev`.
- Final-pass retry (`utils/conversations/final_pass_retry.py:44`),
  provider-STT wakes (`utils/provider_stt_tasks.py:22`) and quarantine recovery
  (`utils/batch_pipeline/quarantine_recovery.py:715`): batch-pipeline paths
  reached only from the cut sync uploads.
- Account deletion and conversation batch purge: both run in process when
  their Cloud Tasks binding is unset. Account deletion requires Cloud Tasks
  only for `prod` (`validate_account_deletion_dispatch_configuration`,
  `utils/cloud_tasks.py:200`), and the batch purge stays inline without a
  binding (`utils/conversations/deletion_batch_purge.py:54`).
- Cloud Scheduler jobs (`backend/deploy/scheduler/jobs.yaml`): none is on the
  MVP path.

**Tests for the implementation card:**

1. Unit tests beside `tests/unit/test_listen_finalization_cloud_tasks.py`: with
   `in_process` and no GCP binding, the three predicates are true,
   `request_finalization(require_cloud_tasks=True)` admits, and
   `enqueue_listen_finalization_job` reaches the dispatcher, not
   `enqueue_named_task`.
2. Dispatcher tests: `schedule_at` is honoured; 2xx drops the wake; 409 and 500
   re-arm with the stated backoff; wakes stop at the attempt cap; a duplicate
   wake for a leased job gets 409 and does not run the job twice.
3. Reconciler tests extending `test_conversation_finalization_jobs*.py`,
   `test_conversation_quiet_finalization.py` and `test_selfheal_*.py`:
   `reconcile_stale_in_progress_conversations` no longer returns `mode: off`,
   and `reconcile_listen_finalization_jobs` scans and re-enqueues a stale
   queued job in `in_process`.
4. Restart tests in `testing/listen_pusher_stack/`. `Stack` accepts only
   `inline` and `cloud_tasks` today (`run.py:165`), so add `in_process`. Then:
   (a) admit a conversation, call `restart_backend()` (`run.py:444`) before the
   wake runs, and assert the startup drain completes the job; (b) call
   `restart_pusher()` (`run.py:425`) during a session and assert finalization
   still completes; (c) end a live session without admission, restart the
   backend, and assert the stale `in_progress` scan finalizes it. The fixture
   shortens `LISTEN_FINALIZATION_RECONCILE_STALE_SECONDS` to its 30 s floor and
   the reconcile interval.

### Runtime settings

- `OMI_ENV_STAGE=dev`. `utils/env_loader.py:25` accepts only `prod`, `dev`,
  `local` and `offline`, and `utils/sync/stage.py::current_stage` raises when it
  is unset.
  - `prod` makes `validate_account_deletion_dispatch_configuration`
    (`utils/cloud_tasks.py`, called at `main.py:249`) require Cloud Tasks.
  - `local` and `offline` turn GCS writes into no-ops in `utils/other/storage.py`.
  - `dev` costs four effects: it skips Stripe price validation, prefixes sync
    Redis keys and collections with `dev`, turns on stage profiling and parity
    telemetry, and lets `OMI_LLM_GATEWAY_FEATURE_MODE` take effect without the
    prod override. That variable stays unset, so the last effect does not apply.
  - This choice is `UNVERIFIED` until the first deploy boots clean.
- `MEMORY_ENABLED=on`. Memory fails closed when this is unset
  (`config/memory_rollout.py`).
- `MARKETPLACE_APP_REVIEWERS=<owner sub>` for the transcription and processing
  allowance. The chat quota does not honour reviewers, so seed the owner's
  `users/{sub}` document with `subscription.plan=unlimited`,
  `subscription.status=active` and a far-future `current_period_end`.
- `OMI_ROLE` unset, so `app_roles.py` mounts every router role, then prunes the
  cut routers and routes named by `OMI_DISABLED_ROUTERS` and
  `OMI_DISABLED_ROUTES` (see "Cut switches").
- `DIRECTORY_ROUTING_MODE` unset (off), `FAIR_USE_ENABLED=false`,
  `STT_CAP_DISPATCH_ENFORCEMENT=false`.
- `EMBEDDINGS_PROVIDER=bedrock`, so `utils/llm/clients.py` builds
  `_TitanEmbeddings` as the default embeddings client.
- `MODEL_QOS=aws`, so every feature resolves to `bedrock` and `get_llm` takes
  the explicit Bedrock dispatch (see "Managed dispatch: Bedrock before the
  gateway branch"). The startup check refuses to boot if the name does not
  resolve to the `aws` profile.
- `OMI_LLM_GATEWAY_URL`, `OMI_LLM_GATEWAY_SERVICE_TOKEN`,
  `OMI_LLM_GATEWAY_FEATURE_MODE`, `OMI_LLM_CHAT_AGENT_ROUTE` and
  `OMI_BACKGROUND_FLEX_CAPABLE` stay unset. No gateway runs, and the "Direct
  gateway callsites" table shows that no MVP path reaches one.
- `OMI_SHAPED_AGENT_MODE=on`, as upstream prod sets it
  (`charts/backend-listen/prod_omi_backend_listen_values.yaml:399-400`,
  `charts/pusher/prod_omi_pusher_values.yaml:373-374`). With the default
  `off`, `get_conversation_notes` raises before any model call
  (`utils/llm/conversation_processing.py:461-462`), so conversation structure
  fails for every conversation. `on` also makes `POST /v2/messages`, which
  passes `shaped_invocation=True` (`utils/chat_turn.py:664`), run
  `utils/retrieval/shaped_chat.py::run_shaped_chat_stream` through
  `_run_routed_chat_stream` (`agentic.py:1779-1789`, 1394-1395) instead of
  `_run_openai_agent_stream`. Both runners bind through
  `request_options.bind_chat_tools`.
- `TRANSCRIBE_LANGUAGE_OPTIONS` unset, so `multi` sessions with no other
  candidate use `language-code=en-AU`. Listing a second locale turns on
  language identification (see "STT: Amazon Transcribe streaming", Request
  construction).
- `COGNITO_USER_POOL_ID=ap-southeast-4_jA7oAYYrp` and
  `COGNITO_REGION=ap-southeast-4` for the user lookup adapter.
- `REDIS_DB_TLS=true`, `REDIS_DB_HOST` set to the `omi-valkey` primary
  endpoint DNS name, `REDIS_DB_PORT=6379`. `PROACTIVITY_REDIS_HOST` stays
  unset, so proactivity shares that client (see "Valkey: TLS on every
  client").
- `LISTEN_FINALIZATION_DISPATCH_MODE=in_process` (see "Durable finalization").
  `LISTEN_FINALIZATION_REPLAY_ENABLED` stays unset (true,
  `config/listen_finalization.py:6`). `LISTEN_QUIET_FINALIZATION_ENABLED`
  stays unset (true). `LISTEN_FINALIZATION_TASKS_HANDLER_URL`,
  `LISTEN_FINALIZATION_TASKS_QUEUE`, `SYNC_TASKS_PROJECT` and
  `SYNC_TASKS_LOCATION` stay unset, which keeps the Cloud Tasks worker route
  answering 403.
- `DEMAND_PROCESSING_ENABLED` unset (false). Demand processing wakes Cloud
  Tasks directly.
- `LOCAL_PREVIEW_BATCH_ENABLED=false` and `MOBILE_STANDARD_BATCH_ENABLED`
  unset (false, `utils/sync/mobile_standard_batch.py:10`). Both lanes defer the
  live stream and journal audio for the batch upload routes, which are cut.
  `LOCAL_PREVIEW_BATCH_ENABLED` defaults on (`config/cloud_live_stt.py:56`), so
  it must be set.
- `EPISODES_CLIENT_CHANNELS=beta,store`. The default `beta` admits only
  non-production builds (`config/episodes.py:18-25`). Setting both channels
  gives the fork's debug and release builds the same Home episode UI.
  `EPISODES_ENABLED` stays unset (on).
- `AUDIO_MERGE_DISPATCH_MODE` unset (`inline`) and
  `AUDIO_ARCHIVE_REGIONAL_CACHE_ENABLED` unset (false). See "Playback audio:
  inline cold build".
- `BUCKET_CANONICAL_AUDIO` unset, and lifespan startup refuses it set. See
  "Canonical audio: unset for MVP, guard ported".
- `REVIEW_SURFACE_MODE` and `DREAM_AGENT_ENABLED` stay at their defaults (off).
  Their routers are also removed by `OMI_DISABLED_ROUTERS`, so the 404 the
  client reads as "Review off" does not depend on the flag.

### Cut switches

Every cut feature is disabled by a named switch. A feature is either
**disabled**, meaning its routes are not mounted and return 404, or
**unconfigured**, meaning it stays mounted but has no credentials, so its
callers get an empty result or a 5xx. The MVP uses disabled for every cut route
the app can reach, and unconfigured only for internal calls with no route.
A router switch removes a whole module. A cut route that lives in a retained
module (for example the calendar-event routes in `conversations`) gets its own
route switch entry.

**Two new switches**, owned by `backend/app_roles.py` and read where
`main.py:148-149` resolves the role and mounts routers:

| Switch | Value | Enforcement |
| --- | --- | --- |
| `OMI_DISABLED_ROUTERS` | Comma-separated `Mount.module` names from `ROUTER_MOUNTS`, for example `apps,payment` | `mounts_for` (`app_roles.py:321`) drops matching mounts before `mount_routers` (329) includes them |
| `OMI_DISABLED_ROUTES` | Semicolon-separated `METHOD /path` entries, matching the decorator path exactly, for example `POST /v1/conversations/search` | After `mount_routers`, remove each matching `APIRoute` (or `APIWebSocketRoute` for `WS /path`) from `app.router.routes` |

Both default to empty, so an unset deployment mounts exactly what it mounts
today and `tests/unit/test_app_roles_route_census.py` stays green. An entry that
matches no mount or route raises `RoleConfigError` at startup, the same way
`role_from_env` (308) rejects an unknown `OMI_ROLE`, so a typo cannot leave a
feature silently mounted. A disabled route returns 404, or 405 when another
method is still mounted on the same path.

**Cut list:**

| Feature | Switch | Disabled behaviour | Client result |
| --- | --- | --- | --- |
| Firebase sign-in (`/v1/auth/*`) | `OMI_DISABLED_ROUTERS=auth` | 404 on `/v1/auth/authorize`, `/callback/*`, `/token`, `/local-dev/custom-token` | Never called. The app uses the Cognito hosted UI. Local and test sign-in use the paths in "Client: non-production auth paths" |
| Firebase-JS consent pages: app-integration OAuth (`routers/oauth.py`) and MCP OAuth authorize (`routers/mcp_sse.py:193`, `:219`) | `OMI_DISABLED_ROUTERS=oauth`, plus `OMI_DISABLED_ROUTES=GET /authorize;POST /authorize` | 404 on `GET /v1/oauth/authorize`, `POST /v1/oauth/token`, `GET /authorize` and `POST /authorize` | Never called by the app. Third-party app OAuth needs the cut app store. MCP clients keep MCP API keys (`/v1/mcp` stays mounted); MCP OAuth sign-in returns with a Cognito consent page later |
| Stripe billing | `OMI_DISABLED_ROUTERS=payment,retention_offer,yearly_switch,redeem_code,storefront`, plus `STRIPE_API_KEY` and `STRIPE_*_PRICE_ID` unset | 404 on `/v1/payments/*`, `/v1/stripe/*`, `/v1/payment-methods/*` | `GET /v1/users/me/subscription` stays mounted and returns the seeded `unlimited` plan without calling Stripe. `showSubscriptionUI` is false, so the paywall never opens |
| Plugins / app store | `OMI_DISABLED_ROUTERS=apps,developer,developer_key` | 404 on `/v1/apps*`, `/v2/apps*` | Conversation detail keeps its cached summary templates (`SummaryTemplatesLoad.failed`) |
| Typesense search | `OMI_DISABLED_ROUTES=POST /v1/conversations/search`, plus `TYPESENSE_HOST` and `TYPESENSE_API_KEY` unset | 404 | Search returns `ConversationSearchResult.failure` (`app/lib/backend/http/api/conversations.dart:1312`). With the env vars unset, `utils/conversations/typesense_index.py` skips index writes |
| Pinecone | `PINECONE_API_KEY`, `PINECONE_INDEX_NAME` unset (unconfigured, no route) | Index is `None`. Queries return empty. Callers that embed before writing or querying check `vector_index_configured()` first, so no Titan call is made (see "Embeddings: Titan input bound and the cut index") | Chat retrieval skips the vector branch (`utils/retrieval/tool_services/conversations.py:330`) |
| Twilio phone calls | `OMI_DISABLED_ROUTERS=phone_calls`, plus `TWILIO_*` unset | 404 on `/v1/phone/*` | `/v4/listen?source=phone_call` cannot start, because the client needs `POST /v1/phone/token` first |
| Telegram / iMessage messaging | `OMI_DISABLED_ROUTERS=messaging`, plus `OMI_TELEGRAM_ENABLED=off` and `OMI_IMESSAGE_ENABLED=off` (the defaults, `utils/messaging/adapters/runtime.py:23,35`) | 404 on `/v1/messaging/*`. `start_adapters` returns `None` | Channel chats page unreachable |
| Google Calendar and X | `OMI_DISABLED_ROUTERS=google_calendar,calendar_onboarding,calendar_meetings,x_connector`, plus `OMI_DISABLED_ROUTES=POST /v1/conversations/{conversation_id}/calendar-event;DELETE /v1/conversations/{conversation_id}/calendar-event;POST /v1/conversations/{conversation_id}/calendar-event/auto-link` | 404 on `/v1/calendar/*` (including `/v1/calendar/meetings*`, a separate module), `/v1/x/*`, and the three conversation calendar-event routes, which live in the retained `conversations` module | Auto-link returns null on any failure. "Link event" asks to connect Google Calendar, which never connects |
| Task and app integrations (Google Tasks, Todoist, Asana, ClickUp, Gmail) | `OMI_DISABLED_ROUTES=GET /v1/task-integrations/{app_key}/oauth-url;GET /v1/integrations/{app_key}/oauth-url`, plus provider client ids unset | 404 on the OAuth starts. The status reads stay mounted and return no connections | Startup loads succeed with an empty map. Connect buttons fail. Chat integration tools report unconfigured |
| Push notifications | `OMI_DISABLED_ROUTES=POST /v1/users/fcm-token`. `firebase_messaging` is removed from the app and `NotificationService` becomes local-only (see "Client: Firebase retirement") | 404. With no stored tokens, `utils/notifications.py:246` `_send_to_user` sends nothing. `PUT /v1/users/time-zone` on the same router stays mounted | No push. Local notifications still show |
| Offline and SD-card sync upload | Client: `--dart-define=OMI_OFFLINE_AUDIO_UPLOAD=false` in the fork build (see "Client: offline audio upload switch"). Server backstop: `OMI_DISABLED_ROUTES=POST /v2/sync-capture-manifest;POST /v1/sync-local-files;POST /v2/sync-local-files;POST /v2/sync-local-files/{job_id}/release-hold;GET /v2/sync-local-files/{job_id}` | 404, but the client switch means no automatic caller reaches it | Recordings the live session did not cover stay on the phone, listed as not uploaded, with no upload attempts and no stalled-upload alert. Phase 2 path is Transcribe batch from S3 |
| Voice messages | `OMI_DISABLED_ROUTES=POST /v2/voice-messages;POST /v2/voice-message/transcribe;WS /v2/voice-message/transcribe-stream` | 404, and the WebSocket upgrade is refused | `voice_recorder_provider.dart` catches the failure |
| TTS | `OMI_DISABLED_ROUTERS=tts` | 404 on `/v2/tts/*` | Playback falls back to the system voice |
| Speech-profile enrolment | `OMI_DISABLED_ROUTES=GET /v4/speech-profile;POST /v3/upload-audio;GET /v3/speech-profile/expand;DELETE /v3/speech-profile/expand;GET /v3/speech-profile/stt-availability` | 404 | `GET /v3/speech-profile` stays mounted and returns `false`. The voice-profile flow's preflight reads the 404 as unavailable and shows `transcription_unavailable` |
| Review and dream | `OMI_DISABLED_ROUTERS=review,dream_cohort,dream_report` | 404 on `/v1/review/*`, `/v2/review/*`, `/v1/entities*`, `GET /v1/conversations/{conversation_id}/entities`, `PUT /v1/users/release-channel`, `/v1/dream/runs` | `ReviewProvider` reads 404 or 403 as `ReviewAvailability.off` (`app/lib/providers/review_provider.dart:172-176`). The Activity page treats a 404 from `/v1/review/changes` as no changes (`activity_page.dart:192-193`) |
| Google Maps static map | `OMI_DISABLED_ROUTERS=static_map`, plus `GOOGLE_MAPS_API_KEY` unset | 404 on `GET /v1/static-map` | `OmiMapPreview` falls back to its pin-dot canvas (`app/lib/widgets/omi_map_preview.dart:167-175`) |
| Frame and photo evidence | `OMI_DISABLED_ROUTERS=frame_requests`, plus `BUCKET_FRAME_REQUESTS*` unset | 404 on `/v1/frame-requests*` and `GET /v1/conversations/{conversation_id}/photos/{photo_id}/image` | The necklace has no camera. The photo cache returns null and shows a placeholder |
| Screenshots | `OMI_DISABLED_ROUTERS=screen_frames`, plus `BUCKET_SCREEN_FRAMES` unset | 404 on `/v1/conversations/{conversation_id}/screenshots*`, `/v1/conversations/{conversation_id}/shared/screenshots`, `/v1/screen-frame-egress/*` | The detail screenshot section hides on `ApiFailure` (`conversation_screenshots_section.dart:132-135`) |
| Owner voiceprint | `HOSTED_SPEAKER_EMBEDDING_API_URL` unset (unconfigured, no route) | `utils/stt/speaker_embedding.py:59` returns no embedding | Lower diarization quality |
| Gateway-only chat routes the app never calls: desktop chat completions (`routers/desktop_chat.py:1969`, `POST /v2/chat/completions`) and the web share page's chat (`routers/public_shared_conversation_chat.py:255`, `POST /v1/conversations/shared/chat`) | `OMI_DISABLED_ROUTERS=desktop_chat,public_shared_conversation_chat` | 404 | None. The Flutter app calls neither (`git grep -n "chat/completions\|shared/chat" app/lib` is empty). Both send every request to the LLM gateway, which the port does not run (see "Direct gateway callsites") |
| Perplexity web search tool | New `OMI_WEB_SEARCH_TOOL=off`, read where `utils/retrieval/agentic.py:1694` registers the tool. `PERPLEXITY_API_KEY` unset | The tool is not registered, so the model never sees it | Chat answers without web search. Today the tool stays registered and returns an error string |
| PostHog | `POSTHOG_PRODUCT_CAPTURE_TOKEN`, `POSTHOG_PROJECT_API_KEY`, `POSTHOG_API_KEY` and `POSTHOG_HOST` unset on the backend (`utils/product_telemetry.py:53-81`). The app guards on `Env.posthogApiKey != null` | No events sent | None |
| LangSmith | `LANGSMITH_TRACING=false`, no `LANGSMITH_API_KEY` (`utils/observability/langsmith.py:26`) | No tracing | None |
| Crashlytics and Intercom (client) | Crashlytics is removed from the fork's Flutter build and replaced by the local `CrashReporter` sink (see "Client: Firebase retirement"). Intercom is off when `Env.intercomAppId` is unset | n/a | Crash reports stay on the device. No support chat |
| Custom vocabulary | Not sent to Transcribe | n/a | Per-user keywords ignored |

The exact route spellings above are checked at startup, so the cut card can
copy them into the fork's runtime env file and get a startup failure if any
path has drifted.

**Caller retry policy.** A cut is acceptable only when no caller retries it on
a timer or loops on it. Data retention alone is not enough. Every cut route the
app can reach was checked for its caller's retry behaviour. The census lists
the result per route in its
[cut table](MVP-API-SURFACE.md#cut-routes-and-their-switches). Offline audio
upload is the only cut whose caller retries automatically, and the client
switch below removes that caller.

### Client: offline audio upload switch

The app uploads recordings the live session did not cover: audio captured
while the phone was offline or the socket was down, and SD-card audio
downloaded from the necklace. Without a client change, cutting the upload
routes leaves it retrying a 404 indefinitely:

- `autoSyncOfflineRecordings` defaults to true (`app/lib/backend/preferences.dart:741`),
  and `SyncProvider` passes it to `RecordingTransferCoordinator` as
  `autoUploadEnabled` (`app/lib/providers/sync_provider.dart:499-500`).
- A 404 is not a definitive refusal. Only 400 and 413 are
  (`app/lib/services/wals/wal_policy.dart:113`). The batch upload counts the
  404 as failed and leaves each WAL in `miss`
  (`app/lib/services/wals/local_wal_sync.dart:2337-2370`).
- The coordinator then retries after 5, 10, 20 and 60 seconds, and again on
  every ten-minute watchdog wake
  (`app/lib/services/wals/recording_transfer_coordinator.dart:154-157`, `:300-305`,
  `:504`, `:532-534`). After two hours the Activity page shows an "Upload stalled" row
  that never clears (`sync_provider.dart:678-683`, `:705-721`).

A server-side terminal refusal (answering 400 instead of 404) was rejected. The
client would park each WAL as `uploadRejected`, retry the refusal daily for
about seven days, upload the full audio on every attempt, and tell the user
the server refused their recording.

**Decision.** Add a compile-time define, `OMI_OFFLINE_AUDIO_UPLOAD`, read as
`const bool.fromEnvironment('OMI_OFFLINE_AUDIO_UPLOAD', defaultValue: true)`,
the same pattern as `mobileReferralCampaignEnabled`
(`app/lib/backend/http/api/referrals.dart:11`). The default keeps upstream
behaviour. The fork's Flutter build passes `false`. When it is false:

| Seam (paths under `app/lib/`) | Change |
| --- | --- |
| `backend/preferences.dart:741` `autoSyncOfflineRecordings` getter | Returns false regardless of the stored preference. This one change turns off every automatic caller: the coordinator's `autoUploadEnabled` (`providers/sync_provider.dart:500`), its watchdog (`services/wals/recording_transfer_coordinator.dart:300`) and its `mayUpload` check (504), Home's SD-card auto-sync on device connect (`pages/home/page.dart:674`), local-preview admission (`services/live_preview/local_preview_admission.dart:84`), and the capture controller (`services/capture/capture_controller.dart:2313`, `:2379`) |
| `pages/settings/device_settings.dart:546-556` | Hide the Auto Sync toggle, because it can no longer turn anything on |
| `providers/sync_provider.dart` `syncWals` (837), `syncWal` (861), and the retry paths at 871 and 1113; `providers/local_recordings_provider.dart:187` | Return without waking the coordinator. These are the manual `WakeTrigger.userRetry` entry points, which bypass `mayUpload`. Guarding them in the provider covers every button that calls them. Their buttons in Offline Sync are hidden |
| `providers/sync_provider.dart:678` `_isUploadStallCandidate` | Returns false, so `observeWalBacklog` (718) never raises the "Upload stalled" row for audio that is deliberately not uploaded |

**What the user sees.** Audio that the live session transcribed is confirmed
by its conversation and leaves the backlog as usual. Audio the live session
did not cover stays on the phone in `miss` and is listed in Offline Sync as
not uploaded, with no sync control and no stalled-upload alert. SD-card audio
stays on the necklace, because the device-connect auto-sync no longer starts
(`pages/home/page.dart:674`). WALs are never evicted for count: reaching
`maxRetainedCaptureWalCount` (720, `services/wals/wal_policy.dart:14`) only
raises the retention warning. New audio is refused when free space falls below
`minFreeDiskReserveBytes` (512 MiB, `wal_policy.dart:16`). The user can delete kept recordings from Offline Sync.

**Recovery.** Phase 2 restores the upload routes on Transcribe batch and ships
a build with the define on. Kept WALs then upload through the normal
coordinator path. Recordings older than `SYNC_BACKFILL_MAX_AGE_SECONDS`
(default 30 days, `backend/utils/sync/lanes.py:52`) are refused with 422
`backfill_lookback_exceeded` (`backend/routers/sync.py:790-797`), so phase 2
must either raise that setting or accept that older audio stays local.

The server cut stays as a backstop for older fork builds, which would retry as
described above until updated.

**Full switch values for the fork:**

```text
OMI_DISABLED_ROUTERS=auth,oauth,payment,retention_offer,yearly_switch,redeem_code,storefront,apps,developer,developer_key,phone_calls,messaging,tts,google_calendar,calendar_onboarding,calendar_meetings,x_connector,review,dream_cohort,dream_report,static_map,frame_requests,screen_frames,desktop_chat,public_shared_conversation_chat
OMI_DISABLED_ROUTES=GET /authorize;POST /authorize;POST /v1/users/fcm-token;POST /v1/conversations/search;POST /v2/sync-capture-manifest;POST /v1/sync-local-files;POST /v2/sync-local-files;POST /v2/sync-local-files/{job_id}/release-hold;GET /v2/sync-local-files/{job_id};POST /v2/voice-messages;POST /v2/voice-message/transcribe;WS /v2/voice-message/transcribe-stream;GET /v4/speech-profile;POST /v3/upload-audio;GET /v3/speech-profile/expand;DELETE /v3/speech-profile/expand;GET /v3/speech-profile/stt-availability;GET /v1/task-integrations/{app_key}/oauth-url;GET /v1/integrations/{app_key}/oauth-url;POST /v1/conversations/{conversation_id}/calendar-event;DELETE /v1/conversations/{conversation_id}/calendar-event;POST /v1/conversations/{conversation_id}/calendar-event/auto-link
```

Every module name is a `Mount(...)` in `ROUTER_MOUNTS`, and every route entry
matches its decorator exactly. A router switch removes every mount of that
module, so `developer` also removes nothing else that the MVP needs. The
v1 `POST /v1/sync-local-files` (`routers/sync.py:605`) is listed beside the v2
upload because both reach the cut batch STT path.

**Duplicate decorator.** `DELETE /v1/conversations/{conversation_id}/action-items`
is decorated at `routers/conversations.py:1820` and at `routers/action_items.py:1013`.
`conversations` mounts first (`app_roles.py:196`, before 202), so its handler
serves the route. The route switch matches by method and path, so a future
entry for this path would remove both. No cut needs it.

**Verification.** The cut-switch card adds a unit test beside
`tests/unit/test_app_roles_route_census.py`. It builds the app with the two
values above and asserts:

1. Every route in the MVP census's
   [cut table](MVP-API-SURFACE.md#cut-routes-and-their-switches) is absent from
   `app.router.routes`.
2. Every route the census marks **in** is still present.
3. No route whose path starts with a cut prefix (`/v1/auth/`, `/v1/oauth/`, `/v1/payments/`,
   `/v1/stripe/`, `/v1/apps`, `/v2/apps`, `/v1/phone/`, `/v1/messaging/`,
   `/v2/tts/`, `/v1/calendar/`, `/v1/x/`, `/v1/review/`, `/v2/review/`,
   `/v1/entities`, `/v1/dream/`, `/v1/frame-requests`, `/v1/static-map`)
   survives, except the two that are deliberately kept elsewhere:
   `POST /v1/tts/synthesize` (`routers/desktop_tts_updates.py:190`, desktop
   only, never called by the app) and the retired
   `GET /v1/frame-requests/temporary/{request_id}/image`
   (`routers/retired_app_client_contracts.py:107`, which answers 410).

The census lists are a data file the test reads, so a route marked cut in the
document cannot stay mounted unnoticed.

The client card adds a test in `app/test/services/wals/recording_transfer_coordinator_test.dart`
and `app/test/providers/sync_provider_sync_wal_wake_test.dart`, run with
`--dart-define=OMI_OFFLINE_AUDIO_UPLOAD=false`. It asserts that a pending WAL
produces no upload on watchdog, connectivity, cooldown or `userRetry` wakes,
and that no "Upload stalled" row is raised after the silence threshold.

## Consequences

- **Easier.** One Postgres engine serves the document adapter, CellStore and the
  jobstore. Every MVP model call stays in AWS under one IAM role. Auth needs no
  Google project.
- **Harder.** The GAPIC adapter must reproduce Firestore query semantics:
  ordering, cursors, `in` and `array-contains` filters, transforms, and
  preconditions. It needs a conformance suite run against the offline SDK
  fixture before any route is switched. Firestore's 1 MiB document limit and
  ordering rules become adapter tests, not database guarantees.
- **Watch.** In-process finalization keeps each wake in the task that admitted
  it. Revisit SQS when the backend runs more than one task. Recovery latency
  after a restart is up to 6 minutes, or 26 for a job killed mid-run. Speaker
  labels with Transcribe language identification, until the live probe passes;
  the fixed-locale fallback keeps labels and gives up detection. The cross-region `AdminGetUser` call. The
  `omi://` scheme collision. Fargate memory headroom with two containers. Any
  new Redis constructor that bypasses `redis_tls_kwargs` (the guard test
  catches it) and any new storage helper that returns a bare object URL.
  Any new storage caller that writes S3 without the adapter, because the
  per-object lock and `omi-generation` hold only when every writer uses it.
- **Upstream drift.** New upstream Firestore features reach the fork through
  the adapter. A feature the adapter does not implement fails loudly at the
  transport rather than silently.

## Implemented in

Nothing yet. Implementation cards under the omi-aws initiative cite this ADR
when they change the seams named above.
