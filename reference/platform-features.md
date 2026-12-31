# Platform features beyond the test-run loop

The core workflow in `SKILL.md` is: build a test → upload it → run it → read results. Four more
platform capabilities exist alongside that loop. This page is the conceptual map — when each one
is the right reach, not an API dump (see `reference/mcp-tools.md` for exact args/returns).

## The four things, one line each

- **Reverse tunnel** — makes a target *reachable* (local/undeployed → public URL).
- **Browser fleet** — gives the user raw parallel real-browser capacity to drive *themselves*.
- **Virtual service** — makes a *dependency* of the target predictable (mock/simulate a backend).
- **PDC (execution location)** — decides *where* any of the above physically runs.

## Decision table

| Situation | Reach for | Tool names |
| --- | --- | --- |
| The target is running locally or not deployed yet | A reverse tunnel — exposes it at `<name>.maxoperf-tunnel.com` so a MaxoPerf test can hit it | `create_tunnel`, `list_tunnels`, `get_tunnel`, `stop_tunnel`, `get_tunnel_stats` |
| The user wants parallel real-browser capacity to drive with their **own** script/CI/exploratory automation — not a MaxoPerf-orchestrated test run | A browser fleet — managed Selenium-Grid/Playwright-`connect()`/CDP endpoint | `create_browser_fleet`, `get_browser_fleet`, `list_browser_fleets`, `list_browser_fleet_sessions`, `list_browser_fleet_runs`, `scale_browser_fleet`, `release_browser_fleet_browsers`, `start_browser_fleet`, `stop_browser_fleet`, `update_browser_fleet`, `delete_browser_fleet` |
| The test's target depends on something you don't want to hit for real (a third-party API, a flaky/rate-limited/costly downstream) | A virtual service — deploy a mock/simulated backend, point the test at its `endpointUrl` | `list_virtual_services`, `get_virtual_service`, `create_virtual_service`, `deploy_virtual_service`, `stop_virtual_service`, `delete_virtual_service`, `list_virtual_service_catalog`, `list_virtual_service_bindings` |
| The mock needs to remember things across requests — "give each virtual user its own cart", a login-then-act flow, a full fake CRUD API, a counted flow, backing up/restoring a demo | Stateful mocks on that virtual service — variables, captures, transforms, cases, counters, the one-click CRUD generator, backups, and Try it | `create_vs_transaction`/`update_vs_transaction` with `state`/`cases`/`then_ops`, `create_vs_crud_resource`, `get_virtual_service_state`, `list_vs_state_callers`, `get_vs_state_value`/`set_vs_state_value`/`delete_vs_state_value`, `forget_vs_state_caller`, `reset_vs_state_flows`, `clear_vs_state`, `list_vs_state_backups`/`create_vs_state_backup`/`restore_vs_state_backup`/`delete_vs_state_backup`, `export_vs_state`, `try_virtual_service`, `list_transform_snippets` |
| A fleet or virtual service needs a placement — which region/PDC it lands on | List execution locations first, then pass the chosen id | `list_execution_locations` |
| A page is a SPA / client-rendered, and `read_page_dom`/`fetch_url` come back empty or unhelpful (static HTML only, no JS) | On-demand browser inspection — real JS-rendered DOM | `inspect_url` |
| A run is running and is too hot or too cold right now ("double the load", "cap it at 200 RPS", "pause it"), or the user asks what was changed mid-run | Live controls — steer the running run without restarting it | `get_live_controls` first, then `set_live_virtual_users`, `set_live_throughput`, `set_live_properties`, `set_live_config_files`, `pause_run`, `resume_run`; `get_live_control_history` to confirm |
| The task needs to actually DO something in a browser — log in, click through a flow, fill a form, then read the result or grab a screenshot — not just fetch one page | Driving a fleet browser through an ordered step list | `browser_run` |
| The user wants to see/manage everything a test depends on in one place, pick a tunnel/VS/fleet/secret inline instead of a literal URL, add a browser UX check to a load test, or get notified on ecosystem events (dependency failure, tunnel disconnect, VS/fleet failure) | Dependencies (+ EUX probe, workspace notification rules) | `list_test_dependencies`, `bind_test_dependency`, `unbind_test_dependency`, `get_run_dependencies`, `get_dependency_usage`, `set_eux_probe`, `list_workspace_notification_rules`, `upsert_workspace_notification_rule`, `delete_workspace_notification_rule` |
| The user has a non-secret value many tests share (base URL, tenant id, public cert, feature toggle) | Config values | `list_config_values`, `create_config_value`, `update_config_value`, `delete_config_value`, `get_config_value_usage`, `bind_test_dependency { kind: 'config' }` |

Note what's absent from this table: none of these four replace the build → upload → run loop in
`SKILL.md`. A tunnel/fleet/virtual-service/PDC choice is something you resolve *during* intake and
setup (Step 0-3), before `create_test`/`start_run`.

## Workspaces & projects (owner, counts, delete)

`list_workspaces` rows carry `createdAt`, `owner` (`{ userId, name }`, or `null` when the creator was
never recorded) and `counts` (`projects`, `tests`, `activeRuns`); `list_projects` rows add
`description`, `createdAt`, `owner` and `counts` (`tests`, `activeRuns`). Use `update_project
{ project_id, name?, description? }` to rename or describe a project (`description: null` clears it).
`delete_workspace { workspace_id, confirm_name }` is **destructive**: it soft-deletes the workspace and
cascades to its tests, projects, datasets, dashboards and data entities. It needs workspace admin and is
refused (409) for the account's last workspace or while it still has active runs, running browser
fleets, live virtual services or private datacenters — stop those first. Always show the user what is
inside (counts from `list_workspaces` / `GET /v1/workspaces/:id`) and get an explicit yes; `confirm_name`
must equal the workspace name exactly. It is not available to Loadrigo — send the user to the console.

## Reverse tunnels

**What it is.** A public TLS URL (`https://<name>.maxoperf-tunnel.com`) that forwards to a port on
the user's machine once their client connects (`npx @maxoperf/tunnel http <port> --token
<clientToken>`). The tunnel and URL persist; `stop_tunnel` disconnects the client without deleting
either.

**When to reach for it.** As soon as the target turns out to be "running locally" or "not deployed
yet" — offer a tunnel immediately rather than asking the user to deploy something just to test it,
and don't try to test `localhost` directly (the runner is remote and can't reach it).

**The one-time token.** `create_tunnel` shows the client token exactly once. Tell the user to
store it; it is not retrievable again (only rotatable, via `call_platform_api` — not a curated
tool).

## MiniPerf connect sessions

**What it is.** A registry of `miniperf connect --register` sessions, which share selected resources
from a developer's machine for a limited time (8 hours at most, optionally ending with a run).

**When to reach for it.** When asked who is sharing something local, or to cut off access:
`list_connect_sessions`, then `revoke_connect_session`. Revoking is final, so confirm which session
first. To start one, the developer runs `miniperf connect` on their machine; there is no tool for it.
A session registered without `--run` can be tied to a run later with `bind_connect_session` (once, to an
unfinished run of the same workspace); it then ends when that run finishes.

## Code libraries

**What it is.** Named, immutable versions of your own code (page objects, modules, packages) stored in
a workspace: 1 to 256 files, 8 MiB per version. Hidden, secret and key files are refused.

**When to reach for it.** To share reviewed code between projects: `publish_library` adds a version,
`list_libraries` and `get_library_files` read it, `delete_library` removes all versions (confirm
first). From a folder: `maxoperf library upload <folder> --name NAME`. MiniPerf copies one into a
project with `miniperf project add-library NAME --library NAME[@VERSION]`. MaxoPerf does not install
packages, sync from Git or mount libraries into test runs.

## Proxy recorder & traffic recordings

**What it is.** A proxy recorder is a MaxoPerf-hosted HTTP(S) proxy that records the traffic of a
browser or phone pointed at it. Exposure is either **gateway** (the shared MaxoPerf proxy gateway) or
**direct** (a proxy on the user's own private datacenter); `get_proxy_recorder_capabilities` says which
PDCs support which. The capture (a **traffic recording**) is sealed when the recorder stops and can be
converted into an HTTP test (with correlation suggestions) or a Virtual Service library entry.

**Recipe.** `get_proxy_recorder_capabilities` → `create_proxy_recorder` → `start_proxy_recorder` →
`get_proxy_recorder` until `ready` → tell the user to open the console recorder page to copy the proxy
password (or pair a device) and install the CA on the device → `query_traffic_flows` with `tail` to
confirm capture → `stop_proxy_recorder` → `convert_traffic_recording` preview → review `suggestions` and
`warnings` with the user → persist (`preview:false`, once) → `start_run`. A persisted Virtual Service is a
library entry: deploy it with the virtual-service tools.

**Tools.** Thin wrappers over `/v1/proxy-recorders*` and `/v1/traffic-recordings*`; everything returned is redacted.

| Tool | Args | Returns |
| --- | --- | --- |
| `get_proxy_recorder_capabilities` | `{}` | `{ gateway:{available,host,port}, defaults, limits, pdcs:[{id,name,visibility,gateway,direct}] }` — the only way to learn which PDCs can host a recorder and with which exposure. Call it first. |
| `list_proxy_recorders` | `{ status?, q?, page?, page_size? }` | `{ items, total, page, pageSize }` (name, status, exposure, PDC, `currentRecordingId`, `canStart`, `canStop`). |
| `get_proxy_recorder` | `{ recorder_id }` | The recorder incl. `connect{scheme,host,port,username}` while `ready`. **The proxy password is never returned.** |
| `create_proxy_recorder` (write) | `{ name, private_datacenter_id, exposure?, capture_mode?, host_include?, host_exclude?, redact_rules?, max_body_bytes?, idle_timeout_minutes?, max_duration_minutes?, allowed_source_cidrs?, workspace_id? }` | A stopped recorder + `next: start_proxy_recorder`. Pick the PDC and exposure from `get_proxy_recorder_capabilities` (`gateway:false` and `direct:false` gives `422 EXPOSURE_UNSUPPORTED`). Not idempotent. |
| `start_proxy_recorder` (write) | `{ recorder_id }` | `{ recorder, recording:{id,status} }`. Poll `get_proxy_recorder` until `ready` (typically under 60 s). `403 PROXY_RECORDER_PLAN_LIMIT`, `409 PROXY_RECORDER_NOT_STARTABLE`. |
| `stop_proxy_recorder` (write) | `{ recorder_id }` | `{ recorder }` (status `stopping`); the recording is sealed. |
| `list_traffic_recordings` | `{ recorder_id?, status?, page?, page_size? }` | `{ items, total, page, pageSize }` (status, `flowCount`, `bytesIn`/`bytesOut`, `startedAt`, `sealedAt`, `stopReason`). |
| `get_traffic_recording` | `{ recording_id, include_analytics? }` | The recording (+ `analytics`: totals incl. `hosts`, status mix, latency percentiles, per-host, attention hints). |
| `query_traffic_flows` | `{ recording_id, tail?, after_seq?, before_seq?, limit?, host?, method?, status?, q?, flow_id?, max_body_chars? }` | List: `{ items, nextSeq, recordingStatus }` (default `limit` 20, max 50; `tail=N` = the last N flows; `after_seq=nextSeq` polls live). With `flow_id`: one redacted flow, bodies cut to `max_body_chars` (default 2000, max 8000) + `truncated`. |
| `convert_traffic_recording` | `{ recording_id, target:'http_test'\|'virtual_service', preview?=true, filter?, headers?, correlations_accept?, test?, service?, flow_ids?, response_format? }` | **Preview (default, side-effect free):** `http_test` → `{ requestCount, skipped, suggestions, warnings, truncatedAt50 }` (full `model` with `response_format:'detailed'`); `virtual_service` → `{ service, transactionCount, transactions, skipped, warnings }`. **Persist (`preview:false`, write):** `{ testId, requestCount, skipped, warnings }` or `{ createdServiceId, transactionCount, skipped, warnings }`. `test:{name,projectId,kind:'performance'\|'functional-api',loadProfile?,locationPlan?}` — persisting a `performance` test **requires** `test.loadProfile:{virtualUsers, loadStopMode, durationSeconds\|iterations, rampUpSeconds?}` (ask the user; nothing is invented; there is no `agentCount` — runner count is `locationPlan.rows[].runnerCount`); `functional-api` sends none. `service:{name}` for virtual_service. `warnings` are structured `[{code, flowId?, header?, count?}]`. Correlation suggestions are `body_jsonpath` only (a value in a JSON response body reused later); apply by id with `correlations_accept`. |

Reachable through `call_platform_api` (not curated): HAR download `GET /v1/traffic-recordings/{id}/har`
(always redacted), `POST /v1/proxy-recorders/{id}/pause` and `/resume`, `PATCH`/`DELETE` of recordings
and recorders. Deploy a persisted Virtual Service library entry with the virtual-service tools.

**Safety.**
- Never ask for or print the proxy password. The password, `rotate-secret`, pairing-code creation and
  `reveal=true` are console-only (workspace admin) and blocked for agents; send the user to the console
  recorder page.
- Captured data is redacted (auth headers, cookies, tokens); a converted test never contains the original
  secret values — bind real ones from workspace secrets.
- Only record traffic the user is authorised to capture. Apps with certificate pinning cannot be
  intercepted.

**When to use it vs. the rest.** A tunnel exposes a local service to the internet; a proxy recorder
captures what a client sends to someone else's service. Use a recorder to build a realistic HTTP test from
real usage or to mock a dependency (Virtual Service) from real responses; use the browser tools when the
user wants a scripted browser test instead.

## Browser fleets

**What it is.** N `chrome`/`firefox`/`edge` browser sessions, spread across one or more locations,
behind a single endpoint the user's own client drives directly — via Playwright `connect()`,
WebDriver/Selenium Grid, or raw CDP. Billed as browser VUs (1 browser = 1 VU per location).

**When to reach for it vs. a scripted browser test.** A browser fleet is **not** how you run a
MaxoPerf test — it's raw capacity for when the user already has their own test runner/CI/tooling
and just wants managed real-browser infrastructure to point it at. If the user wants MaxoPerf to
run and grade a browser journey (pass/fail, KPIs, video/HAR/steps), that's a Playwright/Selenium
test via the normal build → upload → run flow (`reference/browser-tests.md`), not a fleet.

**The location grammar.** Every browser/location slice uses `<provider>:<region>` (`aws:us-east-1`,
`gcp:europe-west1`, `azure:eastus`) for managed cloud, or `byoc:<pdcId>` to land on a specific PDC
— see `list_execution_locations` below for valid ids.

**The token.** Shown inline only in `create_browser_fleet`'s response; re-fetch it later with
`get_browser_fleet` (omitted once the fleet is terminal).

**Lifecycle.** `create_browser_fleet` can create the fleet idle (`start: false` — no runners, no
quota charged) and provision it later with `start_browser_fleet`. `stop_browser_fleet` releases a
running fleet's runners but keeps the fleet/endpoints/token so it can be `start_browser_fleet`'d
again — unlike the permanent `delete_browser_fleet`. `update_browser_fleet` edits
name/browsers/packing/TTL/idle timeout/`step_capture`; a `browsers`/`browsers_per_runner` change on
a running fleet re-provisions a fresh run, but `step_capture` alone never does (it takes effect on
the fleet's next Start). `scale_browser_fleet` adds browser/location slices to a live fleet;
`release_browser_fleet_browsers` is its inverse — scale a live fleet DOWN by releasing whole runner
VMs LIFO for named slices.

**Finding fleets.** `list_browser_fleets` takes optional `q` (name search, max 100 chars) and
`lifecycle` (`created`/`running`/`stopped`/`failed`) filters, pages up to `page_size: 200`, and
always returns a `summary` (`{ total, running, stopped, activeSessions }`) unaffected by those
filters — account-wide, or scoped to one workspace when `workspace_id` is sent.
`list_browser_fleet_sessions` (paged, default 25; optional ISO `started_from`/`started_to` keep sessions that
started in a window, and then `total` is omitted) lists every session across ALL of the fleet's
runs with its capture summary; `list_browser_fleet_runs` lists every run the fleet has ever had
(including 0-session runs) for jumping into a specific run's KPIs/video.

**Sizing a fleet before you create it.** `get_browser_fleet_quota` (read-only) returns the plan's
`limits` (concurrent browsers/runners, max lifetime, browsers-per-runner range), what the account is
`usage`-ing now, the `remaining` headroom and the `cost` model: 1 browser = 1 VU, accruing
`vuHoursPerBrowserHour` VU-hours per hour of runtime, drawn from `remainingVuHours`
(`overageCentsPerVuHour` applies past the allowance; `hardCap` plans refuse instead). `null` means
unlimited or unavailable, never 0. Estimate N browsers for H hours as N × H VU-hours and check it
against `remaining.browsers` and `cost.remainingVuHours` before `create_browser_fleet` /
`scale_browser_fleet`.

## Virtual services

**What it is.** A mock/simulated backend, deployed as its own pod on a chosen outpost/PDC, with a
stable `endpointUrl`. It answers according to configured transactions/responses (`noMatch` policy
governs anything unmatched: `passthrough`/`respond`/`reject`/`notFound`). It has an explicit
deploy → running → stop lifecycle — it isn't always-on.

**Virtual-service catalog import** (`POST /v1/virtual-services/services/{serviceId}/import`) is
`multipart/form-data` (`file` + `format`), so it is **not reachable through `call_platform_api`
either**. Either build the mock from a recorded run — `POST /v1/virtual-services/import/from-run/{runId}`,
a normal JSON body, so the escape hatch CAN do it — or hand the import to the user in the console.

**When to reach for it.** The test's real target depends on something you don't want to exercise
for real during a load/browser test — a third-party payment API, a rate-limited partner service,
a downstream that's flaky or expensive to hit at volume. Deploy a virtual service standing in for
that dependency, then point the test's config/secrets at its `endpointUrl` instead of the real one.

**New mock service.** A virtual service is created from a mock service (its `service_id`). Reuse one
from `list_virtual_service_catalog`, or `create_mock_service {workspace_id, name, description?}` first.

**Placement is required at create.** Every virtual service runs as its own pod on a selected PDC,
so `create_virtual_service` **must** carry `placement.private_datacenter_id` — pick one from
`list_execution_locations`. Omitting it, or naming a PDC the account cannot use (the two answer
identically, on purpose, so the error never reveals whether someone else's datacenter exists), is
rejected with `400 VS_CONFIG_INCOMPLETE` and creates nothing. Virtual services created before this
rule may still have no PDC; they load fine and fail at `deploy_virtual_service` instead. Placement
can only be changed while stopped.

## API Library (vendor-API replicas)

**What it is.** Ready-made, editable replicas of well-known vendor APIs (payments, messaging,
identity, …). `install_vs_library_pack` **copies** a pack into a NEW virtual service — groups,
transactions, state config, hostname — so the copy never changes when the pack is updated (install
the newer version side by side; `get_virtual_service` shows `library.updateAvailable`).

**When to reach for it.** The test's target talks to a vendor API (Stripe, Twilio, GitHub, …) you
should not hit for real: `list_vs_library_packs` → `get_vs_library_pack` (operations, stateful
resources, webhook events, auth example, `unverifiableOperations`, disclaimer) →
`install_vs_library_pack` (needs `workspace_id`, `pack_id`, `name`, `private_datacenter_id` from
`list_execution_locations`; a missing/unusable PDC is `400 VS_CONFIG_INCOMPLETE`) → `deploy_virtual_service`
→ point the app at the `endpointUrl` with the pack's example credential.

**Webhooks.** Replicas can send signed outbound webhooks. Set `webhook_url` (+ `signing_secret_id`, a
workspace secret id) at install, or `webhook_target` via `update_virtual_service` (null clears).
`list_vs_webhook_deliveries` shows outcomes (`delivered`/`failed`/`blocked` = SSRF guard/`dropped` = queue
full), failures first. Needs a runtime on config >= 3: `get_virtual_service.runtimeSupportsLibrary` false
means redeploy. Custom transactions take `response.webhooks` (<= 5, snake_case in MCP) and template
captures take `as: "json"`; invalid specs are `400 VS_WEBHOOK_INVALID` naming the path.
The `hmac` signer also has a template mode for vendors that sign `timestamp + body` into their own headers: `message` (must contain `{body}`; also `{timestamp}`, `{id}`, `{url}`), `headers` (1-4, values use `{signature}`/`{timestamp}`/`{id}`), `timestamp` (`s`|`ms`|`iso`), `secret_encoding` (`utf8`|`hex`); needs runtime config >= 4, else `409 VS_RUNTIME_UPGRADE_REQUIRED` (redeploy). The library tools omit each pack's `logoDataUri` (console-only).

**Limits.** State is capped per collection per caller (the pack's `limits`); installed groups are hidden
from the Groups list by default and removed with the VS.

## State, Capture, Scenarios & Sequences (stateful mocks, Round 2)

**What it is.** Every virtual service can remember data across requests, durably, in Postgres,
shared by its 2 replicas (any replica serves any caller) — not in-memory, so it costs +30–120 ms
per stateful request and answers `503` + header `x-maxoperf-vs-state: unavailable` if the store is
briefly unreachable (never a stale or guessed answer). Buckets: one **global** ("everyone") bucket,
plus one **session** bucket per distinct session-key value. `update_virtual_service`'s
`state_config.session_key` picks what identifies a session — a header (e.g. `Authorization`), a
cookie, or a query param. No session key configured ⇒ `session` aliases `global` (everyone shares
one bucket). This is how "give each virtual user its own cart" works: point the session key at
whatever the test sends per-VU, and each value gets its own isolated bucket.

**Data egress (disclosed).** A stateful request's headers, cookies, query and body reach the
MaxoPerf API, and captured values are stored centrally (in Postgres and in backups). Raw session
keys are never stored, logged or returned — only an opaque HMAC caller id + a `keyMask`
(`…<last 4 chars>`). **No raw stored value ever reaches an LLM**: every read tool (inspector,
`get_vs_state_value`, a caller's `data`/`label`, `try_virtual_service`'s `diff`, `export_vs_state`)
returns secret-named keys as `[REDACTED]`. The only unredacted copies are the editor-only console
backup download and a raw console export — neither is reachable through MCP (the generic
`call_platform_api` escape hatch is denied on both paths, always). **One named exception:** the
`response` a LIVE `try_virtual_service` renders is the mock's real public output — exactly what any
client calling the mock would receive — so it is returned as-is (not redacted); only its `diff`
entries are redacted.

**When to reach for it.** As soon as the mock needs to remember something instead of answering the
same canned response every time — a login that gates later requests, a running counter, a
cart/order that accumulates across calls. Reach for `create_vs_crud_resource` first for "I need a
fake `/orders` API" — one call instead of authoring seven transactions by hand.

**Variables vs captures.** A **variable** (`state_config.variables`) is a DECLARED value with a
`type` (`text` | `number` | `flag` | `list` | `object` | `counter`), a `scope` (`caller` |
`everyone`) and an optional `initial` — declaring one gives every fresh bucket a starting value and
makes it show up in `get_virtual_service_state` even before anything writes it. A **capture**
(`state.captures[]` on a transaction) is how a value gets WRITTEN: it extracts something from a
matched request (`from.source`: `body` | `header` | `query` | `path` | `cookie` | `template` |
`value`), optionally runs it through a **transform chain**, and writes it with an `action` (`set` |
`append` | `increment` | `delete` | `merge`) to `to: {scope: "global"|"session"|"local", key}`.

**Transform chain (`captures[].transforms[]`, ≤ 16 steps, applied in order).** Kinds: `trim`,
`lowercase`, `uppercase`, `capitalize`, `prefix`, `suffix`, `template`, `regexMatch` (yields
boolean), `regexExtract`, `regexReplace`, `dateFormat`, `numberFormat`, `path`, `pick`, `omit`,
`join`, `default`, `required`, `javascript`. A `javascript` step runs server-side in a QuickJS
sandbox (≤ 50 ms, ≤ 16 MiB) with `(value, request, state)` in scope — pin a saved revision with
`list_transform_snippets` + `{snippet_id, snippet_revision_id}`, or pass unsaved `inline` (≤ 8 KiB)
while iterating. A step that reads `state` fails `javascript_state_too_large` once the buckets pass
256 KiB; `request.body` is visible to JS/regex steps only up to 256 KiB (over that, a step reading
`body` fails `javascript_request_too_large` and gets `request` with no `body`); regex steps fail
`regex_input_too_large` on inputs over 64 KiB. `captures[].default` is written when the source is
missing, or a transform returns `null`/`""` (a transform ERROR never uses the default).

**Cases, Otherwise, and counters (`then_ops`).** A transaction's top-level `cases[]` (≤ 10, each
with 1–10 `when` conditions) let ONE transaction answer differently depending on state or the
request — the first case whose conditions all hold wins; none matching falls through to the
transaction's own response (the "Otherwise"). `then_ops[]` (≤ 10) are counters
(`{counter, scope: "caller"|"everyone", op: "increase"|"decrease"|"reset", by?, initial?}`) that
need NO variable declaration — but **they run on every winning response of the transaction, every
case AND the Otherwise**, so a response that must NOT count (e.g. "cart is full → 409") must be its
OWN transaction, matched earlier (lower `priority`), with no `then_ops` at all.

**Worked example — "count cart adds per caller, remember the username lowercase, 409 when full":**

```jsonc
{ "name": "update_virtual_service", "arguments": { "virtual_service_id": "vs_...",
  "state_config": { "session_key": { "source": "header", "name": "Authorization" },
    "variables": [ { "name": "cartCount", "type": "counter", "scope": "caller", "initial": 0 } ] } } }

// Matched FIRST (lower priority) — a rejected add must not count, so it has no then_ops:
{ "name": "create_vs_transaction", "arguments": { "virtual_service_id": "vs_...", "name": "Cart full",
  "priority": 5, "request": { "method": "POST", "url": { "kind": "equals", "value": "/cart/items" } },
  "state": { "conditions": [ { "scope": "session", "key": "cartCount", "match": "gt", "value": 9 } ] },
  "response": { "mode": "mock", "status": 409, "body_template": "{\"error\":\"cart full\"}" } } }

{ "name": "create_vs_transaction", "arguments": { "virtual_service_id": "vs_...", "name": "Add to cart",
  "priority": 10, "request": { "method": "POST", "url": { "kind": "equals", "value": "/cart/items" } },
  "response": { "mode": "mock", "status": 201, "body_template": "{\"count\": {{session.cartCount}} }" },
  "then_ops": [ { "counter": "cartCount", "scope": "caller", "op": "increase" } ],
  "state": { "captures": [ { "from": { "source": "body", "path": "$.user" },
    "to": { "scope": "session", "key": "userName" }, "action": "set",
    "transforms": [ { "kind": "trim" }, { "kind": "lowercase" } ], "default": "guest" } ] } } }
```

**Editing rules.** `update_vs_transaction` replaces `state`/`cases`/`then_ops` **as a unit** (like
`request`/`response`) — get the transaction first and send the complete object back. Edits reach
live traffic within ~2 s (no redeploy needed) — preview an unsaved case/counter/transform first
with `try_virtual_service` + `draft_transactions` before saving. `update_virtual_service` merges
`state_config` at the top level (keys you send replace — `variables` replaces the WHOLE list, `null`
resets one to its default, keys you omit are kept) — never a client-side read-modify-write. Args
are snake_case while responses are camelCase — when sending back a fetched transaction/stateConfig
rename `requiredState`→`required_state`, `newState`→`new_state`, `afterLast`→`after_last`,
`bodyTemplate`→`body_template`, `sessionKey`→`session_key` (a camelCase key is rejected as
unrecognized, never silently dropped).

**Shared transactions vs per-service overrides.** Transactions are shared library rows:
`update_vs_transaction` and `delete_vs_transaction` are LIBRARY-LEVEL and change or remove the
transaction for every virtual service that serves it. For a change only one virtual service should
see, use `set_vs_override { virtual_service_id, transaction_id, sections }` — per-section overrides
of `match` { request?, conditions?, scenario? }, `responses` { response, cases?, thenOps?,
captures?, sequence? }, `delay` { latency?, faults? }, `script` { script? } or `settings`
{ priority, enabled } (camelCase fields, same shape `get_vs_override` returns). An absent section
follows the shared transaction; a present section replaces all its keys. Omit `sections` or pass
`{}` to remove the override (a served service follows the shared transaction again; removing a
dormant override just deletes its stored row). Read `get_vs_override { virtual_service_id, transaction_id }`
({ shared, effective, overridden, sharedChanged }) or `get_vs_transaction` before writing:
`list_vs_transactions` returns EFFECTIVE values (this service's overrides applied, plus `overrides`
and `disabledByOverride`), and copying them into `update_vs_transaction` would write one service's
override into the shared row. Before a shared `update_vs_transaction` or `delete_vs_transaction`,
call `list_vs_transaction_usage { transaction_id }` and name the affected services for the user:
it lists every serving service PLUS any service holding a stored override, including a dormant one
(`sections` is [] only when a service serves it with no override). A dormant override is affected
by a shared update only when the transaction is served again (reactivated); deleting the
transaction removes it and its overrides for every listed service.
In virtual-service files: `overrides: [{ transaction, match?, responses?, delay?, script?,
settings? }]` — omit the key to leave server overrides alone, `[]` removes all; apply deletes
removed overrides and changed overrides on served transactions first, syncs shared transactions
and composition, then saves overrides (a changed dormant override is updated in place).

**Branches (if / else-if / otherwise).** `cases[]` is evaluated top to bottom; the first match wins
and the transaction's `response` is Otherwise. `match: "any"` makes one `when` condition enough
(default `"all"`). A branch may carry its own `captures[]` and `then_ops[]` (API `thenOps`); they run
only when that branch wins, after the transaction's own.

**Scripts.** Use one only when branches, captures, counters and templates cannot express the logic.
Three slots share one contract: `script` on a transaction (runs after the branch is picked), and
`hooks.before` ("Before every request") / `hooks.after` ("After every response") on the virtual
service. The source is a JavaScript function body with `ctx` in scope:

| `ctx` | Content (all read-only) |
| --- | --- |
| `request` | `method`, `path`, `pathParams`, `query`, `headers`, `cookies`, `body` |
| `state`, `session` | everyone values, this caller's values |
| `response` | `status`, `headers`, `body` (absent in the before script) |
| `vs` | this service: `id`, `name`, `url`, `hostname`, `customDomain` |
| `services` | other live virtual services of the workspace by name: `url`, `hostname`, `status` |
| `config`, `secrets` | workspace config values by key, secrets by name |

Return `undefined` to change nothing, or
`{ response?: { status, headers, body }, ops?: [{ op: "set"|"delete"|"increment"|"append"|"merge", scope: "global"|"session", key, value, by }] }`
(an object `body` is sent as JSON; at most 20 ops). `Date` and `Math.random` work; no imports, `eval`,
network or timers. Limits: 16 KiB, 50 ms CPU, 16 MiB. A failing script answers `500` with header
`x-maxoperf-vs-error: script_error` and applies none of its ops. The script and the after script do
not run when a fault or forwarded response is served, and a passthrough transaction cannot have a
script. Secret values are masked in request logs and error messages, and viewers see dots in Try it.
Never paste a secret value into a script: read it from `ctx.secrets`.

```jsonc
{ "name": "update_vs_transaction", "arguments": { "transaction_id": "vstx_...",
  "script": { "source": "if (ctx.request.body.amount > 100) { return { response: { status: 402, body: { error: 'limit' } } }; }" } } }
{ "name": "update_virtual_service", "arguments": { "virtual_service_id": "vs_...",
  "hooks": { "before": { "source": "return { ops: [{ op: 'increment', scope: 'global', key: 'calls' }] };" }, "after": null } } }
```

`hooks` is replaced as a unit: send both slots you want to keep. Saving a script on a service that
runs an old runtime answers `409 VS_RUNTIME_UPGRADE_REQUIRED`: call `deploy_virtual_service`, then
save again. Preview unsaved code with `try_virtual_service` + `draft_transactions` / `draft_hooks`.

**Script snippets** are saved scripts of a workspace, shared between virtual services:
`list_vs_script_snippets` (with `snippet_id` for source, revisions and usage),
`create_vs_script_snippet`, `update_vs_script_snippet`, `delete_vs_script_snippet`. Link one with
`script` or a `hooks` slot set to `{ "snippet_id": "...", "revision_id": "<currentRevisionId>" }`.
Links are pinned: editing or deleting the snippet changes nothing until the transaction is saved with
a new revision. Reads return a link as `{source, snippetId, revisionId, ...}`; send back only
`{snippet_id, revision_id}` (keep the link) or only `{source}` (detach). A link works only inside the
snippet's workspace. The CLI reads and writes them with `maxoperf list|create|update vs-script-snippet`
(plus `get` / `delete`; `--script` takes the source); virtual service files take `script`, `hooks` and `cases[].match` directly.

**Trying it first.** `sandbox_vs_transaction` runs ONE transaction against a sample request and a
sample starting state, without deploying anything or touching a real virtual service's data — its
result is unchanged from Round 1 (`scenarioTransition`, no `diff`/`scenario`). `try_virtual_service`
is the bigger tool: it runs the FULL priority walk across every transaction, in two modes.
**Scratch** (default) mutates nothing — start from declared-variable initials or pass a previous
`stateAfter` back in to chain steps, and optionally preview unsaved `draft_transactions` (pass
`get_vs_transaction` output straight through — server fields are stripped for you). **Live**
(`live: true`) requires `caller` (the raw session-key value) and runs against REAL live state — its
`response` is the mock's real public output (not redacted); `diff` is. A passthrough winner answers
`204` with header `x-maxoperf-vs-try: passthrough-not-forwarded` in both modes.

**Live state, callers, and clearing.** `get_virtual_service_state` is a straight (bounded) read —
optionally pass `caller` (a caller id from `list_vs_state_callers`, `"~everyone"`, or
`"~anonymous"` for callers that carried no session key) to see one caller's data too;
`runtimeSupportsState: false` means the VS runs an old runtime — redeploy it; `null` means it has
not polled its config yet. A value over 8 KiB shows as `{truncated: true, bytes}` there —
`get_vs_state_value` reads the full thing (redacted). To clear data: `delete_vs_state_value` (one
value), `forget_vs_state_caller` (one caller's whole bucket), `reset_vs_state_flows` (scenario
positions only, optionally VS-wide), or `clear_vs_state` (everything, VS-wide — 503
`VS_STATE_BUSY` means retry in a few seconds). A VS-wide reset/restore takes a short exclusive lock
— live stateful requests may 503 for its duration.

**Counters, flow positions, safe clear.** `set_vs_state_value { name, caller?, increment_by }`
adds atomically to a counter — declared, or one a transaction's behavior counts (instead of `value`; exactly one of the two) so it never
overwrites increments made by live traffic in between — `400 VS_STATE_NOT_COUNTER` for any other
type. `get_vs_flow_positions { flow }` counts callers per step of one flow (it includes the shared
`~everyone` bucket, so with no session key the count is 0 or 1);
`reset_vs_state_flows { flow, step }` then moves only the callers at that step back to the flow
start (flow+step cannot be combined with `caller_id`). `clear_vs_state` first takes a "Before clear"
backup (kind `pre_restore`, skipped when state is empty; one of the 3 newest, purged after 7 days)
that `restore_vs_state_backup` brings back. `try_virtual_service` always evaluates the saved
config (plus `draft_transactions`) and never calls the mock's public URL; live mode writes real
stored values.

`delete_virtual_service` is permanent: it stops a running service on its outpost first, then deletes its state + backups and frees the hostname (`stop_virtual_service` keeps it). Custom domains are not supported on MaxoPerf shared datacenters (`409 custom_domain_unsupported_on_shared_datacenter`).

**Backups & export.** `create_vs_state_backup` takes a manual snapshot (one of 20 manual slots,
freed by `delete_vs_state_backup` — an automatic or `pre_restore` backup can't be deleted this way,
they age out after 7 days). `restore_vs_state_backup` replaces all live state (taking a
`pre_restore` safety backup first). `export_vs_state` reads CURRENT live state in the backup
format without spending a slot — always redacted; the raw form is console-only. Uploading a backup
file is **console-only** (State → Backups & restore → Upload) — there is no curated tool and no
`call_platform_api` example for it, because that endpoint needs a real multipart file.

**One-click CRUD.** `create_vs_crud_resource { virtual_service_id, path: "/orders", scope }`
generates a full in-memory REST resource (list/get-one/create/update/patch/delete + 404-when-absent)
in one call. `scope: "session"` gives every session its own collection (one stored value, ≤ 1 MiB,
rewritten whole on every write); `scope: "global"` shares one collection and is the only scope a
`seed` array (items need a string `id`) may be used with — the seed is merged into a never-written,
everyone-scoped `object` variable, so items are served IMMEDIATELY and again after `clear_vs_state`.

## Dependencies (secrets, VS, tunnels, fleets — one picture)

**What it is.** Every secret, virtual service, tunnel and browser-fleet binding a test has, in one
list (`list_test_dependencies`), plus which tests/live runs currently use a given one
(`get_dependency_usage` — check this before deleting/stopping a dependency). `bind_test_dependency`
/ `unbind_test_dependency` are the curated way to attach one — prefer them over the raw
`PUT /virtual-services/bindings` / `PUT /tests/{testId}/secret-bindings` escape-hatch calls; they
route to the right per-kind endpoint for you. Workspace **config values** (non-secret, plaintext) bind the same
way with `kind: 'config'` and are listed in `configItems` - see "Config values" below.

**Manual vs. inline.** A binding's `origin` is `manual` (created explicitly, e.g. via
`bind_test_dependency`) or `inline` (created because the test's interactive model references it —
a `DependencyRef` chip in an HTTP `urlBase` or a browser `go`/`openWindow` step, see "Dependency
references" in `reference/browser-tests.md`). `unbind_test_dependency` only ever removes a manual
binding — to remove an inline one, remove the chip from the model instead (deleting the binding
directly is rejected with `409 binding_in_use_by_model`). A manual binding the model *also* still
references is kept as `inline` rather than deleted. On a VarioTest member, bindings inherited from
the master (`source: 'vario_master'`) are never removed — unbind them on the master.

**Which kind, when.** Use a **tunnel** when the target is running locally or not yet deployed (a
literal `localhost`/private URL never resolves for a remote runner). Use a **virtual service** when
the target depends on something you don't want to hit for real — a mock standing in for a flaky,
rate-limited or costly downstream. Use a **browser fleet** binding when the test's own SCRIPT drives
custom WebDriver/Playwright automation and needs a live endpoint to connect to mid-run (injected as
`MAXOPERF_FLEET_<name>_WEBDRIVER_URL` / `_PLAYWRIGHT_URL` / `_CDP_URL` / `_TOKEN`; `_CDP_URL` has no token, so
send `Authorization: Bearer <_TOKEN>`, Chromium only, and set a generous connect timeout such as 60 s because
the first connect starts Chrome: 7.1 s cold vs 3.5 s warm in testing; the fleet's Playwright minors are a
rolling set, now 1.59/1.58/1.57/1.56/1.63, always including the runner's, and an explicit
`X-Playwright-Version`/`?pwVersion=` outside it gets HTTP 428; a script's video/HAR/console live on the fleet's
Sessions tab, not the run's tabs) — different from the standalone
browser-fleet feature above, which the user's OWN client drives directly, outside any MaxoPerf run.
Use a **secret** for credentials, always (never a literal in the script). Add an **EUX probe**
(below) when a performance test also needs a real-browser UX read while the load runs.

**Run dependency leases vs. bindings.** A binding is test-level config; `get_run_dependencies`
shows what a specific RUN actually prepared/held (virtual services/tunnels/fleets it started, with
lease state and timestamps) — secrets are not leased and never appear there; the config values the run
injected are in its `configValues` array. A run that can't
prepare a dependency fails loudly with `failure_cause: "dependency_unavailable"`, naming which one
and why.

**Tool arguments.** `create_tunnel`/`create_browser_fleet` take an optional `workspace_id`
(default: the account's oldest active workspace); `list_tunnels`/`list_browser_fleets` take an
optional `workspace_id` filter. `get_tunnel_stats` takes `window_minutes`/`step_seconds`, or
`from`/`to` ISO-8601 (takes precedence — e.g. a run's time range; span ≤ 7 days).

| Tool | Args | Returns |
| --- | --- | --- |
| `list_test_dependencies` | `{ test_id }` | `{ testId, items: [{ kind, entityId, name, envNames, state, url, autoStart, origin: 'manual'\|'inline', source: 'test'\|'vario_master', sourceTestId?, sourceTestName?, bindingId? }], warnings }`. Supersedes `list_virtual_service_bindings` for the full picture. |
| `bind_test_dependency` (write) | `{ test_id, kind: 'virtual_service'\|'tunnel'\|'browser_fleet'\|'secret'\|'config', entity_id, env_var_name?, auto_start? }` — `env_var_name` is the REQUIRED stem `[A-Z][A-Z0-9_]*` (≤40 chars) for virtual_service/tunnel/browser_fleet; OPTIONAL and must match `SECRET_[A-Za-z0-9_]{1,120}` for secret (omit to inherit the secret's own name) and `CONFIG_[A-Za-z0-9_]{1,120}` for config (omit to inject under the key name). `auto_start` only accepted for kind=virtual_service; fleet bindings have no auto-start flag (the run always starts a bound fleet). | The created/updated binding (upsert — re-binding updates the env var name and, for virtual_service, `auto_start`, which resets to `true` when omitted). |
| `unbind_test_dependency` (write) | `{ test_id, kind, entity_id }` | Removes the test's own manual binding: `404` when there is none (`binding_not_found`; `tunnel_not_found` / `browser_fleet_not_found` for those kinds) (bindings inherited from a VarioTest master are never removed), `409 binding_in_use_by_model` when it only exists because the model references it inline — remove the chip from the model instead. A manual binding the model still references is kept as inline. Secret and config unbind preserve the other manual rows of that kind. |
| `get_run_dependencies` | `{ run_id }` | A run's dependency leases (VS/tunnel/fleet it prepared/held), state + `startedByRun` + timestamps; aggregated from every child on a composite parent. Secrets are never leased/listed here. Also `configValues: [{ configValueId, name, envName, value, source, childRunId, memberLabel }]` - the frozen config values the run injected. |
| `get_dependency_usage` | `{ kind: 'secret'\|'virtual_service'\|'tunnel'\|'browser_fleet', entity_id }` | Which tests/live runs use it — check before deleting/stopping a dependency. For a config value use `get_config_value_usage`. |
| `set_eux_probe` (write) | `{ test_id, probe_test_id }` (`null` clears it) | Points a single performance test at a browser test that runs alongside its load as an **EUX probe** (real-browser UX under load). Only valid single performance test → browser test, same workspace; else `400 eux_probe_invalid_target` (`details.reason`, `not_found` for a missing probe test); setting a probe needs the `browser_testing` plan entitlement (`403 eux_probe_requires_browser_testing`). |
| `list_workspace_notification_rules` | `{ workspace_id }` | `{ rules: [{ id, workspaceId, integrationId, trigger, tagFilter, enabled, createdBy, createdAt, updatedAt }] }` |
| `upsert_workspace_notification_rule` (write) | `{ workspace_id, rule_id?, integration_id, trigger, tag_filter?, enabled? }` — omit `rule_id` to create, send one to replace its FULL config (never a partial patch — an omitted `tag_filter`/`enabled` resets to none/`true`); `trigger` ∈ `run_finished`/`run_passed`/`run_failed`/`run_cancelled`/`run_status_changed`/`dependency_preflight_failed`/`tunnel_disconnected_during_run`/`criteria_breached`/`virtual_service_failed`/`browser_fleet_failed` | The created/updated rule. Requires workspace admin. |
| `delete_workspace_notification_rule` (write) | `{ workspace_id, rule_id }` | Deletes the rule. Requires workspace admin. |

## Config values (non-secret workspace settings)

**What it is.** A workspace-level list of named plaintext values (`BASE_URL` -> `https://staging.example.com`)
that tests bind exactly like secrets and receive as env vars. Any workspace **viewer** can read them
(`list_config_values`, values included); only an **editor** can create, edit or delete. Because the value
is visible to every viewer, **never put credentials in a config value - use a workspace secret.** The key
is immutable (to rename, create a new value); a workspace holds up to 200 values of up to 64 KiB each, and
a run's injected config totals at most 512 KiB (`400 config_values_too_large` at run start otherwise).

| Tool | Args | Returns |
| --- | --- | --- |
| `list_config_values` | `{ workspace_id }` | `{ configValues: [{ id, name, value, version, createdAt, updatedAt, createdBy, updatedBy }], canEdit }` |
| `create_config_value` (write) | `{ workspace_id, name, value }` - `name` matches `[A-Za-z_][A-Za-z0-9_]{0,127}` | `{ configValue }`; `409 config_value_name_taken`, `400 config_value_invalid`, `config_value_limit` |
| `update_config_value` (write) | `{ workspace_id, config_value_id, value }` | `{ configValue }` with `version` bumped (the key never changes: `config_value_key_immutable`) |
| `delete_config_value` (write) | `{ workspace_id, config_value_id }` | `{ workspaceId, configValueId, deleted: true }`; `409 config_value_in_use` carries the usage in `details` - unbind first |
| `get_config_value_usage` | `{ workspace_id, config_value_id }` | `{ configValueId, tests: [{ testId, name, projectId, envName, origin }], hiddenCount, notificationIntegrations: [{ id, name }] }` |

**Binding to a test.** `bind_test_dependency { test_id, kind: 'config', entity_id: <config value id>, env_var_name? }`
and `unbind_test_dependency { test_id, kind: 'config', entity_id }` - same gesture as every other kind.
`env_var_name` is OPTIONAL and must match `CONFIG_[A-Za-z0-9_]{1,120}`; omit it and the value is injected
under its key name verbatim. `list_test_dependencies` returns config bindings in a separate `configItems`
array (value included, never in `items`). Inline: a `{ kind: 'config', configValueId, envName }` chip is
accepted everywhere a `{ kind: 'secret' }` chip is (HTTP header/query values, browser step values and
scenario variables) and renders `${MAXOPERF_RUNTIME__<envName>}`. Precedence when the same env name
collides: secrets > config > VS/tunnel/fleet env; a VarioTest member's config wins over its master's.

**Runs.** Every run freezes the config values it injected; `get_run_dependencies` returns them in
`configValues: [{ configValueId, name, envName, value, source, childRunId, memberLabel }]` (not leases). A
`run_snapshot` rerun reuses the frozen values even if the value was since edited or deleted; a
`current_test` rerun reads the live bindings.

**Other consumers (via `call_platform_api`, no curated tool).** A notification-integration webhook's
`config.headers[]` / `config.queryParams[]` items accept `{ name, configValueId }` beside literal values (a
header can also use `secretId`). A virtual service's custom TLS certificate takes
`PUT /virtual-services/{id}/custom-cert { certConfigValueId, keySecretId }` - the certificate may be a
config value, the private key must always be a secret. `POST /tests/sample-request` headers accept
`{ name, configValueId }`.

## EUX probe (browser UX under load)

**What it is.** A single performance test can point `euxProbeTestId` (`set_eux_probe`) at a browser
test in the same workspace; the platform runs that browser test alongside the load as a probe, so
you get real-browser UX numbers (not just server-side latency) while the target is under load.

**When to reach for it.** The user wants to know "does the page still feel fast while it's under
load", not just whether the backend held up. Only valid single performance test → browser test,
same workspace, not itself, not a VarioTest master — every other combination is rejected with
`400 eux_probe_invalid_target` naming the reason (`details.reason`). Setting a probe also needs the
`browser_testing` plan entitlement (`403 eux_probe_requires_browser_testing`). Pass
`probe_test_id: null` to clear it.

## Workspace notification rules

**What it is.** One rule set per workspace (`list_workspace_notification_rules`,
`upsert_workspace_notification_rule`, `delete_workspace_notification_rule`) instead of per test —
covers the run-lifecycle triggers plus five ecosystem ones: `dependency_preflight_failed`,
`tunnel_disconnected_during_run`, `criteria_breached`, `virtual_service_failed`,
`browser_fleet_failed`. An optional `tag_filter` scopes a rule to tests/runs carrying at least one
of those tags. `upsert_workspace_notification_rule` always takes the FULL desired config (send
`rule_id` to replace an existing rule's config, omit it to create) — never a partial patch; on a
replace, an omitted `tag_filter`/`enabled` resets to none/`true`.

## Workspace alerts, APM integrations and Git connections

**What runs and what does not.** Alert rules (metric threshold + duration + scope + severity, routed to
existing notification integrations) with maintenance windows, and Git repository connections (provider,
repo, branch, test path, run trigger), are saved as configuration only: no alert is evaluated and no Git
sync or webhook runs yet (`evaluationEnabled`/`syncEnabled` are `false`). Never tell the user a rule
"will fire" or a repo is "synced". For "tell me when a run fails or a criterion breaches" use workspace
notification rules, which do run. APM integrations are different: see below.
Tools: `list/upsert/delete_alert_rule`, `list/upsert/delete_alert_maintenance_window`,
`list/upsert/delete_apm_integration` + `test_apm_integration`, `get_test_apm`, `set_test_apm`,
`get_run_apm`, `list/upsert/delete_git_connection`.

**APM delivery.** Datadog, New Relic and Dynatrace connections deliver, for every run of a test that
attaches them: run metrics while the run is live, start and finish markers, trace headers on generated
requests, and server metrics pulled from the APM into the run's metrics explorer. Grafana Cloud and
Honeycomb are configuration only (`deliverySupported: false`): nothing is sent to them. A connection
alone sends nothing: attach it to a test. API keys are workspace secret ids, never values; importing server
metrics needs the second `query_secret_id`, and New Relic needs `account_id` for markers and import.
Whether a run was delivered is only what `get_run_apm` says. Tagging state `partial` or `not_confirmed`
means the headers were not proven to be sent by every runner: report it as such.

**Tagging covers** HTTP(S) requests of JMeter, Gatling (`.scala` and MiniPerf YAML), k6 (`k6/http`, `k6/ws`),
Locust, Selenium and Playwright, without editing the script. **Not tagged:** gRPC, JDBC, raw TCP and other
non-HTTP protocols; `k6/browser`, `k6/websockets` and `k6/experimental/websockets`; WebSocket upgrades
except Gatling and `k6/ws`; every other executor (vegeta, ab, siege, grinder, molotov, robot, junit,
testng, nunit, wdio and the rest); Playwright `.js`/`.cjs`/`.mjs` files run through the Selenium executor;
external clients of a browser fleet; new browser tabs the driver's extra headers do not follow.

**Attach to a test.** `set_test_apm` replaces the whole set (`[]` detaches all); at most one connection per
provider and 10 queries each. A query is `preset` (`latency_p95`, `error_rate`, `cpu`, `memory`) with
`service`, or a raw `query` (Dynatrace may add `entity_selector`); adding or changing a raw query needs
workspace admin (`apm_raw_query_requires_admin`). Other errors to report verbatim:
`apm_provider_unsupported`, `apm_account_id_required`, `apm_query_secret_required`, `apm_query_invalid`,
`apm_duplicate_provider`, `apm_in_use`. Multi-test runs use the parent test's attachments.

**Dynatrace token types.** `site` is the environment id in `https://<id>.live.dynatrace.com` or
`https://<id>.apps.dynatrace.com`. The token used to read (query secret, else the ingest secret) decides the
query language. **Classic** (`dt0c01.`): send with `metrics.ingest`, `events.ingest`; read with `metrics.read`;
a raw query is a metric selector, optionally with `entity_selector`. **Platform** (`dt0s16.`): send with
`openpipeline:metrics:ingest`, `openpipeline:events:ingest`; read with `storage:metrics:read`,
`storage:buckets:read`, `storage:smartscape:read` (presets), `storage:events:read` for raw queries on events;
a raw query is DQL that returns a time series (`timeseries`, or `fetch ... | makeTimeseries`), without
`from:`, `to:`, `timeframe:` or `entity_selector`. Number and string result fields become series dimensions, so
drop computed scalar columns; the series of one query (up to 20) are averaged into one line; `fetch` queries can
be billed per scanned data and repeat about every minute during a live run; swapping between the token types
makes existing raw queries fail until rewritten. The connection test checks metric reading only.

As code (test file; `integration` is the key of the connection's own file, so a New Relic connection
exported by `pull` is `new-relic`). Leaving `apm` out never changes the attachments; only `apm: []` detaches:

```yaml
apm:
  - integration: maxoperf://apm-integration/datadog
    traceSamplePercent: 100   # sendMetrics, tagRequests default true; sendMarkers defaults to the connection's
    queries:
      - { key: cpu, preset: cpu, service: checkout }
      - { key: queue_depth, label: Queue depth, unit: msgs, query: 'avg:rabbitmq.queue.messages{queue:orders}' }
```

A single-test export omits `apm` (warning `apm_section_requires_workspace_export`); export the workspace to
get it. A connection that cannot be exported (secret deleted) is left out with a warning, and applying that
file detaches it.

Tool arguments (all take `workspace_id` except `get_test_apm`, `set_test_apm` and `get_run_apm`; `upsert_*` creates when the id is omitted, patches when sent; writes need workspace admin):

| Tool | Args | Returns |
|------|------|---------|
| `list_alert_rules` | | `{rules, evaluationEnabled:false}` |
| `upsert_alert_rule` (write) | `rule_id?`, `name`, `metric` (`p95_latency_ms`/`error_rate_pct`/`rps`), `operator` (`above`/`below`), `threshold`, `duration_minutes`, `scope_kind` (`all`/`tags`), `tag_filter?`, `severity`, `destination_ids` (notification integration ids), `respect_maintenance?`, `enabled?` | the rule |
| `delete_alert_rule` (write) | `rule_id` | deleted |
| `list_alert_maintenance_windows` | | `{windows}` with derived `state` |
| `upsert_alert_maintenance_window` (write) | `window_id?`, `name`, `scope_kind`, `tag_filter?`, `starts_at`, `ends_at` | the window |
| `delete_alert_maintenance_window` (write) | `window_id` | deleted |
| `list_apm_integrations` | | `{integrations, deliveryEnabled}`; `status` is `configured`/`verified`/`needs_attention`, `deliverySupported` per provider |
| `upsert_apm_integration` (write) | `integration_id?`, `provider` (`datadog`/`new_relic`/`dynatrace`/`grafana_cloud`/`honeycomb`, create only), `site?`, `api_key_secret_id` (a workspace secret id), `query_secret_id?`, `account_id?`, `entity_selector?`, `send_markers?`, `tags?` | the integration |
| `delete_apm_integration` (write) | `integration_id` | deleted |
| `test_apm_integration` (write) | `integration_id` | `{supported, ok, message, checks, integration}`; ingest and query checks for `datadog`/`new_relic`/`dynatrace` |
| `get_test_apm` | `test_id` | `{attachments, presets}` |
| `set_test_apm` (write) | `test_id`, `attachments[]` (`integration_id`, `send_metrics?`, `send_markers?`, `tag_requests?`, `trace_sample_percent?`, `queries?` of `{key, label?, unit?, preset?, service?, query?, entity_selector?}`) | `{attachments, presets}`; whole-set replace; unknown or camelCase fields are refused; omitted `queries` are removed, omitted `send_markers` keeps the current value, other omitted settings reset |
| `get_run_apm` | `run_id` | `{targets, tagging}`; each direction is `{status, lastSuccessAt, lastError}` |
| `list_git_connections` | | `{connections, syncEnabled:false}` |
| `upsert_git_connection` (write) | `connection_id?`, `provider` (`github`/`gitlab`/`bitbucket`), `repository` (`owner/name`), `branch`, `test_path`, `run_on` (`push`/`pull_request`/`manual`) | the connection |
| `delete_git_connection` (write) | `connection_id` | deleted |

## PDCs (execution locations)

**What a PDC is.** Private Data Center = an **Outpost site**: a place running the MaxoPerf outpost
agent that can host per-VS pods and browser-fleet runners. Two kinds:

- **`visibility: "system"`** — a shared, MaxoPerf-operated PDC. The **Shared Sandbox** is the
  always-present one: every account can place a fleet or virtual service there with zero
  infrastructure of their own.
- **`visibility: "account"`** — a self-hosted PDC the caller's own workspace registered (BYOC —
  bring your own compute).

`list_execution_locations` returns both kinds merged in `byoc.privateDatacenters`, plus curated
managed cloud regions in `managed.providers` (for protocol-test/run location plans — unrelated to
PDC placement).

**Placement preference order** (cheapest/most-available first): a **shared system-catalog PDC**
(Shared Sandbox — no setup needed) → an **alive, healthy user-owned BYOC PDC** (if the account has
one) → a **managed cloud region** (for run/test location plans that don't use PDCs at all, e.g.
protocol tests). Default to the shared PDC unless the user has their own and prefers it (data
residency, network proximity to their real backend, etc.) — ask rather than assume if it's
unclear which they want.

## `locationPlan` — where a test's runners go

`create_test` (the MCP tool) takes the simple flat form: `managed_regions`, `cloud_provider`,
`private_datacenter_id`. Anything richer — several locations, per-location runner counts, a
managed/BYOC mix — is a `locationPlan` object sent through `call_platform_api` to
`POST /v1/tests` or `PATCH /v1/tests/{testId}`.

Managed AWS regions are only `us-east-1`, `eu-west-1` and `ap-southeast-1`; any other AWS region id is rejected (400). Discover valid ids with `list_execution_locations`.

**Every key lives at exactly one level.** The common failures are putting a row key on the plan
(`property cloudProvider should not exist`) or a plan key on a row (`property managedRegions should
not exist`) — unknown properties are rejected outright, they are not ignored.

```jsonc
// ✅ Modern form — `rows`, one entry per location, each with its own runner count
{ "name": "call_platform_api", "arguments": {
  "method": "PATCH", "path": "/v1/tests/tst-0123456789",
  "body": { "locationPlan": { "rows": [
    { "kind": "managed", "cloudProvider": "aws", "region": "us-east-1", "runnerCount": 4, "weight": 2 },
    { "kind": "managed", "region": "europe-west1", "runnerCount": 2 },
    { "kind": "byoc", "privateDatacenterId": "pdc-0123456789", "runnerCount": 1 }
  ] } } } }

// ✅ Legacy flat form — one implied runner per entry. `rows` and these two are ALTERNATIVES:
//    send `rows`, or send these; never mix them in one plan.
{ "locationPlan": { "managedRegions": ["us-east-1", "europe-west1"],
                    "privateDatacenterIds": ["pdc-0123456789"] } }

// ❌ `cloudProvider` is a ROW key, never a plan key
{ "locationPlan": { "cloudProvider": "aws", "rows": [ … ] } }
// ❌ `managedRegions` is a PLAN key, never a row key
{ "locationPlan": { "rows": [{ "kind": "managed", "managedRegions": ["us-east-1"], "runnerCount": 1 }] } }
```

**Row keys** — `kind` (`'managed' | 'byoc'`, required); `region` (required when `kind: 'managed'`);
`privateDatacenterId` (required when `kind: 'byoc'`); `cloudProvider` (`aws`/`gcp`/`azure`, optional —
only needed when a region id exists under more than one provider); `runnerCount` (required integer,
**1–500**); `weight` (optional, 0.01–1 000 000, splits total virtual users across locations, default 1);
`id` (optional client key).

**Bounds** — `rows` ≤ 32 entries · `managedRegions` ≤ 10 · `privateDatacenterIds` ≤ 20 ·
`runnerCount` ≤ 500 per row. Region ids must be real `list_execution_locations` ids, not
guesses at a cloud's own naming.

## Plan limits — read them before composing the request

Runner counts, virtual users and test duration are all capped by the account's billing plan, and the
cap is enforced at `create_test`/`start_run` time with messages like `Plan limits 10000 concurrent
VUs; requested 50000` or `Plan limits tests to 20 minutes`. Those are correct answers, not bugs — but
the user gets a better one if you read the ceiling first and say so up front, instead of proposing a
plan that is going to bounce.

```jsonc
// 1. Which plan is this account on?
{ "name": "call_platform_api", "arguments": { "method": "GET", "path": "/v1/billing/summary" } }
//    → { "planSku": "…", "subscriptionStatus": "…", … }

// 2. What does that plan allow?
{ "name": "call_platform_api", "arguments": { "method": "GET", "path": "/v1/billing/plans" } }
//    → { "plans": [ { "sku": "…", "limits": { … }, "consumables": [ … ] } ] }
//    Match `sku` to step 1's `planSku` and read its `limits`.
```

The `limits` block carries `maxConcurrentVus`, `maxConcurrentRunners`, `maxConcurrentRuns`,
`maxTestDurationMinutes`, `maxWorkspaces`, `maxProjectsPerWorkspace`, `retentionDays`,
`allowedEngines`, and the BYOC/SSO/APM entitlement flags. **`-1` means unlimited.** Live
consumption against the metered dimensions is `GET /v1/billing/quotas`.

When the user asks for more than the plan allows, say what the ceiling is and offer the largest
run that fits — do not silently shrink the request, and do not send it knowing it will be rejected.

**Prepaid credit.** The console sells plans by PayPal subscription only. Some accounts still hold a prepaid
credit balance from earlier one-time payments or a grant. `GET /v1/billing/credit` returns the
balance, the ledger and — for a credit-funded plan — `fundingSubscription`. `subscriptionStatus:
"past_due_credit"` means the balance did not cover the renewal: the plan and its limits stay in force
until `fundingSubscription.graceEndsAt`, then the account moves to `free` (the balance is kept).
Paying needs the customer's approval in PayPal, so never try to pay from an agent: point the user to
**Billing → Plans**, or for a credit-funded plan to **Subscribe with PayPal** on **Billing → Overview**.
Prepaid credit does not expire and is not refundable.

## On-demand browser inspection (`inspect_url`)

**What it is.** Spins up (or reuses) a real browser — via the same placement preference order
above — navigates to a public URL, and returns the JS-rendered page: DOM/text/outline, same shape
family as `read_page_dom`.

**When to reach for it vs. `fetch_url`/`read_page_dom`.** Those two are static-HTML-only — no
JavaScript execution. They're the first thing to try (cheaper, faster). Reach for `inspect_url`
when the target is a single-page app or otherwise renders its real content client-side, and
`read_page_dom` comes back empty, or you need to see the page as a real browser would while
planning a browser test's selectors.

## Driving a browser (`browser_run`)

**What it is.** `inspect_url`'s multi-step sibling: instead of loading one URL and returning its
rendered DOM, it DRIVES the same fleet browser through an ordered list of steps
(`goto`/`click`/`fill`/`waitFor`/`evaluate`/`extract`/`screenshot`) against ONE page, in a single
call, and reuses the same `loadrigo-inspect` fleet + placement order.

**When to reach for it vs. `inspect_url`.** `inspect_url` is a snapshot — one page load, one
rendered-DOM read. Reach for `browser_run` when the task requires DOING something first: signing
in, clicking through a flow, filling and submitting a form, then reading what the browser shows
afterward or capturing a screenshot of the result.

**Step semantics.** Steps run in order; the tool stops after the first failed step (later steps
come back `skipped` rather than being attempted, so the result count always matches the step
count). Every `goto` step is SSRF-guarded exactly like the initial url. `screenshot` steps return
a base64 PNG appended to the top-level `screenshots` array.

## Datasets, shared CSV and CSV repair

A **dataset** is a row-level table a test binds to (`get_test_data_bindings`); a **shared CSV file** is the uploaded source a dataset column reads. Use `list_datasets` / `list_csv_files` to find them; both report who uses what (`linkedTestCount`, `usedByDatasets`).

- **Parse options** (delimiter `, ; tab |`, encoding `utf-8 / utf-16 / iso-8859-1 / windows-1252`, quote `" '`, first-row-is-header) are chosen at import (`POST /v1/datasets/sniff`, `POST /v1/workspaces/:id/csv-files` via `call_platform_api`), applied when the file is parsed and **persisted on the file**; every later preview, export and run reads it the same way.
- **Repair:** a dataset flagged `isCorrupted` has malformed rows. `scan_dataset_repair` lists each issue with the fixes the server can apply (`eligibleActions`); then `apply_dataset_repair` with one decision per line (`escape` doubles stray quotes, `exclude` drops the row, `keep` leaves it). The original file is never modified: a repaired copy becomes a new dataset revision and the dataset is re-scanned. Show the user the `escapePreview` and ask before excluding rows.

Tool returns (exact shapes):

| `list_datasets` | `{ workspace_id }` | `{ datasets: [{ id, name, sourceType, rowCount, columnCount, isCorrupted, activeRevisionNumber, linkedTestCount, csvFileId, updatedAt }] }`. Read-only. `isCorrupted` = malformed CSV rows (`scan_dataset_repair`); `linkedTestCount` = distinct tests that bind it. See `reference/platform-features.md` "Datasets, shared CSV and CSV repair". |
| `list_csv_files` | `{ workspace_id }` | `{ csvFiles: [{ id, filename, fileSizeBytes, rowCount, columnCount, delimiter, encoding, quote, hasHeader, usedByDatasets, linkedTestCount, uploadedBy }] }`. Read-only; the parse options are the ones persisted at import. |
| `scan_dataset_repair` | `{ workspace_id, dataset_id }` | `{ source: 'file'\|'recorded', scannedRows, scannedAt, canApply, issues: [{ line, errorType, message, rawLine, eligibleActions, escapePreview, explanation }] }`. Read-only server scan of the stored CSV. |
| `apply_dataset_repair` | `{ workspace_id, dataset_id, decisions: [{ line, action: 'escape'\|'exclude'\|'keep' }] }` | `{ revisionNumber, escaped, excluded, kept, skipped, csvFileId, scan }`. Writes a NEW shared CSV and a new dataset revision, then re-scans. Needs editor; lines shift after an exclude, so scan again before a second apply. |

## Test data in scripts

**What it is.** A test's data bindings (CSV files from Datasets, bound in the console's `Data` tab)
land at a stable path inside every runner: `MAXOPERF_DATA_DIR` (`/work/run/data`) plus one
`MAXOPERF_DATASET_<SLUG>_CSV` env var per binding, pointing at `<dataDir>/<slug>.csv`. The `slug` is
frozen on the binding at bind time — renaming the dataset, or swapping it for a different dataset on
the same binding, never moves the file or changes the env var name. `get_test_data_bindings
{ test_id }` (`reference/mcp-tools.md`) returns every binding's `slug`, `relativePath`,
`containerPath`, `envVar`, `columnNames[]` and `scriptVariable`, plus `executionContext.dataDir` /
`dataDirEnvVar` — read it before telling a user where their CSV is, rather than guessing the path.

**When to reach for it.** The user asks "where does my CSV go", "what env var has my test data", or
wants a script to read a bound dataset. Also reach for it before writing a script that consumes test
data, so the generated code uses the real slug/env var instead of a placeholder.

**Two routes — use one, not both.** For k6, Locust and Gatling, MaxoPerf can auto-inject the CSV
read via the `@maxoperf-data-bindings` marker, or the script can read the file itself from the env
var (self-read requires every binding's EOF mode to stay `recycle`):

- **Auto-inject (route a).** Place the marker as a comment alone on its own line where the injected
  code belongs — `// @maxoperf-data-bindings` (k6, Gatling) or `# @maxoperf-data-bindings`
  (Locust), exactly once across the test's scripts — then reference `scriptVariable`:
  - k6: marker inside the default function (the injected code may `return` on exhaustion under a
    `stop` EOF mode), then `<scriptVariable>.<column>`.
  - Locust: marker inside the task, then `<scriptVariable>["<column>"]` — `scriptVariable` already
    carries the `self.` prefix (e.g. `self.maxoperf_row_checkout_skus`), never add another.
  - Gatling: marker where the `.feed` belongs in the scenario chain — MaxoPerf inserts the `.feed`
    itself, never add your own — then reference columns as `#{column}`. `scriptVariable` is `null`
    for Gatling (the feed session key isn't a script-visible variable).
- **Self-read (route b).** Open `containerPath` (or the file at `envVar`) directly and parse the
  CSV yourself. Works on any engine because of the unpatched-self-read run path, but the binding's
  EOF mode must stay `recycle` — a `stop` EOF mode on a self-read script, or an ambiguous marker
  (twice, or two marked scripts), is refused at run start with `422 dataset_eof_unsupported`.

**JMeter** only has one route: exactly one `CSVDataSet` per binding whose `filename` is `<slug>.csv`
or `data/<slug>.csv` (a binding with no matching `CSVDataSet`, or two, keeps the run from starting)
— MaxoPerf points it at the delivered file; `scriptVariable` is `null` (the `CSVDataSet`'s own
`variableNames` are the column names). A `.jmx` with any `CSVDataSet` is always patched, so an
env-var filename is not supported there.

**MiniPerf YAML + apiritif** get `data-sources` added automatically; other MiniPerf-wrapped engines
follow their own engine's route above (`eofCapability.resolvedExecutor` in the response reflects the
underlying engine, not `miniperf`, so a MiniPerf-wrapped k6/Locust script still counts for
`scriptVariable`). Engines not listed here (Playwright, uploaded Selenium scripts, …) always self-read via the env
var.

**Browser builder tests** (AI steps or visual steps) read columns by name: `data:COLUMN` in an AI
line, `${COLUMN}` in a visual step's typed value, selected option, `go` address, locator, echo,
`storeString` value, or text/value/title check. Anything else is refused by name with a 422
`dataset_column_*` code: script, `if`, `editContent`, `openWindow`, Page contains, scenario
variables, other fields, a referenced column not matching `^[A-Za-z_]\w*$`, other `{}` braces in the
same field, and script that reads a variable holding a column or a page value. One row per iteration per virtual user; `recycle` and `stop` both work. A compile on run
uses the first row and the load starts there again. Runtime AI steps are not available with datasets.

**Renaming.** Changing a binding's `slug` (via `PUT /tests/{testId}/data-bindings`,
see "Writing bindings" below) renames the file, the env var, and — for k6/Locust — the injected
variable. Warn the user: scripts that reference the old names must be updated to the new ones.

**Writing bindings.** Writes go through the escape hatch — no curated `set_test_data_bindings` tool (a full-replace write
tool risks silently dropping other bindings). Rename the file backing an existing binding:

```jsonc
// PUT /tests/{testId}/data-bindings is a FULL REPLACE — GET first, then send EVERY binding back,
// each with its slug (unchanged ones keep their current slug; the one you're renaming gets the new
// slug). Copy these write fields from the GET response unchanged: datasetId, datasetRevisionId,
// entityId, variantId, distribution, position, localOverrides, scope — an omitted one is NOT kept:
// distribution resets to "split", a pinned datasetRevisionId is unpinned, localOverrides/scope are
// cleared. Omit eofMode to keep the current EOF mode (sending eofMode on an artifact whose
// eofCapability.supported is false is refused with 422 dataset_eof_unsupported). Send nothing
// else — echoing any response-only field (id, testId, effectiveEofMode, relativePath,
// containerPath, envVar, columnNames, scriptVariable, …) is rejected with 400.
{ "name": "call_platform_api", "arguments": {
  "method": "PUT", "path": "/tests/{testId}/data-bindings",
  "body": { "bindings": [
    { "datasetId": "ds-0123456789", "datasetRevisionId": "dsr-0123456789", "distribution": "replicate",
      "position": 0, "localOverrides": null, "scope": null, "slug": "checkout-skus-v2" },
    { "datasetId": "ds-0987654321", "distribution": "split", "position": 1, "slug": "users" }
  ] } } }
```

Renaming the slug renames the file, the env var, and (for k6/Locust) the injected row variable —
warn the user that scripts using the old names must be updated.

## Dataset Library (ready-made test data)

Free catalog of ~97 datasets across 18 industries + 8 categories (credentials, search terms, addresses per country, payments sandbox cards, …). Flow: `list_dataset_library` (full concise catalog — filter it yourself by group/title) → `get_dataset_library_item` to check columns/preview → `use_dataset_library_item` `{ workspace_id, slug, name?, row_count? }` to add an editable copy to a workspace (returns `{ datasetId, name, rowCount, csvFileIds }`; `rowCount` may be clamped) → bind it to a test in the console (Test → Test data → "Add from Dataset Library" does add + bind in one step), or via `call_platform_api` `PUT /tests/{testId}/data-bindings` after reading the current bindings with `get_test_data_bindings` (verify the request body arrives as a JSON object, not a double-encoded string — known `call_platform_api` body issue). Console: /datasets/library. Guests can browse (`list_`/`get_`); adding needs a signed-in workspace editor.

## Sync start (runners start together)

A multi-runner run waits at a barrier: every runner finishes booting and loading the test, then all start together. This is the default; pass `sync_start: false` to `start_run`/`rerun_run` (or untick it in the console) to let each runner start as soon as it is ready.

- `get_run_status` shows `syncStart`, `readyRunners` / `plannedRunners`, `startDeadlineAt`, and `startReleasedAt` + `startReleasedReason` (`all_ready` | `force`) once released.
- `force_start_run { run_id }` releases a waiting run now with the runners that are ready (write tool; refused in read-only sessions). 409 `not_waiting` if the run is not waiting, 409 `not_applicable_for_fleet_run` for a browser-fleet run.
- The wait is capped (default 15 minutes, incl. dependency prepare for composite members); if not every runner is ready by then the run is cancelled with cause `sync_start_timeout`. Never force start or opt out when verification is required. Check `startVerificationPending` and `forceStartBlockedReason` even if all runners look ready.
- A run that starts its runners together gives the test script `MAXOPERF_RUN_START_RELEASED_AT`: the shared
  start instant in epoch milliseconds (k6: `__ENV.MAXOPERF_RUN_START_RELEASED_AT`). The variable is absent when
  that instant is unknown (sync start off or not applicable), so check that it is set.
- Runners on old or pinned runner images, and runners without a control channel, start immediately and are not waited for. Single-runner runs and browser-fleet runs are unaffected.

## Startup virtual user previews

Use `preview_startup_vu_allocation { test_id }` to check a saved test's startup VUs before launch.
A test editor can include `draft` overrides. For a test with no saved ID, use
`preview_draft_startup_vu_allocation { project_id, draft }` with project editor permission. Supply
the current test authoring inputs. `draft` accepts `engineKind`, `authoringMode`, `interactiveKind`,
`browser`, `browsers`, `privateDatacenterId`, `loadProfile` and `locationPlan`. Send the full
`loadProfile` and `locationPlan` objects when changing them. Use execution locations from
`list_execution_locations`.

An `exact` result gives the total and the location row, browser and runner slot breakdowns.
A `native` result means the engine owns its startup load. An `unresolved` result means the
server cannot determine the allocation yet, such as for an unsaved upload. For `invalid`,
report the returned constraint or message. These tools leave the test and its runs untouched.
After launch, read the run's startup allocation snapshot for the admitted distribution.

The MaxoPerf CLI provides `preview-startup-vus test <id>` with optional `--data JSON|@file` overrides
and `preview-draft-startup-vus test --project-id <id>` with the draft flags.

## Late results

Results can arrive late while a run is still producing them. Read these fields before you say a run stopped.

- `get_run_results` (JSON): `resultsFreshness.ageMs` is the time since the newest sample was measured, and `resultsFreshness.arrivalAgeMs` is the time since results last arrived (`lastArrivalAt`). A large `ageMs` with a small `arrivalAgeMs` means results are late, not stopped. `ingestionDelay.storageDelayMs` is the time from arrival to being stored, and may be null. `currentVusAt` is when the current users number was measured.
- `get_runner_health`: `lastHeartbeatAt` on a runner stats row is the runner's real last heartbeat time (UTC). The row's `eventTime` is the time of the stats.
- `get_live_controls`: `acknowledgedAt` on a control is when the runners confirmed the new number. It is null until every targeted runner applied it.

## Live controls (steering a running run)

**What it is.** Changes applied to a run WHILE it runs, without restarting it: the virtual-user
total, a requests/second cap, engine properties, data files a script reads, and pause/resume.
Every change is recorded as a numbered revision with a per-runner acknowledgement.

**When to reach for it.** The user is watching a live run and wants it different *now*: "double
the load", "cap it at 200 RPS", "pause it while I check the database", "flip the feature flag".
Also when they ask "what did I change?" — that is `get_live_control_history`. To change what the
NEXT run does, edit the test instead; to end a run, use `cancel_run`.

**Always read first.** Call `get_live_controls { run_id }` before any write. For each `kind` it
reports `nativeSupport` or `support` (unavailable when both are absent or null), `requires` + `requirementMet` (`false` =
the script lacks a precondition; tell the user exactly what `requires` names instead of calling
the write, which would return `422 CONTROL_PRECONDITION_UNMET`), and `writable` (false once the
run is not running).

**Per-executor support.**

| Control | Where it works |
| --- | --- |
| Virtual users | Certified timed MiniPerf journeys, k6 (the `externally-controlled` executor), JMeter (Concurrency Thread Group), Locust, Gatling (with the MaxoPerf helper) |
| Throughput | JMeter (Constant Throughput Timer), Gatling (with the helper), k6 (`externally-controlled` executor) — **approximate** (MaxoPerf moves VUs to approach the rate) |
| Pause / resume | Certified synchronized MiniPerf journeys, k6 (the `externally-controlled` executor), Locust, JMeter (Concurrency Thread Group), Gatling (with the helper) |
| Properties, config files | Executors other than MiniPerf (delivered as files a cooperating script reads; JMeter and Locust apply properties live) |

**Review a JMeter terminal session before registration.** Use the [MiniPerf terminal guide](https://github.com/MaxoPerf/miniperf/blob/e3dbc923d9f963b1cad559cb6abdcf00658847b8/docs/journeys.md#package-a-jmeter-terminal-session) to pack a generated VT420, TN3270 or TN5250 session. Verify the destination, transport, model and screen waits. Check that the inspected plan carries `jmeterRte: true`. Turn off failed-exchange capture before launch. The managed worker supplies its own verified plugins. Keep local plugin settings and secrets out of the archive.

**Check CSV inputs for generated k6, Gatling or Locust requests.** Put one public CSV beside the YAML and set `dataSources: [books.csv]` in the generated scenario. Use a whole query value such as `?q=${csv.title}`. Set `loadSource: yaml` on k6 or Gatling execution to reuse a row across all requests in an iteration. For Gatling, use a flat request list and unique labels. Locust advances on every request. Omit local `dataOffset`. Workers derive offsets for fixed iterations. Timed workers each cycle from the first row. Pack with MiniPerf, review both files and check for `plan.k6Csv`, `plan.gatlingCsv` or `plan.locustCsv` on frozen inspection. Mixed plans can have multiple flags. New MaxoPerf registrations turn off error-body capture for these projects. If someone enables it later, launch returns HTTP 409. Disable capture before retrying. Keep credentials and personal information out of the entire CSV, including unused columns.

**Check timed MiniPerf HTTP requests.** For JMeter, Locust or Gatling, set an explicit executor, `concurrency` and `holdFor`. Omit `iterations` and use whole seconds. Of these three engines only Gatling requires `loadSource: yaml`. Check that every worker retains the full sum of `rampUp` and `holdFor` in `durationMs`. Native k6 counts its ramp within the hold. Keep RTE and portable steps iteration-based.

**Compare MiniPerf sources in a VarioTest or EUX test.** Use `get_miniperf_composite_review` with the parent project and test IDs, or run `maxoperf miniperf composite-review --project PROJECT --test TEST --json`. A repeated source has a separate entry for each member. EUX entries identify the load or probe role. Check the returned digest again with `expected_digest` or `--digest` under the same account and user. A conflict requires a fresh review. Only registered MiniPerf selections appear. The result excludes overrides, effective cost and approval. It cannot start a run. To start, review with `get_miniperf_composite_launch_review` or `maxoperf miniperf composite-launch-review --project PROJECT --test TEST --output review.json`. It lists each occurrence's schedule and failure criteria, the totals for the whole start (runs, peak users, peak workers, scheduled and maximum seconds, estimated and maximum VU-hours) and any blockers. Confirm the digest, then use `start_miniperf_composite_run` or `maxoperf miniperf composite-run --review review.json --digest DIGEST --key KEY --authorize-start`. The start is billable. A changed digest cancels the confirmation. Read a receipt with `get_miniperf_composite_receipt` or `--status`.

**Schedule a registered MiniPerf test.** Creating a schedule enables it immediately. Obtain explicit approval of the account, project, test, revision, placement, users, estimated usage per run, timing and time zone. A run approval does not authorize a schedule. Never infer approval from a summary, copy it from a schedule or reuse an export as consent. The hosted `get_miniperf_review` summary omits the proof. If the private review or consent is missing, stop before writing.

Use `call_platform_api` with `POST /v1/tests/{testId}/schedules` and a JSON body containing `name`, `timezone`, either `cronExpr` or a future `runAt`, and `miniPerfApproval: {projectId, proof, users, authorized: true}`. Use the current registration proof and exact reviewed user count. Omit `engineKind`. The CLI equivalent is `maxoperf api POST "/v1/tests/$TEST_ID/schedules" --data @schedule.json` with a private file. Verify `engineKind: "miniperf"` with `miniPerfManaged: true` and the `miniPerfApproval` receipt. Match `projectId` and `users` to the approved values. Check that `proofDigest` equals the lowercase SHA-256 hex digest of the original UTF-8 proof text, without hex decoding or a newline. A receipt omits `proof` and `authorized` and cannot authorize a new schedule. Keep the proof out of transcripts and version control. If uncertain, GET the schedule list before retrying. Pause with `PATCH /v1/tests/{testId}/schedules/{scheduleId}` and `{"enabled":false}`. To resume or change timing, engine or approval, get explicit consent to delete and recreate after a fresh review.

**Export saved browser flows.** Resolve every direct and nested pin with `GET /v1/workspaces/{workspaceId}/flows/{flowId}/versions/{version}?pinnedVersionId={flowVersionId}`. Verify the returned flow ID, version number and immutable version ID before writing files. A deleted flow is readable this way only while a saved non-draft test version in the workspace retains it. Stop on a 404 or mismatch. Never substitute the latest version. Allow at most five nested calls below the root. When a nested login forwards a secret, preserve the generated parameter alias and both secret types. Use one `--secret NAME` per required binding for local replay. Never copy credential values into project files or report output.

**Inventory before migration.** For a project editor, call `list_miniperf_migration_inventory` with `project_id`. Pass each non-null `nextAfter` back as `after`. The hosted tool and CLI request `GET /v1/projects/{projectId}/miniperf/migration/inventory?schedulePins=1&dependencyPins=1` and append `&after={testId}` on later pages. Only editable tests appear. Stop if either digest is missing or invalid. The legacy `schedulePins=1` query alone keeps its original response. Check API compatibility and restart from page one with both flags.

Compare each test’s two digests with the reviewed inventory. Both require 64 lowercase hexadecimal characters. Timing and approval edits change `scheduleDigest`. Ordinary recurring runs leave it unchanged. The `dependencyDigest` covers binding rows, file metadata, Vario relationships and EUX identities. Replacing a binding can change the digest without changing counts. Check referenced resource contents separately because the digest does not hash them.

Preview export or staging again before resuming. A change to either digest invalidates both batch revisions. Preserve partial work, inspect source history and obtain fresh approval for changed batches. Inventory reads start no traffic. Neither a route nor a digest grants approval to switch runners.

**HTTP migration.** In exported MiniPerf YAML, preserve `request.params` as a map when names are unique and the map keeps their order. Repeated names and numeric keys that would change order use a list such as `params: [[tag, forest], ["2", atlas], [tag, travel]]`. Preserve the full sequence, including both `tag` entries. Quote numeric strings. Keep secret and configuration references on their original request, exact case-sensitive name and occurrence. Never resolve a binding to a literal for migration. Preview edits with `maxoperf import-miniperf "$TEST_ID" --http --directory catalog --name "Catalog copy" --json` using the local export directory and its unchanged private `authoring.json`.

**JMeter uploads.** Both MiniPerf batch commands can convert a validated single JMX up to 1 MiB with one classic thread group and 1–1,000 HTTP(S) samplers. Use bodyless GET, HEAD, DELETE or OPTIONS, or POST, PUT or PATCH with one raw, single-line ASCII JSON object or array. Compare query order, exact body bytes and sampler-scoped public headers. Check write destinations before running. Match every thread-group CSV Data Set Config to an adjacent CSV asset. Keep column references in paths, query values and JSON strings. Verify row order and recycling. Staging shares the CSV contents and each worker reads an independent copy. Require follow redirects and keepalive. Fixed iterations need zero saved ramp. For timed JMeter requests, add the ramp to the hold when checking the worker duration and cloud deadline. Native k6 includes the ramp in the hold. Compare the generated YAML with the original JMX in private `authoring.json`. Saved concurrency and iterations take precedence. Check sampler labels, order, destinations and `workerUsers` before staging. Keep the XML private. Never remove unsupported behavior such as timers, non-CSV variables, assertions or plugins to force conversion. Report the quarantine reason instead.

**Direct k6 uploads.** Both `maxoperf miniperf export-batch` and `maxoperf miniperf stage-batch` verify uploaded files without running the script. Check for a single performance test with one validated `.js` entry point and optional adjacent CSV files. Allow only a default function export and supported static k6 imports. Require `agentCount` equal to the sum of all `runnerCount` values, at least one user per worker and either iterations or duration. Check that the largest share fits any `maxVirtualUsersPerRunner` limit. Custom settings, bindings, EUX probes and failure criteria prevent conversion. Other uploads stay quarantined. Report the reason and keep the original intact. A test whose script owns its load, including `k6/browser`, is copied with `loadSource: script`: the saved virtual users become the declared peak `concurrency` and the duration becomes `holdFor`. It keeps its options and imports, may carry adjacent `.js`, `.ts`, `.json`, `.proto`, `.xml` or `.graphql` files and needs a duration stop. Each worker runs one equal segment, so refuse to work around unequal per-worker location shares: change the weights or keep the test. Browser scripts need the Browser testing entitlement. A mixed script declares its browser users as `env.TEST_MAXOPERF_BROWSER_VUS`; raise it only if `k6 inspect` shows more. Browser video, HAR, console and step capture are not recorded for MiniPerf k6 runs, so tell the user before they move a browser test. Native k6 scripts need a MiniPerf release with `miniperf-k6-script-v1`. k6 v2 tests are quarantined. `k6:` criteria need every k6 load to run your own script.

Check the execution `files` list against the script’s literal `open()` paths. Treat the script and CSV files as private. Staging lists filenames and hashes in `assets` and uploads the file contents on apply. Keep contents out of chat and logs. Review the files, target and load with the user before `miniperf -n miniperf.yaml` in the exported project. Run only with execution approval. For iteration mode, expect a shared total of concurrency × iterations. For duration mode, expect `holdFor` and no fixed iteration count. Request counts depend on the script.

Review any `externally-controlled` marker in the entry filename or script, including comments. The previous runner could treat even a comment or a filename in its generated wrapper as a signal to skip scheduling. Both commands quarantine these uploads. They also quarantine unresolved `${env.…}` and `${secret.…}` bindings in scripts and CSV files.

For multiple locations, use `export-batch --json` and keep the order of the record’s `workerGroups`. Pass that array as `workerGroups` to MiniPerf MCP `project_inspect` or as one JSON argument to `miniperf project inspect BUNDLE --revision REVISION --frozen --worker-groups "$GROUPS_JSON" --json`. A flat worker count can change the split. Report per-worker totals.

For eligible multi-region AWS k6 and JMeter uploads, compare every `workerUsers` entry with the ordered inspection result. `stage-batch` verifies the frozen split before storing sources. Private or mixed multi-location plans stay quarantined. The private `regions.json` from `export-batch` lives beside `authoring.json`. Do not upload either file as a test asset. Use `--regions @regions.json` for both `miniperf project inspect BUNDLE --revision REVISION --frozen` and the separately approved `miniperf cloud register`. Omit `--region` and `--workers`. Confirm that the deployment supports every region. Read `placement.regions` with `get_miniperf_review` or local `cloud_review` version 1.3.0. Compare each row with the approved plan in order. Never approve a launch from the first region or the total worker count alone.

For multiple workers, reconcile the batch `workerCount` and `warning` with the count in private `authoring.json`. Preserve the total user count in YAML. Inspect a reviewed archive with `miniperf project inspect k6-review.json --revision "$PACK_REV" --frozen --workers 2 --json`. Five users × three iterations split into three and two users with nine and six shared iterations. The old MiniPerf fallback could round both workers up to three users. Check actual historical load.

Local replay uses one k6 process. Neither export nor staging transfers placement. For a managed location, reselect the region and worker count at registration and verify synchronized start. For private locations (BYOC), the copy preserves source and load only. Managed registration cannot reproduce private placement. Review network access before changing locations. Each worker has its own CSV copies and local user and iteration IDs. Flag duplicate data risks before execution.

Check each batch record’s `warning`. The previous MiniPerf renderer ignored a saved ramp on the primary k6 script. Both batch commands preserve full concurrency from the start, omit `rampUp` and warn when the saved ramp was nonzero. The original `loadProfile` stays in the private local `authoring.json`. Adding a ramp changes the load and needs separate review.

For a newly authored timed native k6 script, use `loadSource: yaml`, positive `concurrency` and whole seconds such as `holdFor: 4s` with optional `rampUp: 1s`. Omit `iterations`. The four seconds include the first second of ramp. Allow for launch and shutdown overhead within MaxoPerf’s 24-hour placement limit.

**VarioTest batch migration.** Preview `maxoperf miniperf export-batch --project "$PROJECT_ID" --json` for local copies and `maxoperf miniperf stage-batch --project "$PROJECT_ID" --json` for separate sources in MaxoPerf. Use each preview’s own top-level revision. Require saved interactive HTTP members in the same project, one shared destination, matching runner size and capture settings, all members marked must-pass, no master-level bindings, no failure criteria and no EUX probes. Functional API members require one iteration per user. Preserve every inclusion. A source included twice at two users × three iterations and one user × two iterations produces two scenarios and eight planned visits. Verify each effective load after overrides. Check that binding names map one-to-one to resources across the group. Never resolve secrets to bypass a name conflict.

A single unsupported member quarantines the group. Report the quarantine reason from the batch record and investigate without dropping the member. Review the entire batch before applying because independent records can still be eligible. Staging uploads all pending records. Neither command deploys placement or starts a run. Recheck capacity and placement separately. VarioTest import of the generated YAML is unsupported.

**Console comparison.** Project editors can expand **MiniPerf migration** on the project details page. The panel automatically reads all pages and shows only tests the editor can edit. **Recheck** compares against the first complete inventory while the panel stays open. Report newly visible IDs, changes to versions, schedules or dependencies, and IDs no longer visible. A visibility change alone cannot establish deletion. Check access before drawing conclusions.

Returning to this tab refreshes the comparison. Closing the panel clears the baseline. After a failed read, treat the view as invalid until a refresh succeeds. This panel is read-only. For local copies, use the reviewed `maxoperf miniperf export-batch` preview and its top-level revision.

**MiniPerf journeys.** Check `writable`, `requirementMet` and `nativeSupport.mechanism: miniperf-journey` separately for `pause` and `virtual-users`. For one scenario, require an exact, unique name match in the `scenarios` list returned by `get_live_controls`. If the list is absent or the match is ambiguous, stop. Use the returned `scenarioId` in `scope`, for example `{"type":"scenario","scenarioId":"scn-e84903e40b"}`. Keep that scope throughout. Omitting it on a new change can affect the whole run. Throughput, properties and files do not accept scenario scope.

- To pause `cart`, call `pause_run` with `run_id` and `scope`. Active iterations finish and new iterations wait. The clock keeps advancing. `scenarios[].paused` shows the requested state when known and uniform. Resume with `resume_run` and the same arguments.
- To set `cart` to five users across all workers, call `preview_live_virtual_users` with `run_id`, `scope` and `total: 5`. Require `feasible: true` and check `allocation.total` and `allocation.shares`. Two users on `shop` would bring plan usage to seven. Apply the same arguments with `set_live_virtual_users`. A feasible zero drains users. Restart with a positive target before the original deadline for fresh sessions.
- Verify every change with `get_live_control_history` using its `run_id` and returned `revision`. Require `tally.applied` equal to `tally.target` and zero failures. Inspect `acks` before retrying. For incomplete delivery of a current revision, use `redrive_live_control` with the original `run_id`, `revision` and `scope`. Recheck that revision. If the selector mismatches or the revision was superseded, refresh controls and history. Never retry with a wider scope.

**The split.** MaxoPerf allocates the requested VU total across live runners in `scope`, which
defaults to the entire run. Report `allocation.shares` as runner counts grouped by assigned VUs.
Use `perRunner` when the revision assigns the same VUs to every runner. Older revisions may carry
`clamped: true`; use their recorded `effectiveTotal`. Throughput uses a uniform share and also
reports `effectiveTotal` when it rounds. Every selected runner receives the same properties and files.

**Throughput `0` means unlimited**, never "stop". To stop load without ending the run, use
`pause_run`; `resume_run` returns to the exact pre-pause state rather than re-ramping. Always say
"≈" when reporting a k6 throughput value.

**Tools and args.**

| Tool | Args | Returns |
| --- | --- | --- |
| `get_live_controls` | `{ run_id }` | What a RUNNING run lets you change right now: `{ writable, liveRunnerCount, controls: [{ kind, nativeSupport, support, requires, requirementMet, payload }] }`. Use `nativeSupport` first, then `support`; `requirementMet: false` = the script lacks what `requires` names; `support.approximate: true` = MaxoPerf projects the number onto another lever (k6 throughput). **Call it before any live change.** |
| `get_live_control_history` | `{ run_id, revision?, limit?, cursor? }` | The live-change audit trail, newest first (`revisions[]`, `nextCursor`). With `revision`: that change's per-runner acks (`acks[]`, `tally{ applied, failed, target }`) — how you confirm a change reached every runner. |
| `redrive_live_control` (write) | `{ run_id, revision, scope? }` | Retries outstanding delivery without creating a revision. The selector must match the original if supplied. CLI equivalent is `maxoperf redrive-control run <id> --revision N [--scope JSON]`. |
| `preview_live_virtual_users` | `{ run_id, total, scope? }` | Requires run controller permission. Returns `{ runnerCount, minimum, maximum, feasible, allocation }`; `allocation.shares` groups runners by their assigned VUs when feasible. The preview creates no revision. The MaxoPerf CLI subcommand is `preview-vus run <id> --total N [--scope JSON]`. |
| `set_live_virtual_users` (write) | `{ run_id, total, scope? }` | Changes the VU total for the selected runners mid-run. A 202 includes the revision, delivery state and `allocation` with the exact total and groups `{ virtualUsers, runnerCount }`. Confirm application through the revision’s acknowledgements. `422 VU_TARGET_INFEASIBLE` reports the achievable minimum and maximum. JMeter requires a Concurrency Thread Group, Gatling the MaxoPerf helper, and k6 the `externally-controlled` executor. Locust needs no script precondition. |
| `set_live_throughput` (write) | `{ run_id, requests_per_second, scope? }` | Fleet-wide RPS cap, divided across runners. **`0` = unlimited** (removes the cap; it never stops load — use `pause_run`). On k6 it is **approximate** (MaxoPerf moves VUs); say "≈" when you report it. Needs a rate lever in the plan: JMeter a Constant Throughput Timer (`requires: jmeter.throughput-timer`), Gatling the helper (`requires: gatling.maxoperf-helper`), k6 the `externally-controlled` executor (`requires: k6.externally-controlled`). **Locust has no throughput control at all** — the tool answers `422 CONTROL_UNSUPPORTED_FOR_EXECUTOR`. |
| `set_live_properties` (write) | `{ run_id, properties: { key: "value" }, scope? }` | Sets engine properties every runner in `scope` receives (not divided). `maxoperf_*` keys are reserved. |
| `set_live_config_files` (write) | `{ run_id, files: [{ name, content }], scope? }` | Drops data files (`.json`/`.yaml`/`.csv`/`.properties`, …) a cooperating script reads. Send plain-text `content`; the tool base64-encodes it. ≤256 KiB per file. |
| `pause_run` (write) / `resume_run` (write) | `{ run_id, scope? }` | Stops generating load without ending the run (runners stay allocated), then resumes to the exact pre-pause state — not a re-ramp. On k6 only with the `externally-controlled` executor (otherwise `422 CONTROL_PRECONDITION_UNMET`, `requires: k6.externally-controlled`); JMeter needs a Concurrency Thread Group (`requires: jmeter.concurrency-thread-group`) and Gatling the helper (`requires: gatling.maxoperf-helper`). To END a run use `cancel_run`. |

Live-control writes (`set_live_*`, `pause_run`, `resume_run`) take an optional `scope`:
omitted = every runner; `{ type: 'locations', locations: [{ kind: 'managed', provider, region } | { kind: 'byoc', privateDatacenterId }] }`
(real ids from `list_execution_locations`); or `{ type: 'runners', runnerIds: [...] }`.

**Errors to explain, not retry blindly.** `422 CONTROL_UNSUPPORTED_FOR_EXECUTOR` /
`CONTROL_PRECONDITION_UNMET` (read `details.requires`), `422 SELECTOR_EMPTY` /
`SELECTOR_NO_MATCHING_RUNNERS` (the scope matched no live runner; `details.unmatchedRunnerIds`
names runners that are not in this run, `details.unmatchedLocations` locations with none), `400 LIVE_CONTROL_SCOPE_LOCATION_UNKNOWN` (use a real id
from `list_execution_locations`), `403 PLAN_LIMIT_EXCEEDED` (increases only; a decrease always
passes), `409 RUN_NOT_RUNNING` and `409 LIVE_CONTROL_REVISION_CONTENDED` (concurrent writes;
retry once). **Every live-control tool, read or write, can also answer `404` (no such run on this
account — it is not yours, so never retry it) and `403` (no permission to view or control this
run).** With `revision`, `get_live_control_history` answers `404 REVISION_NOT_FOUND` for a revision
this run never had.

**Confirm it landed.** A `202` means the change was recorded, not that it applied: `delivered:
false` means it has not reached the runners yet, and `dispatchState: coalesced` means a newer
change to the same control replaced it before dispatch.
`get_live_control_history { run_id, revision }` shows each runner's ack; report any runner that
failed it, with its error.

## Failure criteria labels (`failure_criteria[].label`)

A criterion's `label` is an exact, case-sensitive **sample-label filter**, not a display name.

- `"ANY"` = every transaction label (the `COMBINED` rollup excluded). It is the default: an empty,
  missing or whitespace label is stored as `"ANY"`, and so is any label on a subject that cannot be
  label-scoped (e.g. `concurrency`). `"ANY"` is reserved — a sample literally named `ANY` cannot be
  targeted; `any` (lower case) is an ordinary label.
- Otherwise use an exact transaction label. `list_test_labels { test_id }` returns the labels of
  the latest finished run (`source: "last-run"`) and of the interactive definition
  (`source: "definition"`).
- An unknown label is **saved, never rejected** (a new test has no labels yet), but the
  `create_test` result carries `warnings: [{ code: "CRITERION_LABEL_UNKNOWN", criterionId, label }]`.
- A criterion that matched zero samples in a run is reported with status `no-data` — it did not
  evaluate, so fix the label (or use `"ANY"`) rather than reading it as a pass.
- `unknown` means the runners gave no clear result for this rule. If the run failed, it may be the cause. Check the run log. Do not read it as a pass.
- Human-readable text belongs in `message`, which becomes the criterion's summary line.

## Root cause analysis

The run report's **Root cause** tab, over MCP as `get_run_root_cause { run_id, response_format? }`
(read-only; same data as `GET /v1/runs/{runId}/root-cause`). Errors are grouped into buckets
(`auth`, `rate_limit`, `network`, `server`, `database`, `bad_request`, `test_script`, plus
`failure_criteria`, `load_generator`, `other`); each entry has a count, first/last seen, and an AI
`why` + `fix` steps, and the run gets a one-line verdict with top actions.

- Analysis runs in the background while the run is live and once more when it ends — an entry can be
  `pending`/`failed`/`skipped`; re-read later rather than guessing. `ai.state` is
  `ready | analyzing | unavailable | disabled | not_available`.
- `ai.state: "disabled"` + `reason: "account_opt_out"`: the **account owner** turned AI analysis off
  (console → Account settings → AI & data). It is not settable over MCP/API keys; say so, then fall
  back to `get_run_errors` / `get_run_error_bodies`. Browser-fleet runs return a 422 (unsupported).
- Privacy: error signatures, redacted samples and log lines are sent to the AI subprocessor
  (DeepSeek) for the analysis; the stored output is the account's own run data.
- `concise` (default) = verdict + top buckets x top 3 entries; `detailed` = the full body. Raw
  evidence: `get_run_error_bodies { signature }` or `get_run_logs`.

## Run errors & captured bodies

`get_run_errors { run_id }` groups error rows by signature (normalized message, ids/values masked)
and category — `http_5xx` | `http_4xx` | `network` | `assertion` | `other`. A row recorded before
the error-grouping update has `signature: null` and `category: null`; fall back to `response_code`
to identify it instead.

Use `sample_kind` on `get_run_errors` to select `transaction` (default), `step` or `request`.
For a scoped group, include its `sampleKind` as `sample_kind` and its exact `stepLabel` as
`step_label` on every body list call. See [diagnostics](diagnostics.md) for a worked example.

Drill into a group with `get_run_error_bodies { run_id, signature }` — a sample's `errorKey` IS its
signature (samples carry no separate `category`; category comes from the `get_run_errors` group).
If a signature returns no rows (a browser/Locust error message differs from the sample's status
line), fall back: retry with `label` + `response_code`, then `label` + `category` (the group's) —
never `label` alone (other errors' bodies). Legacy row (`signature: null`): pass `response_code`.

**Coverage** (whether a body is actually captured, not just counted):

| Engine | Coverage |
| --- | --- |
| jmeter, k6, gatling, locust, apiritif, playwright | `full` |
| selenium | `recording` — Chrome captures the full body; Edge/Firefox capture metadata only, both written at session end |
| others | messages only, no body |

**Known limits** (state these rather than presenting a gap as a bug): k6 samples only from the
first execution and VUs 1–2; Selenium needs the first execution to be Selenium, then covers every
Selenium execution; Locust FastHttpUser not captured; k6 http.batch/asyncRequest not wrapped.

Locust custom failures (`response.failure(...)`, `CatchResponseError`) are recorded by MiniPerf with
code 500 and appear under Server errors (5xx).

Playwright test failures (`Test failed: …`, code 500 or the last navigation status) are categorized
`assertion`, or `network` for timeouts and connection errors, never `http_5xx`.

**Redaction** applies to every captured body: secret headers, body/form/query keys, XML/SOAP
elements, multipart parts, URL credentials (`user:pass@`), Bearer/Basic/JWT tokens, URLs, and
response messages are redacted; sample labels are kept raw.

**Turning it off.** Capture defaults to on and is **single tests only** — a VarioTest master
rejects the setting and its members always inherit their source test's own setting. Set it at
create time with `create_test { capture_error_bodies: false }`, or change it later with
`call_platform_api PATCH /v1/tests/{testId} {"captureErrorBodies": false}` (no dedicated MCP
update-test tool).

**Blocked traffic.** `get_run_summary` also returns `blockedTraffic` (`detected`, `share`, `codes`, `wafSignature`, `mitigations[]`): detected when 100+ requests ran and 30%+ answered 403/429 or a WAF/CDN vendor was seen on captured 403/429 headers alongside at least one blocked response. Counts only samples the engine recorded a response code for (under-reports otherwise). If `detected`, tell the user the target blocked the load and walk the `mitigations` (allowlist runner IPs, WAF bypass header, lower the rate) before tuning the test. Absent = not computed, never "not blocked".

## AI intent — turning a description into an object

When the user describes something in words that maps to a builder object — requests for an HTTP
test, a load profile ("ramp to 200 users over 5 min"), failure criteria ("fail if p95 > 800ms"), or
a cron schedule ("every weekday at 9am") — call `ai_convert_intent` with the matching `surface` and
the user's `test_id` (existing test) or `project_id` (new test), show the returned `object`, and
apply it with the normal create/update tools after the user agrees. It does not save anything. Keep
the `aiSessionId` and pass it back (with the same `text` plus a `guidance` list) to refine the
result cheaply. Not available to guest trials. Arguments and error codes: "AI intent tool arguments" just below. The same tool also covers virtual services (see "Virtual-service surfaces" there).

### AI intent tool arguments

Three tools turn a plain-language description into a validated MaxoPerf object, as the API key
owner. Nothing is saved — apply the result with the normal create/update tools.

| Tool | Args | Returns |
|------|------|---------|
| `ai_convert_intent` | `surface` (`http-builder.requests` \| `http-builder.request` \| `load-profile.section` \| `failure-criteria.section` \| `schedule.cron` \| `vs-new.generate` \| `vs-transactions.add` \| `vs-transaction.edit` \| `vs-behavior.transaction` \| `vs-behavior.fallback` \| `vs-state.config` \| `vs-flow.journey` \| `vs-flow.try-script` \| `vs-deployment.settings` \| `vs-settings.section` \| `vs-analytics.mock-unmatched`), `text` (1..2000), `ai_session_id?` (uuid), `guidance?` (≤10 × ≤500), `test_id?` \| `project_id?` (test surfaces: exactly one; `schedule.cron` needs `test_id`), `virtual_service_id?` \| `workspace_id?` (VS surfaces: exactly one; `vs-new.generate` needs `workspace_id`), `attachment?` (≤ 80000 chars of pasted OpenAPI/curl; `vs-new.generate` and `vs-transactions.add` only), `current?` | `{surface, aiSessionId, object, warnings, usage}` |
| `ai_intent_suggestions` | `surface` (a convert id, `browser-steps.line`, or `<id>.guidance`), `q?`, `limit?` (1..20) | `{items:[{id,text,source}]}` |
| `ai_intent_history_delete` | `id` (a history suggestion id) | `{deleted:true}` (write; blocked read-only) |

Billed on `loadrigo_tokens`. Reuse `aiSessionId` on the same surface for cheaper cached calls. To
correct a result, call again with the same `ai_session_id` and `text` plus the full `guidance` list.
Error codes: `AI_INTENT_CONTEXT_REQUIRED` (no or two anchors), `AI_INTENT_UNRESOLVABLE`,
`AI_QUOTA_EXCEEDED`, `AI_UNAVAILABLE`. There is no history-record tool: saving autocomplete history
is a console action, so agent text never pollutes the owner's personal suggestions.

### Virtual-service surfaces

For a mock API described in words (or a pasted OpenAPI / curl `attachment`), call `ai_convert_intent`
with `vs-new.generate` + `workspace_id` to draft a whole virtual service (transactions, CRUD resources,
state variables), then save it with `create_virtual_service` / `create_vs_transaction` — nothing is
saved by convert. On an existing virtual service pass `virtual_service_id`: `vs-transactions.add`
(add transactions or CRUD resources — batch big APIs, at most 15 per call), `vs-transaction.edit`,
`vs-behavior.transaction` (state, cases, then-ops), `vs-behavior.fallback` (no-match policy),
`vs-state.config` (variables), `vs-flow.journey`, `vs-flow.try-script`, `vs-deployment.settings`,
`vs-settings.section`, `vs-analytics.mock-unmatched`. Pass the returned text back as
`source_text: {text, edited: false}` on `create_vs_transaction` / `update_vs_transaction` so the console
shows the AI origin; a later manual edit flips `edited` server-side. These calls can take up to ~80 s.

## Check queue lag after a managed MiniPerf run

A managed test can check up to eight enabled workspace APM signals after all workers stop. The
backend uses the saved Datadog, New Relic or Dynatrace connection. Keep credentials out of tool
arguments and project files.

Use a disposable test with no attachments or rules for this example. Replace the test and workspace
integration IDs and choose a metric measured in milliseconds. Both writes replace lists. On an existing
test, read `get_test_apm` and `get_test` with `response_format: "detailed"` first. Preserve every
other attachment, query and failure criterion, including criterion IDs. Convert attachment fields
from camelCase to snake_case for `set_test_apm`. The concise `apmCriteria` summary omits fields
needed for a write.

A test editor with workspace admin access can add or change a raw Datadog query with `set_test_apm`.

```json
{
  "test_id": "tst-012345abcd",
  "attachments": [{
    "integration_id": "wapm-012345abcd",
    "send_metrics": false, "send_markers": false, "tag_requests": false, "trace_sample_percent": 0,
    "queries": [{
      "key": "queue_lag", "label": "Queue lag", "unit": "ms", "query": "max:queue.lag{queue:orders}"
    }]
  }]
}
```

Use `call_platform_api` to save a global end-only rule on that test. Match the integration ID and the
query key exactly. Keys accept 1–40 lowercase letters, digits or underscores.
This example assumes an empty list. For an existing list, copy the complete array from the detailed
test response into `expectedFailureCriteria` and include the existing rules in `failureCriteria`.
Send these two fields alone. On HTTP 409, read the latest list and reconcile the edits before retrying.

```json
{
  "method": "PATCH",
  "path": "/v1/tests/tst-012345abcd",
  "body": {
    "expectedFailureCriteria": [],
    "failureCriteria": [{
      "enabled": true, "signalKind": "apm", "subject": "apm-metric",
      "apmIntegrationId": "wapm-012345abcd", "apmSignalId": "queue_lag",
      "label": "ANY", "scope": {"kind": "global"}, "evaluator": "global-backend",
      "endOnly": true, "logic": null, "windowSeconds": null,
      "condition": ">", "threshold": 1000, "unit": "ms",
      "action": "continue", "cooldownSeconds": 0, "severity": "error", "status": "failed"
    }]
  }
}
```

Read `get_test` again and record the assigned rule ID. Launch separately after review. Admission
freezes the query and rejects missing bindings or incompatible units. After settlement, match the ID
to `criterionId` in `get_run_status` → `criteria`. A maximum of 1,000 ms passes (`ok`). A point of
1,001 ms breaches the rule (`breached`). Missing evidence (`no-data`) fails the required check
without a measured breach. `unknown` means the runners gave no clear result for this rule. If the run failed, it may be the cause. Check the run log. The statuses are
`pending`, `ok`, `breached`, `skipped`, `no-data` and `unknown`. Keep a null `observedValue` distinct from zero. Use `get_run_summary`
for the verdict and `get_run_apm` for delivery diagnostics.

## Failure criteria: evaluate at end only

Each failure criterion takes `endOnly` (boolean). `true` judges it once, over the whole run, when the run
ends: `logic` / `windowSeconds` are ignored, it never stops a run early (whatever `action` says), and it is
stored with `evaluator: "global-backend"`. A breach
fails the run on the combined totals in every verdict mode, `per_runner` included. Send it in `failure_criteria` / `failure_criteria_override`
(MCP), `failureCriteria` (API and test files). Omitted on a new criterion, it is `true` only for `<`, `<=` or `!=`
on a growing count (hits, succ, fail, error-count, bytes, rc*; not the `%` unit) with no window. Omitted on
a stored criterion (same id, subject, condition), the stored value is kept. A changed
subject or condition takes the default again. Criteria saved earlier are not
changed: they breach continuously until `endOnly: true` is sent for them. Use it for "at least N requests".

To require exactly five measured requests, use one breach rule per measured label with
`subject: hits`, `condition: "!="`, `threshold: 5` and `endOnly: true`. A missing label counts as zero
for this check. Give warm-up requests a separate label. Quote the operator in YAML.

## Script thresholds (k6 and MiniPerf YAML tests)

A k6 script's own `options.thresholds` and a MiniPerf YAML's `passfail` rows are either copied into the test's
failure criteria (shown with a "From script" tag) or ignored. The setting is
`failureCriteriaSettings.scriptThresholds`: `copy` (the default when absent) or `ignore` (nothing is copied;
earlier copies are removed). Once the test is synced (`scriptThresholds` is not null) k6 runs with `--no-thresholds`, so MaxoPerf
failure criteria are the only judge: a threshold in the script, `abortOnFail` included, never stops a run on
its own, and the run's system log shows `K6_ENGINE_THRESHOLDS_OFF`. If the MiniPerf YAML keeps
`--no-thresholds` from being set — a `~modules` / `^modules` / `$modules` override, `included-configs`, or a
trailing `^k6` in the MiniPerf YAML — the log warns
`K6_ENGINE_THRESHOLDS_NOT_OFF` instead: k6 may still fail or abort the run on a script threshold, so remove
that cause. A never-synced test reports
`scriptThresholds: null` and k6 still evaluates the script's thresholds; picking `copy` or `ignore` syncs
it. A script's own `exec.test.abort()` still ends the run.

MaxoPerf reads a k6 script's thresholds from its exported `options` object literal without running the script.
They are unreadable (`K6_THRESHOLDS_UNREADABLE` lists the reason; nothing is copied) when `options` is not a
plain literal (built by a call, a spread); the literal has a getter, setter, method, function value (also
inside an array or a `?:` / `||` branch) or `__proto__` key anywhere inside; the script changes `options` or a part of it, also through an alias
(`const o = options`): assignment, `++`, `delete`, a mutating method such as `.push` / `.sort`; or the script
hands `options` or an object / array inside it to other code: passes it to a function, calls a method on it
other than a read-only one (callback methods such as `options.stages.forEach(…)` count), copies it (`{ ...options }`,
`Object.assign({}, options)`), stores it in a global or returns it. Readable: reading values, `console.*`,
`JSON.stringify` whose replacer is absent, `null`, `undefined`, an array literal or a `const` bound to one,
`Object.keys` / `values` / `entries`, read-only methods (`includes`, `join`), `__ENV` reads; a number or
string read from `options` can go anywhere, also by array position (`options.stages[0].target`) or in a
`for…of` loop (`for (const s of options.stages) sleep(s.target)`; in a loop it must be a number or string in
every element). Limit: a change the text does not show plainly (a getter defined elsewhere, a patched
prototype, a property name built at run time, an imported module) is not detected, and the copy follows the
script's text. Criteria copied from an earlier readable version stay, still tagged "From script", until a
readable version replaces them, you delete them, or you choose `ignore`.

Set the mode at create time with `create_test` `script_thresholds`, or switch it later with
`set_test_script_thresholds(test_id, mode)`. The tool reads the test, PATCHes the full settings object, then
re-reads it, so the returned `failureCriteriaSettings` and `failureCriteria: { copied, user }` counts are what
is stored. Errors:

- `NOT_APPLICABLE` — not a k6 / MiniPerf YAML test (a VarioTest master is refused before any write). A test
  with no validated script yet is accepted; the first sync that reads its validated script (upload, edit or
  revalidate) applies it.
- `NOT_APPLIED` — the re-read mode is not the one requested.
- `503 SCRIPT_THRESHOLDS_SYNC_FAILED` — the mode was not applied and nothing else changed; retry.
- `APPLIED_REREAD_FAILED` — the update was accepted; reading the test back failed. Call `get_test` to see
  whether the mode was applied.

`validation.importWarnings` (`get_test`) mixes three kinds of `{ code, message, count? }`; the tool returns them split
(`count` on a `…_TRUNCATED` row = how many it stands for):

- `notEnforced` — thresholds that could not be copied: tag filters on `http_req_duration`,
  `http_req_failed` or `http_reqs`; `min`/`max`/`med` on `http_req_duration`; tag filters on tags that are
  not collected; metrics of unknown type; `==` other than `rate==1` on a rate metric (such as `checks`) and
  `http_req_failed: rate==0`; non-literal options; an unreadable script
  (`K6_THRESHOLD_WARNINGS_TRUNCATED` = more than listed). Thresholds on custom metrics, `checks` and other
  k6 metrics are copied as `k6:` criteria, for an existing test on its next upload or re-sync (notice
  `K6_THRESHOLDS_ADDED`).
  **Nothing enforces them** (an unreadable script keeps its earlier copies, above). Any code not named below lands here.
- `copiedWithChanges` — copied and enforced, with a change: `K6_DELAY_ABORT_EVAL_DROPPED` (its
  `delayAbortEval` is not applied), `K6_THRESHOLD_NOTES_TRUNCATED` (more such notes than listed).
- `notices` — about the sync, not a threshold: `SCRIPT_THRESHOLDS_SYNC_FAILED` (retry with
  `call_platform_api { method: 'POST', path: '/tests/{testId}/files/{fileId}/revalidate' }` on the entry
  file — `fileId` from `list_test_files` — or pick a mode again); `LOAD_PROFILE_SYNC_FAILED` only on older
  stored rows.

`LOAD_PROFILE_SYNC_FAILED` (the script's load profile could not be synced; revalidate the file to retry), and a
`SCRIPT_THRESHOLDS_SYNC_FAILED` that could not be stored with the test, appear in `get_test` `validation.warnings`.

Without MCP: `GET /v1/tests/{id}`, then `PATCH /v1/tests/{id}` with the FULL `failureCriteriaSettings` object
(`{ ...current, scriptThresholds }`) — settings are replaced on PATCH, so a `{ scriptThresholds }`-only body
resets verdict mode and early stop. A `503 SCRIPT_THRESHOLDS_SYNC_FAILED` there means the PATCH's other fields
were saved but the mode and copied criteria are unchanged. Send `body` as a JSON object; if your client
stringifies it, use `set_test_script_thresholds` or the CLI. As code: `failureCriteriaSettings: { scriptThresholds: copy | ignore }` in the
test file; `maxoperf push` sends it.

### Script vs. test configuration warnings (k6)

`get_test` `validation.warnings` also reports where the script and the saved test differ. They never fail
validation or block a run; tell the user about them before `start_run`. They cover a k6 entry script and the
k6 scripts a MiniPerf YAML runs.

- `K6_SCENARIOS_REPLACED` — the script declares a non-empty `options.scenarios`. k6 discards it when the
  test's load profile is passed as `--vus` / `--duration` / `--stage`, so the configured load profile runs
  instead. Set the load on the test (virtual users, ramp-up, duration) to match what the script intended.
  A script that contains `externally-controlled` is not warned about.
- `K6_ENV_VAR_UNBOUND` — one per `__ENV.SECRET_*`, `__ENV.CONFIG_*` or `__ENV.MAXOPERF_DATASET_*` name the
  script reads and the test does not bind; the message names the closest existing resource when there is one.
  Bind it under exactly that variable name. The next `get_test` drops the warning, no revalidate needed.
  Only the first 200 names are checked.

## Script abort policy (k6 tests)

`failureCriteriaSettings.onScriptAbort` decides what one runner's `exec.test.abort()` does. Two values:

- `stop_this_runner` (default): that runner stops, the others keep running. The run passes or fails on
  the other runners and the failure criteria, and lists the aborted runner in `runnerWarnings`.
- `stop_whole_run`: the other runners are stopped and the run fails with cause `k6_script_abort`. In a
  VarioTest the member test's value governs: its abort stops every member and the VarioTest fails.

Under either value a run where every runner's script ended itself fails, in every verdict mode. A failed
k6 threshold exit (`k6_thresholds_breached`) is tolerated per runner the same way. Set it with
`create_test` (`on_script_abort`) or `set_test_script_abort_policy(test_id, mode)`; as code,
`failureCriteriaSettings: { onScriptAbort: stop_whole_run }`. A settings PATCH that omits
`onScriptAbort` (or sends null) keeps the stored value.

## AI steps — numbered lines into a compiled browser test

When the user describes a browser flow as numbered lines ("1 go to … 2 add an item to the basket …
5 ensure page says …"), call `start_browser_steps_compile` with the existing interactive browser test's
`test_id` and the lines, then poll `get_browser_steps_compile` (`session_id` + `compile_id` from the start
reply, every ~5-10 s) until `state` is `done`. It drives a real cloud browser (billed on `loadrigo_tokens`),
creates a new version on every compile. A successful compiled-only version becomes active by default.
Versions with Runtime AI steps are saved inactive for review. Only the console can replace a running compile; polling a replaced one may return `AI_STEPS_COMPILE_NOT_FOUND` (404). A blocking compile during a running one answers `AI_STEPS_COMPILE_IN_PROGRESS`. Recompile keeps hint, pick, mode and answer and asks before replacing a hand edit. Directive changes compile after a pause; Save stores them. API/CLI/MCP edits start nothing. Cloud compile starts without cookies; Your Chrome retains them. Runtime `type` requires `act` approval and `read` requires `assert`; only non-sensitive values fill instructions.
Not available to guest trials. `start_` returns in under ~45 s: `{state:"running", sessionId, compileId}`, or
`{state:"warming", sessionId}` while the cloud browser boots (nothing started yet: call `start_` again with
the same arguments). `compile_browser_steps` is the same compile as one call that blocks up to 5 min; prefer
start/poll (agent clients and Loadrigo give up after 60-90 s).

Lines such as "ensure page says X", "ensure the page does not contain X" or "ensure the page matches
/regex/" compile to an `assertPageContains` step (see `reference/browser-tests.md`) and now FAIL the
line when it does not hold, after waiting ~5 s, instead of silently waiting. Phrase negation ("does not
contain"), regex ("matches /…/") and "ignore case" explicitly.

Lines can say more than clicks. Scrolling ("scroll to the bottom of the screen"), hover, right-click, tab/frame
switching and "remember X as NAME" (later lines reference `${NAME}`) compile too; where no ready-made step
exists the AI writes JavaScript that runs in the test's own browser and shows as an AI-written script the user
can read and edit. Never put secrets in lines. Indent steps with two spaces under a header line ending in a
colon (`If …:`, `Otherwise:`, `Repeat N times:`) to make a conditional or loop block; `Repeat 3 times: scroll
down` is the one-line form. Lines in a branch that was not taken while compiling come back `resolved_live` with
`not verified: …` or `skipped` with `not verified: … missing from the test until compiled`: show those to the
user, never report them as passing. There is no repeat-until, for-each, drag, upload or native dialog. In the
user's own Chrome (the extension) scroll/script steps and window/frame switching
fail by name with `The step <action> cannot run in your Chrome.`; hover, right-click, remembered values, `If` and `Repeat` work. Remembered values in Your Chrome require extension 1.3.0 with the variables capability; script steps and `vars` are unavailable during compile, though replay runs scripts with consent. A cookie cannot be set from a secret or sensitive variable there. Captured cookie or storage values and derived values stay on their capture host, including go/open-window destinations and replay scripts.

| Tool | Args | Returns |
|------|------|---------|
| `start_browser_steps_compile` | same args as `compile_browser_steps` | `{state:"running" or "warming", sessionId, compileId?}` |
| `get_browser_steps_compile` | `session_id`, `compile_id` | `{state:"running"}` or `{state:"done", versionId, version, active, lineResults}`; failures are errors |
| `compile_browser_steps` (blocking) | `test_id`, `lines` (`N: text`, `# Heading` = transaction, ≤100), `recompile_line_id?` (e.g. `L2`), `guidance?` (≤10 × ≤500, only with `recompile_line_id`), `activate?` | `{versionId, version, active, lineResults:[{lineId, text, status, stepIds, executionMode?, runtimeReason?, error?, candidates?}]}` |
| `list_browser_step_versions` | `test_id` | `{items:[{id, version, active, counts, …}]}` newest first |
| `get_browser_step_version` | `test_id`, `version_id` | version with source lines, line results, `compiledModel` |
| `import_browser_step_version` | `test_id`, `snapshot` (the `aiStepVersion` mapping from a test resource), `expected_active_version_id?`, `expected_latest_version_id?` | inactive immutable version |
| `activate_browser_step_version` | `test_id`, `version_id` | the activated version (also rollback); write |

Cloud compile accepts per-line overrides such as `1: @compiled Open the home page` and
`2: @runtime The main cover shows a family and pets`. Runtime results include `executionMode`
and `runtimeReason`. Review the saved draft before a later compile replaces it. The saved instruction
is evaluated during a
test run. Runtime AI uses redacted visual and DOM evidence from the executing browser.

Export a versioned browser test with the resource exporter to get its `aiStepVersion` snapshot.
A versioned snapshot uses `type: browser-ai-version`. The browser-variable examples use
`schemaVersion: '1.7'`. Use a CLI, GitHub Action and API that support those fields, and a runner image
that supports the test's required capabilities. Legacy snapshots can use `schemaVersion: '1.2'`. The
destination remains a single test. Older readers can reject newer fields before apply.
If the version begins with a literal HTTP(S) navigation, the export includes that step in `browserSteps`.
CLI or GitHub Action apply uses `browserSteps` to create a missing test. To supply creation data
yourself, declare a model with one literal HTTP(S) `go` step. A snapshot file without `browserSteps`
requires an existing interactive browser test.

Apply saves the imported version as inactive and preserves the active model. To import a snapshot
into an existing test, use `import_browser_step_version` or
`maxoperf import-step-version test <test-id> --file <exported-test.yml>`.

Before importing, call `list_browser_step_versions` on the destination. Pass the reviewed active
ID as `expected_active_version_id` and the ID with the highest live version number (including
drafts) as `expected_latest_version_id`. These are top-level arguments alongside `snapshot`.
Use a version ID such as `asv-0123456789` or JSON `null` to require absence. Omitting either
argument skips that check. The CLI accepts `--expected-active-version-id` and
`--expected-latest-version-id` with an ID or the literal `null`. On HTTP 409, reload and review
the destination changes before retrying. Keep the checks in place.

### Per-step modes, questions, scenarios and compile on run

- A line may compile to many steps. Each step is Compiled (native, fastest, may lag the latest page) or Runtime
  (decided again on each step execution, slower; act and assert modes cover clicks, scrolling and checks,
  and v2 also supports type and read). `compiled` / `runtime` per line
  override with `@compiled` / `@runtime`. Per-step modes and questions exist only where `/v1/ai-steps/capabilities`
  reports `stepModes: true`; otherwise a doubt fails the line with its reason.
- `scenario_id` compiles `lines` into that scenario and preserves the others. A scenario with hand-built steps
  answers `AI_STEPS_SCENARIO_HAS_MANUAL_STEPS`: ask the user, then pass `replace_manual_steps: true`.
- A line result may carry `question {id, prompt, options}` and `note`. Ask the user, then compile the same `lines`
  with `answers: [{line_id, question_id, option_id, label}]`, repeating earlier answers. A question before any step
  could be saved comes back as `state: done` without `versionId` (`compile_browser_steps`: 409 `AI_STEPS_QUESTION`
  with `details.lineResults`).
- Lines may reference `secret:NAME`, `var:NAME`, `config:KEY`, `data:COLUMN` (bound CSV column, first row while
  compiling), `vs:NAME` and `tunnel:NAME`.
- Test settings `directive` (context for every line, never rendered), `compileOnRun` and `aiMode` are fields of
  `browserSteps`: read the test, then `call_platform_api` `PUT /tests/{testId}` with the whole model, or set them in
  as-code `browserSteps`. Runtime twins (`compiled`, `runtimeInstruction`, `modeBy`) travel in the model; keep them.
  A file with these fields needs a `maxoperf` CLI newer than 1.3.1; older CLIs reject it.
- `aiMode` (`compiled`, `runtime` or `onrun`; absent means auto) on `browserSteps` and on a scenario is the default mode
  of every line without an `@mode` prefix. Precedence: the line, then its scenario, then the test, then auto. `onrun`
  applies to `Use <flow>` lines only. Saved source keeps the modes the author wrote, so changing a default re-applies to
  inheriting lines. It is the hosted form of the MiniPerf project and scenario `mode`.
- Compile on run: every run first performs the whole journey once per selected browser, before any load (tell the
  user: it has side effects such as orders or sign-ups), asks no questions, and fails with no load when a line
  cannot be compiled. `get_run_status` and `get_run_summary` return `compileOnRun.failure`. `add_runners` answers
  409 `RUN_COMPILING` while the run compiles. It is refused for tests without AI lines or with hand-built steps.
- Console authoring browsers run in the Shared Sandbox only, so authoring cannot reach private-datacenter-only
  targets. `inspect_url` and `browser_run` placement is unchanged.

### Run Runtime AI

| Tool | Args | Returns |
| --- | --- | --- |
| `get_runtime_ai_authorization` | `{ test_id }` | Browser tests use platform authorization. AI conditions require separate approval. Check interactive `generation` or the registered grant in `controlAuthorization` or `authorization`. |
| `revoke_miniperf_runtime` (write, **destructive**) | `{ test_id, generation? }` | Confirm with the user first. Send the reviewed generation for interactive controls. Omit for permanent registered revocation. Verify `authorization: null`. |
| `quote_runtime_ai` | `{ test_id, run_id?, source? }` | Include both optional fields for reruns. Decision and token bounds for the active version, or `null` |
| `list_runtime_ai_results` | `{ run_id, limit?, cursor?, control_version? }` | Use `control_version: 1` for decision receipts. Redacted outcomes, reasons, and timings with `nextCursor` |

Read `get_runtime_ai_authorization { test_id }` with test viewer access before diagnosing
a Runtime AI issue. The `available` flag alone cannot tell you what was approved.

**Registered MiniPerf tests** use the explicit grant approved at registration. Check `controlAuthorization`
for AI decisions and `authorization` for earlier grants. Inspect origins, modes and the decision budget.
A registered decision grant is active even when `authorization` is null and the provider is unavailable.
Only when the user requests revocation for this test, use `revoke_miniperf_runtime { test_id }`
with test editor access in a writable session. The CLI equivalent is
`maxoperf revoke-miniperf-runtime test TEST_ID --yes`. Verify that the response has
`authorization: null` and no `controlAuthorization`. Revocation prevents future use of that grant. It leaves existing
runs and past results in place. A new approval requires registering a new test.
The deprecated authorization PUT changes nothing. Registration and review responses use `decisionGrant` for tests with AI controls. The launch request still uses `runtime`. For a new registration, preview `miniperf cloud register` with the reviewed placement and runtime options, for example `--runtime-origin https://shop.example --runtime-mode decide --max-decisions 5 --share-evidence`. Confirm the exact source revision, origin, budget and evidence before adding `--apply`. Review the launch separately.

**AI conditions in browser and HTTP tests** require signed-in, read-only `decide` permission. Browser actions and assertions keep their platform authorization. Neither `act` nor `assert` grants `decide`.

1. Preview without traffic. For example, use `if: {ai: "Is the order ready?"}` after a request. Author both paths. A valid false selects `else` if present. A failed check stops. Use `switch` for exact labels or `decide` and `save` to reuse a boolean or label for this user and iteration. Bound `waitFor` and `while` with `maxAttempts` and `timeout`. Bound `until` with `repeat` and `timeout`. For HTTP polling, use an explicit same-origin GET or HEAD `refresh`. Never repeat the original mutation. A frozen lock pins the question. Live controls still need permission. Strict replay (`miniperf run --frozen --strict-replay`) rejects them before traffic.
2. Keep the exported test resource at schema version 1.13 or later with `browser-control-version` or `http-control-version`. Keep ordered case arrays, labels, IDs and HTTP request references. Store test-local definitions in `localFlows`, including engine, parameters, typed returns and steps. For example, bind a boolean return with `save: {ready: pickupReady}` on the flow call. Preserve `flows/<name>.yaml` and `authoring.json` privately. Use `--decision-controls` for `maxoperf export-miniperf` and `maxoperf import-miniperf`. With `import_browser_step_version`, check both destination version guards and verify the inactive snapshot before activation. Transfer, activation and compilation never grant permission to launch.
3. For an interactive run call `quote_runtime_ai { test_id }`. For a rerun include `run_id` and the selected `source` (`run_snapshot` or `current_test`). Use `maxoperf runtime-ai-quote test TEST_ID --run-id RUN_ID --rerun-source run_snapshot --json` privately. Check the revision and `aiControlV1` capability. Show the user the allowed origins, masked evidence type, driver, users, worst-case decisions out of 30 and estimated usage. Confirm paid launch and evidence sharing explicitly. If a quote is incomplete, stop.
4. Only after consent, pass `mini_perf_approval` to `start_run` or `rerun_run`. Copy the quote's `projectId`, `proof`, `users`, `revision`, `generation`, `authorizedBy` and `grant` exactly, plus `controlSha256` from `controls`. Set `kind: interactive`, `controlVersion: 1` and `authorized: true`. Set `sync_start: true` when `syncStartRequired`. Use the same source as the quote. For CLI launches, save the approval object in a private file outside the checkout. Use `maxoperf start run TEST_ID --miniperf-approval-file /private/grant.json` or `maxoperf rerun run RUN_ID --rerun-source run_snapshot --miniperf-approval-file /private/grant.json`. Obtain separate scheduling consent before submitting `miniPerfApproval` through `maxoperf api POST /v1/tests/TEST_ID/schedules --data @local.json`. Keep credentials, proofs and approval objects out of chat and version control.
5. On a changed source, edit or 409 `stale_approval`, discard approval and review again. For `release_unavailable`, `ambiguous_catalog` or `unsupported_driver`, check the driver and placement. Never substitute another source or retry an uncertain launch through another client. Check the run list or receipt first.
6. Read `list_runtime_ai_results { run_id, control_version: 1, limit: 5 }` or `maxoperf runtime-ai-results run RUN_ID --control-version 1`. For mixed runs, read action and assertion results separately without the version option. Follow `nextCursor`, refresh pending pages and restart after termination. Match observations and terminal receipts by `visitId`. Show the source path, user, iteration, attempt, selected arm, skipped slots, evidence reference, elapsed AI time and charge. Unknown cost is not zero. Never request raw evidence. For `RUNTIME_AI_DECISION_INVALID`, check labels and type. For `RUNTIME_AI_DECISION_UNCERTAIN`, check the last confirmed action. For `RUNTIME_AI_ATTEMPTS_EXHAUSTED`, review the final observation before raising limits.
7. For **Configuration → Runtime AI grant → Revoke grant**, confirm the test and affected schedules. Pass the current `generation` from `get_runtime_ai_authorization` to `revoke_miniperf_runtime` or use `maxoperf revoke-miniperf-runtime test TEST_ID --generation N --yes`. Verify the next generation and `authorization: null`. Reapprove on Run or replace affected schedules after review. Prior actions remain in effect.

**The visit before a run.** A reviewed launch of a MiniPerf test with AI-chosen (`auto`) questions makes one visit to the target before the run starts: a machine of the run walks the test, so AI picks a fixed rule or a live answer for each question with the full evidence of the visit (earlier steps and their replies, the page, the steps that follow). The visit sends masked page and response content to the AI provider and its requests can change data on the target, so say that before you start. Starting is the consent. The visit also compiles steps written as sentences that have no lock entry: it performs them on the target, sends page content and, when needed, pictures (fields and secret values hidden) to the AI provider, and makes at most 12 AI requests for one sentence. Such a project cannot skip the visit: `without_visit` is refused with 409 `MINIPERF_VISIT_REQUIRED`, so tell the user before you ask for consent. To skip the visit of a project without such steps pass `without_visit: true` to `start_run` or `rerun_run` (together with `miniperf_launch`), or `--without-visit` to `maxoperf run`, `start run` and `rerun run` (with `--review-key`); questions that need the page are then answered live. If no visit can run, the start is refused with 409 `MINIPERF_VISIT_UNAVAILABLE` and the reason; never start again without the visit on your own. Tell the user and let them choose, or fix the cause. The run's prepared review shows, for each question the visit decided, the short evidence hash and the number of looks. A rerun from a snapshot never visits. A MiniPerf source registered with `miniperf cloud push` and `miniperf cloud register` may have a WebSocket or gRPC step and a question without a lock: a confirmed start makes the visit and writes the lock into the run only (the source stays open, so every start visits). After such a step only a fixed rule is possible: when none fits, the run ends before load and its failure reason names the question. Four refusals: 409 `MINIPERF_VISIT_FILE_NAME` (the source file must be named `miniperf.yaml`: rename and register again), 409 `MINIPERF_UNRESOLVED_QUESTION_NEEDS_LOCK` (a `compiled` question with no lock: run `miniperf compile`, register the source with its lock), 409 `MINIPERF_VISIT_REQUIRED` (the v1 quote: quote again with `reviewVersion: 2`) and 409 `MINIPERF_SCHEDULE_NEEDS_PREPARED_RUN` (a schedule: run it once with approval, or register the source with a lock). A live answer after a page or HTTP step still waits for the second approval.

**CI launch** requires one reviewed saved test. After explicit approval, put only the interactive approval object in a private file outside the checkout. Use `maxoperf run --test-id TEST_ID --miniperf-approval-file /private/grant.json`. In the GitHub Action use `test-ids: TEST_ID` and `miniperf-approval-file: /private/grant.json`. Do not combine this with file sync, tags, smoke runs or configuration overrides. Delete the file after use.

**Browser steps without AI conditions** use platform authorization. Check `availability` for reasons that execution may be blocked.

1. Review the evidence policy and decision limit. Runtime AI sends a redacted viewport image and limited page structure of the pages a run visits to the AI provider. MaxoPerf retains the run outcome, timing, and usage metadata. This includes every site the run visits, including pages behind a login.
2. Activate the reviewed version with `activate_browser_step_version`. Before starting the run,
   call `quote_runtime_ai` to check admission and show the upper bounds for decisions and tokens.
   A `null` response means the active test has no Runtime AI steps. For Runtime AI results, call
   `list_runtime_ai_results` with the run ID and follow `nextCursor`.

The equivalent CLI commands are `maxoperf runtime-ai-authorization test TEST_ID`,
`maxoperf activate-step-version test TEST_ID VERSION_ID`,
`maxoperf runtime-ai-quote test TEST_ID --json`, and
`maxoperf runtime-ai-results run RUN_ID`. CLI results
fetch all pages by default. Pass `--cursor` to fetch one page starting at that cursor.

Reference a secret by its workspace secret NAME in the line text ("login using secret1 and
secret2"); values are never returned and no tool reveals them. A version with a failed line is saved
inactive and the test keeps its previous steps; fix it by compiling again (`start_browser_steps_compile`) with
`recompile_line_id` plus `guidance` (e.g. `["use the second product"]`) and the same `lines`, then
activate if it did not auto-activate. The console's per-line / "compile up to here" / auto compiles save a
`draft: true` version (inactive; the same user's next one overwrites it; `counts.notRun` > 0 or `failed` > 0
means `activate_browser_step_version` answers `AI_STEP_VERSION_HAS_FAILED_LINES`): do not treat a draft as
the test's steps, and compile for a full version. Errors: `AI_QUOTA_EXCEEDED`, `AI_STEPS_TEST_NOT_BROWSER`,
`AI_STEPS_COMPILE_TIMEOUT`, `AI_UNAVAILABLE`, `AI_STEPS_SESSION_LOST`, `AI_STEPS_COMPILE_FAILED`, `AI_STEP_VERSION_HAS_FAILED_LINES`.
Starting again while the SAME test's compile runs returns the same `running` + `compileId` (keep polling it); it attaches regardless of the new request body (new lines/guidance are ignored).
A compile running for a DIFFERENT test answers `AI_STEPS_COMPILE_IN_PROGRESS` (it is never replaced; the message
carries its `sessionId`/`compileId`): poll that one, or wait a minute and call `list_browser_step_versions` to find the new version.

## Flows and page map (AI browser steps)

Flows are named, versioned blocks of compiled steps a test runs with a `Use <name>` line; the page map names
the elements the compiler found, so one locator fix reaches every test. All tools take `workspace_id`
(except the single-test form of `update_tests_to_latest`). Guide: `reference/browser-tests.md` (section "Reuse steps").

A line that starts with Use calls a saved flow when it gives the flow's exact name, or a name with NAME=value. Any other line is a normal instruction.

| Tool | Args | Returns / notes |
| --- | --- | --- |
| `list_flows` | `{ workspace_id, q?, page?, page_size? }` | `{ items: [{ id, name, description, compileMode, uses, latestVersion, usedBy, behind }], total }` (`compileMode` = `compiled` \| `onrun` \| `runtime`, see `reference/browser-tests.md`) |
| `get_flow` | `{ workspace_id, flow_id, version? }` | The flow (params, `compileMode`, `uses`, versions) or one version (source, steps, params) |
| `save_flow_from_test` | new: `{ workspace_id, test_id, version_id, name, line_ids[], description?, replace_lines? }`; new version: `{ workspace_id, test_id, version_id, flow_id, base_version, edit_line_id }` | `{ flow, testVersion? }` / `{ version, testVersion }`. `FLOW_NAME_TAKEN`, `FLOW_LINES_INVALID`, `FLOW_VERSION_CONFLICT` (`details.latest`) |
| `update_flow` | `{ workspace_id, flow_id, name?, description?, compile_mode? }` | The flow. `compile_mode`: `compiled` \| `onrun` \| `runtime` (no new version; `FLOW_COMPILE_MODE_INVALID`). Tests keep their pin until updated |
| `delete_flow` | `{ workspace_id, flow_id, force? }` | `{ flowId, deleted }`; `409 FLOW_IN_USE` lists the tests unless `force` |
| `get_flow_usage` | `{ workspace_id, flow_id }` | `{ tests: [{ testId, name, pinnedVersion, behind }] }` |
| `update_tests_to_latest` | `{ test_id, flows?, page_map? }` or `{ workspace_id, flow_id \| element_id, test_ids[] (<=50) }` | New active test version; the bulk forms return `{ results: [{ testId, ok, versionId?, code? }] }`. `FLOW_UP_TO_DATE`, `PAGE_MAP_UP_TO_DATE`, `FLOW_PARAM_MISSING` |
| `get_page_map` | `{ workspace_id, q? }` | `{ pages: [{ id, name, urlPattern, elements: [{ id, name, locators, revision, usedBy, behind }] }] }` |
| `get_page_map_element_usage` | `{ workspace_id, element_id }` | `{ tests: [{ testId, name, pinnedRevision, behind }] }` (flows not counted) |
| `update_page_map_element` | `{ workspace_id, element_id, name?, locators?, merge_into?, delete? }` | A locator change marks tests "Update available"; then call `update_tests_to_latest` |
| `update_page_map_page` | `{ workspace_id, page_id, name?, url_pattern?, title_pattern?, delete? }` | `PAGE_MAP_PAGE_IN_USE` blocks delete |

## Directive library (AI steps)

A **directive** is guidance text for the AI compiler. The workspace **Directive library** stores named directives
(name 1-80 characters, text 1-2000, at most 200 per workspace) so a test or line can reuse them. **Use is copy:** the
console inserts the text into the test's directive (the "Directive for all steps" **Test setting**) or a line's guidance,
and from then on the two are independent; editing or deleting a library entry never changes a test. Use it when the same
guidance ("wait for spinners", "accept the cookie banner first") applies to many tests. (Not the `@` menu step-syntax snippets.)

| Tool | Args | Returns / notes |
| --- | --- | --- |
| `list_directives` | `{ workspace_id, q?, page?, page_size? }` | `{ items: [{ id, name, text, updatedAt }], total, page, pageSize }` |
| `get_directive` | `{ workspace_id, directive_id }` | The directive; `404 DIRECTIVE_NOT_FOUND` |
| `create_directive` | `{ workspace_id, name, text }` | The directive. `DIRECTIVE_NAME_TAKEN`, `DIRECTIVE_NAME_INVALID`, `DIRECTIVE_TEXT_INVALID`, `DIRECTIVE_LIMIT_REACHED` |
| `update_directive` | `{ workspace_id, directive_id, name?, text? }` | The directive; send at least one (`DIRECTIVE_UPDATE_EMPTY`) |
| `delete_directive` | `{ workspace_id, directive_id }` | `{ directiveId, deleted }`; soft delete, tests that copied the text are unaffected |

As code: `maxoperf get directives`, `maxoperf apply -f directive.yml` (`kind: directive`, `name`, `text`), `maxoperf delete directive <name> --yes`; `export_resource` exports them. Console: Directives in the workspace nav. Docs: `/docs/console-guide/ai-steps/#directive-library`.

## Deleting things (soft delete)

Tests, runs, PDCs and teams are **soft-deleted**: hidden from lists and not reachable by id, never physically removed. `delete_test {test_id}` and `delete_run {run_id}` (also on Loadrigo) are blocked while a run is in progress / the run is not finished (409 `TEST_HAS_ACTIVE_RUN`, `RUN_NOT_TERMINAL`); a test used by a VarioTest is blocked (`TEST_IN_VARIOTEST`). A deleted test's past runs stay visible, labelled as a deleted test. `delete_private_datacenter` (409 `PDC_IN_USE` with a blocker list) and `delete_team` (409 `SYSTEM_TEAM`) need `confirm_name` equal to the entity name and are **not** on Loadrigo. CLI: `maxoperf delete test|run|pdc|team <id>`.

`maxoperf push` matches tests **by name**, so it re-creates a test that was deleted in the console.

## Account administration

- **Tags** are free-form labels on tests and runs. `list_account_tags` is the catalogue; renaming or deleting
  one rewrites every item in every workspace, so it is account-owner only and you should quote the counts to
  the user first. Deleting a tag never deletes the tests/runs; a notification rule whose only tag was deleted
  is disabled rather than widened.
- **Members** — roles are `owner`, `billing_manager` and `member`. `lastActiveAt` is the last authenticated
  request, not a login time. Removing a person revokes the API keys they created in this account.
- **Billing contact** — if one is set, receipts and payment-failed notices go to it instead of the default
  recipient. Ask the user before changing it.

Tool arguments:

| Tool | Args | Returns |
| --- | --- | --- |
| `list_account_tags` | *(none)* | Distinct tags with `testCount`/`runCount` and `canManage` (account owners only). |
| `rename_account_tag` (write) | `{ tag, new_name }` | Renames the tag on every test, run and notification-rule filter; merges if `new_name` exists. Returns the blast radius. |
| `delete_account_tag` (write) | `{ tag }` | Removes the tag everywhere (tests/runs are kept). Rules left with no tag are disabled, never widened. |
| `list_account_members` | `{ q?, team_id?, page?, page_size? }` | Members with `accountRoles`, teams and `lastActiveAt` (null = never seen). |
| `set_account_member_role` (write) | `{ member_id, account_role: 'owner'\|'billing_manager'\|'member' }` | Account owners only; the last owner cannot be demoted (409). |
| `remove_account_member` (write) | `{ member_id }` | Removes the person from every team, revokes their access and the API keys they made here. Owners only; never the last owner. |
| `resend_account_invite` (write) | `{ invite_id }` | Re-sends a pending invite and extends expiry 7 days; one resend per minute. |
| `get_billing_contact` | *(none)* | `{ configured, name, email, canManage }` — where receipts and payment notices go. Neither billing contact tool works with an API key or in Loadrigo chat; use Billing in the console there. |
| `set_billing_contact` (write) | `{ email, name? }` | Owner or billing manager. Billing mail then goes to `email`. |

## Dashboard layout and build workflow

#### `layout` shape

`layout` is passed straight through to the API's dashboard-layout validation — build it, don't
guess at it. Top level: `{ version: 1, charts: [...] }`; each chart is
`{ id, title, chartType, span, order, queries }` (full example below).

- `chartType`: one of `line | area | bar | pie | donut | radar | treemap | table`.
- `span`: one of `4 | 6 | 12` (a backward-compatible width hint; new layouts may omit it).
- `queries[]`: same query-row shape `query_run_metrics` uses, camelCase (`queryId`, `metricId`,
  `aggregation`, `alignmentPeriod`, `groupBy`, `filters`) — reuse the exact rows you already
  validated via `query_run_metrics` before saving them into a chart.
- `chartOptions.table`: for `chartType: "table"`, optional `columns`/`defaultSort`/`pageSize`.

Two-chart example (line + treemap), from a latency + error dashboard:

```jsonc
{
  "version": 1,
  "charts": [
    { "id": "c1", "title": "p95 by location", "chartType": "line", "span": 6, "order": 0,
      "queries": [{ "queryId": "q1", "metricId": "latency.p95", "aggregation": "p95",
        "alignmentPeriod": "auto", "groupBy": ["location"] }] },
    { "id": "c2", "title": "Errors", "chartType": "treemap", "span": 6, "order": 1,
      "queries": [{ "queryId": "q1", "metricId": "errors.count", "aggregation": "sum",
        "alignmentPeriod": "auto", "groupBy": ["errorCode"] }] }
  ]
}
```

#### Build workflow

1. `get_metrics_catalog` — discover real metric ids, categories, units, dimensions, aggregations.
2. `query_run_metrics` — validate the queries you intend to chart actually return data.
3. `create_dashboard` — same query rows, now embedded per-chart in `layout.charts[].queries`;
   pass `run_id` to get a `consolePath` back.
4. Navigate the user to `consolePath` (or tell them the dashboard is saved and where to find it).
5. To change an existing dashboard, `get_dashboard` → edit the returned `layout` → `update_dashboard`.

An invalid `layout` comes back as a normal tool error (`isError: true`) with the server's
validation message — read it and fix the layout rather than guessing again from scratch.

## k6 scripts: load owner, versions, files, metrics and browser

**Load owner** (`loadProfile.loadOwner`; MCP `load_owner`): `platform` (MaxoPerf's virtual users,
ramp-up and duration drive the script), `script` (the script's own `options` run) or `auto` (resolved once
at the first validation: `script` when the options declare `vus`, `duration`, `stages` or `scenarios`).
MCP `create_test` sends `auto` for a single k6 or miniperf test with no owner. CLI, GitOps and plain API
writes never add it, so those tests behave as `platform`.

With `script`, `virtualUsers` is the **declared peak** and `durationSeconds` the **declared maximum
duration**, `browserVirtualUsers` the declared browser peak. Billing uses the declared peak. Written values
are kept. They are filled once from the script only when an agent (or the console) gave none; CLI and GitOps
writes are never filled. A run stops when observed VUs or time exceed the declaration. Add runners is
refused for script-owned runs, and `setup`, `teardown` and `handleSummary` run once on every runner.

Error codes: `SCRIPT_LOAD_EXCEEDS_DECLARED` (422 at run start; raise the declared values),
`K6_LOAD_DECLARATION_REQUIRED` (script unreadable; write the values), `K6_BROWSER_REQUIRES_SCRIPT_LOAD`,
`K6_BROWSER_DECLARATION_REQUIRED` (write `browserVirtualUsers` of at least 1), `LOAD_OWNER_INVALID`,
`RUNNERS_EXCEED_LOAD`. Every browser test (any engine) needs the plan's Browser testing entitlement at save
and run start: 403 `BROWSER_TESTING_NOT_ENTITLED`.

**Version** (`k6Version`, MCP `k6_version`): `"1"` (default) or `"2"`. `"2"` has no live VU, throughput or
pause controls and refuses `externally-controlled` scenarios.

**Files**: keep the relative paths the script imports (`lib/helpers.js`, `data/users.csv`). MCP
`upload_test_file` takes `path`; CLI `maxoperf upload test-file <test> <file> --role test_asset --path
lib/helpers.js`. On a test with folder paths, upload with `path`, and delete with `call_platform_api`
`DELETE /v1/tests/{testId}/files/{fileId}` and `query: {"tree": true}` (otherwise 400
`TEST_FILE_PATH_INVALID`). A `k6 archive` `.tar` can be the entrypoint; its custom metrics have unknown
type. Files the script writes in its working directory (`handleSummary`, `page.screenshot`) become run
artifacts.

**Metrics**: every k6 metric is queryable as `k6:<metric>` (`k6:checks`, `k6:ws_connecting`, custom ones):
MCP `get_metrics_catalog` (`origin: "k6"`) then `query_run_metrics`; CLI `maxoperf metrics-catalog run` and
`maxoperf metrics run`.

**Criteria**: `subject = k6:<metric>[{key:value,...}]:<agg>`, for example `k6:checks:rate` or
`k6:ws_connecting{scenario:chat}:p95`. `agg`: `count`, `sum`, `per_second`, `rate`, `value`, `min`, `max`,
`avg`, `med`, `p<N>`. A criterion with no data passes with a warning: status `skipped` with
`notEvaluatedReason` (`no_data`, `series_folded`, `unknown_type`), shown as not evaluated, never as passed.

## Resources as code (export, schemas, applying)

Every resource kind (tests, configs, virtual services, fleets, alert rules, datasets and more) has a file format. `list_resource_kinds` returns the kinds (kind, plural = the `.maxoperf/<plural>/` directory, scope, apply order, schema URL); `get_resource_schema {kind, version?}` returns the published JSON Schema to author or validate a file against.

- `export_resource {kind, id}` returns `{ kind, id, key, placement, filename, yaml, files }` for one resource by its entity id (never a `maxoperf://` URI). Without `id` it exports many (`workspace_id`, `project_id`, `kind` narrow it) as `{ documents, files, skipped, truncated, nextCursor }`. If `truncated` is true the export is incomplete: call again with `cursor = nextCursor` until `truncated` is false, and say so rather than presenting a partial result as complete. `skipped` lists what could not be exported (`{kind, count, reasons:["forbidden"]}` = resources the caller cannot view). A resource you cannot view is a 404; one the format cannot express exactly is `422 EXPORT_UNSUPPORTED_RESOURCE` (relay `details.reasons`). Secret values are never exported, only `valueFrom` bindings. `export_test_as_code` keeps its older behaviour; for the tests it refuses (vario, builder, functional, browser) use `export_resource` with `kind: test`. `skipped` can also carry warnings for documents that **were** exported (for example `apm_section_requires_workspace_export`).
- References between resources are `maxoperf://<kind>/<key>` URIs (`maxoperf://<kind>/name:<name>` for a target that is not exported). Apply order follows the kind order from `list_resource_kinds` (lower first), so bind a virtual service, secret or config to a test by reference in the test file.
- Applying: plan and apply run in the `maxoperf` CLI or the GitHub Action (`maxoperf plan`, `maxoperf apply`, `--prune`), never through MCP, because they need the repo files and a client-side engine. Through MCP, create or update with the per-resource tools (`create_test`, `create_config_value`, `upsert_alert_rule`, ...). `list_tests` takes `tag` (repeatable, matches ANY).
- The ownership ledger (`/v1/resources/ledger*`: which repo file owns which resource, plus the sync lock) is engine-internal. `call_platform_api` may read it with GET, but every write (PUT/POST/PATCH/DELETE) is rejected: the engine writes it with its own CLI key, and an agent that could write it could forge or steal prune ownership (the ability to make `--prune` delete a resource).

## CI/CD and GitHub Actions

Tests as code, the GitHub Action, deploy hooks (console-created) and per-run `config_overrides`: `reference/ci-cd.md`.

## Preinstalled open-source plugins

Runner images released after 29 November 2026 ship these (an older self-hosted agent image does not).
All are inert unless the test uses them. Upload the script as usual; docs are under
`https://www.maxoperf.com`.

| Use it when | Import / enable | Docs |
| --- | --- | --- |
| Change users, pause or properties of a Locust run | automatic with live controls; `import maxoperf` | `/docs/plugins/locust-live-control/` |
| Same for Gatling (the script must opt in) | `import com.maxoperf.gatling.MaxoPerf` | `/docs/plugins/gatling-live-control/` |
| LLM streaming (TTFT, tokens) in Locust | `from maxoperf_locust_llm import LLMClient`; pass `base_url=` (the test's `default-address` overrides `host`) | `/docs/plugins/locust-llm/` |
| LLM streaming in k6 | `import { request } from 'k6/x/maxoperf-llm';` (not together with an auto-resolved extension) | `/docs/plugins/k6-llm/` |
| LLM streaming in JMeter | sampler "LLM Streaming Request (MaxoPerf)", already in `lib/ext` | `/docs/plugins/jmeter-llm/` |
| LLM streaming in Gatling | `com.maxoperf.gatling.llm.javaapi.LlmDsl` or `com.maxoperf.gatling.llm.Predef._` | `/docs/plugins/gatling-llm/` |
| OAuth2 tokens in JMeter | element "OAuth2 Token (MaxoPerf)" + `${__maxoperfOAuth2Token(refName)}` | `/docs/plugins/jmeter-oauth2/` |
| OAuth2 tokens in k6 | `import { OAuth2Client } from '/opt/maxoperf/k6/maxoperf-k6-oauth2.js';` | `/docs/plugins/k6-oauth2/` |
| gRPC from Locust | `from maxoperf_locust_grpc import GrpcUser`; add a MiniPerf `pip-install` service with `grpcio==1.76.0`, `protobuf==6.33.1` | `/docs/plugins/locust-grpc/` |
| gRPC from Gatling | list `/opt/maxoperf/gatling/maxoperf-gatling-grpc-all.jar` and the stubs jar in `modules.gatling.additional-classpath` | `/docs/plugins/gatling-grpc/` |

## Finding docs and API endpoints

Three read-only tools answer "how do I" and "which endpoint" questions; prefer them to guessing.

- `search_docs {query}` — ranked excerpts from the public docs, each with a citable `https://maxoperf.com/docs/...` URL. Excerpts are short.
- `read_doc {url}` — the whole docs page, in order, for a URL from `search_docs` (anchor ignored) or a slug like `tunnels/create-a-tunnel`. Call it when an excerpt does not settle the answer, then cite the page URL.
- `search_endpoints {query?, tag?, limit?}` — ranked, word-based search over the public API. Use plain words ("create a load test", "cancel run"); results are best-first. Then call the endpoint with `call_platform_api`.

## External MiniPerf reports: links and evidence

Reports uploaded to a project can get a public link and a redacted evidence attachment. Use
`call_platform_api` or `maxoperf api`, with the report `name`, `digest` and `revision` from
`GET /v1/projects/{projectId}/miniperf`. Ask before creating a public link: anyone who has the URL can open it.

| Task | Request |
| --- | --- |
| Open in the console | The upload receipt's `consoleUrl` |
| Create or replace a public link (project editor) | `POST /v1/projects/{projectId}/miniperf/{name}/reports/{digest}/share?revision=…` with `{"expiry":"1day"\|"2weeks"\|"1month"\|"1year"}`. The URL is returned once. |
| Check or revoke it | `GET` or `DELETE` on the same path |
| Attach evidence (project editor) | `PUT …/reports/{digest}/evidence?revision=…` with up to 200 `{step, outcome, responseCode, message, bodySnippet}` entries, 1 MiB in total. The server redacts secrets again. An empty list removes it. |
| Read evidence (project viewer) | `GET` on the same path. Public links never include it. |
| Upload without signing in | `POST /v1/public/miniperf/reports` with `{payload}`: 24 hour link, 2 MiB, 10,000 buckets, 5 per hour and 20 per day per IP address. |
| Claim that upload (project editor) | `POST /v1/projects/{projectId}/miniperf/{name}/claim-report` with `{token}`. The anonymous link stops working. |
