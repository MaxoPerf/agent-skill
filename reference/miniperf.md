# MiniPerf

Load this before any MiniPerf task, MiniPerf run diagnosis or `maxoperf` CLI workflow.

## Choose the workflow by intent

For an agent operating MaxoPerf through MCP, follow the connection check and ordered workflow below.
Keep every permission, preview and approval gate. Never switch to a CLI to bypass a missing tool,
authentication error, denied action or console-only operation.

For CLI guidance or an authorized repository workflow, start with the user's goal.

- **Manage MaxoPerf as code** with the MaxoPerf CLI. Use `maxoperf push` to sync repository
  resources. `maxoperf run --junit reports/maxoperf.xml` can apply tests, start runs, wait for
  results and gate CI. Treat it as a launch. See `reference/ci-cd.md`.
- **Run a test** with MiniPerf. Start with `miniperf plan miniperf.yaml --explain` for local
  inspection. To replay a reviewed journey, use `miniperf compile miniperf.yaml`, inspect the
  lock and use `miniperf run miniperf.yaml --frozen` only for authorized targets and load.
  Read "Write and run a local journey" before writing YAML.
  Local planning needs no MaxoPerf connection. Local results have no managed run link.
- **Plan a MiniPerf migration** with project and test editor access. Call hosted MCP
  `list_miniperf_migration_inventory` with `project_id`. For an authorized CLI workflow use
  `maxoperf miniperf inventory --project ID --json`. Both read
  `GET /v1/projects/{projectId}/miniperf/migration/inventory?schedulePins=1&dependencyPins=1`.
  Later requests append `&after={testId}`. Omit the cursor initially.
  Walk every page of up to 100 tests, passing the previous `nextAfter` as the exclusive
  `after` argument or `--after` flag until it is `null`. Keep the account and project fixed.
  Keep each test ID, `scheduleDigest` and `dependencyDigest`, even at zero counts. Require
  64 lowercase hexadecimal characters per digest. Stop on missing or invalid digests.
  Use an API supporting both flags. The legacy `schedulePins=1` response is insufficient.
  Compare binding rows, file metadata, Vario relationships and EUX identities when
  `dependencyDigest` changes. Verify referenced contents separately. A change to either
  digest invalidates both batch revisions even if counts match.
  Report incomplete coverage if a page fails. Group tests by `route` and flag drafts,
  pinned flows, bindings, enabled schedules, Vario relationships and EUX probes.
  `draftCount` counts drafts without exposing their contents. Treat routes as review hints.
  Verify conversion and replay separately. An inventory request authorizes no changes or load.
- **Export a local batch** using `maxoperf miniperf export-batch --project ID --json`.
  Inspect each record and report quarantined items. To save authorized local copies, repeat
  with `--revision SHA256 --output PRIVATE_DIRECTORY` using the top-level revision. Preview
  again before resuming. Reuse the directory only for the same revision. Preserve edits
  and review changed batches before exporting to a new directory. Keep
  private authoring files out of source control. The hosted inventory tool cannot write
  local files. Saving a batch leaves cloud tests and schedules unchanged.
- **Stage saved versions as separate cloud sources** with
  `maxoperf miniperf stage-batch --project ID --json`. This reads saved test versions,
  ignoring local edits. Check destination, generated files, binding names and quarantined
  records. With authorization to upload the reviewed sources, repeat with
  `--apply --revision STAGE_SHA256` using the top-level staging revision. Check
  `list_miniperf_sources` after interruptions and preview staging again. Resume only if the
  revision still matches and approval covers the remaining uploads. Get fresh approval
  for changes. Stop on a conflicting head and preserve user edits. Staging grants no
  execution or schedule changes.
- **Move between the two** with `maxoperf export-miniperf` and `maxoperf import-miniperf`
  for supported saved tests. Preview changes, keep private authoring data and credentials out
  of source control, and apply only the reviewed revision. When the preview reports
  `includesLiveInstructions`, review the exported prompts and directives before sharing.
  In the browser builder, save visual edits and select miniperf in the YAML preview. Check the
  active version before downloading. Unsaved instruction edits are excluded.
  Keep `request.retry` in a native MiniPerf project using journey schema 1.9.0.
  Review the maximum GET or HEAD attempt count before running. The saved HTTP editor
  cannot preserve this policy. Never strip it to force a successful import.
  Use a MiniPerf journey 1.4.0 reader for ordered `ai.action` lists. Keep repeated checks
  in their saved order and review fresh locators and expected values independently.
  For fresh form steps preserve `go`, `type`, `press`, `wait`, `click` and `assertText` in order.
  Review the explicit URL, nonsecret literal input and wait duration in the instruction.
  Use ordinary compilation for navigation and form entry. A local line that needs the page
  is compiled in a browser; see "Write and run a local journey".
  An authored `compiled` list can omit `action` and `mode` in the MiniPerf development
  build when the effective mode is auto or compiled. MaxoPerf exports explicit fields.
  For one named `storeText` or `storeValue`, keep `save` on the parent. Verify the child ID,
  selector order and variable reference after export. Runtime steps always need an explicit
  action, including when a flow or scenario supplies the mode.
  When switching a named read to runtime, keep its compiled locator and parent `save`.
  Verify the same parent and child IDs after switching back. Use `--edit-structure` for
  multi-action mode switches. Keep the list together and in order. Verify one runtime
  decision and restore all child IDs before replaying the compiled version.
  For reviewed forms with `go`, `wait` or `press` pins use journey 1.5.0. Import with
  `--edit-structure` in an existing transaction. Review the inactive version and export
  again before replay. Check each fallback list independently. Keep form navigation,
  waits and keyboard events compiled. A single CSS selector can export as one locator.
  When importing edits to fresh instructions or directives, keep the ordered actions intact.
  If `recompileRequired` is true, check `pendingLines`. Recompile and review the inactive
  version in MaxoPerf before activation. Previous actions belong to the old prompt.
  A `compile-on-run` line resolves again per run. Prior locks do not authorize fresh actions.
- **Edit MiniPerf YAML** using the shared grammar. Every new MiniPerf-owned multiword key,
  including nested fields and step names, must accept camelCase and kebab-case. Use camelCase
  in generated files and preserve existing spellings in edits. Reject both spellings in the
  same mapping even with equal values. Keep user data and third-party keys literal.
  Separate steps may repeat an action, including `assertText` and `assert-text`.
- **Share a standalone test** without a prior browser export. Compile locally with
  `miniperf compile search.yaml`. Review `miniperf project pack search.yaml --json` and use its revision for
  `miniperf run search.yaml --frozen --project-revision REVISION --json`. Preview
  and push the frozen project first. Preview `miniperf cloud upload-results` using the run's
  `directory`. Check the external report digest and matching revision before upload.
  Upload and registration each need separate approval from a billable launch.
- **Review a VarioTest or EUX test** with `get_miniperf_composite_review` and the parent `project_id` and `test_id`. Read each registered MiniPerf source in order, including repeated members. Supply the previous `digest` as `expected_digest` to check for changes. Stop on a mismatch. The review excludes overrides and costs and cannot approve a launch.
- **Start a registered VarioTest or EUX test** in three steps. 1) Review: `get_miniperf_composite_launch_review` returns each occurrence's schedule and failure criteria, the totals for the whole start (runs, peak users and workers, scheduled and maximum seconds, estimated and maximum VU-hours), blockers and a `digest`. Resolve every blocker first and never change a worker count to clear one. 2) Confirm: show the totals to the user and get explicit approval of that digest. A new digest cancels the approval. 3) Start: `start_miniperf_composite_run` with the digest, a fresh `idempotency_key` and `authorize_start: true`. It is billable, one run per member under one parent. After a lost response call `get_miniperf_composite_receipt` with the same key before retrying. CLI: `maxoperf miniperf composite-launch-review --output review.json`, then `composite-run --review review.json --digest DIGEST --key KEY --authorize-start`. The connector client cannot start composites.
- **Check a registered MiniPerf test** with `get_miniperf_review` (`project_id`, `test_id`) or `maxoperf miniperf review --project PROJECT --test TEST`. This read-only summary omits proof and binding values. Use `miniperf cloud review` privately to recover a file. Check receipts before retrying an uncertain launch. Recovery never grants permission to start traffic.
- **Show a local run live** (MiniPerf or another local runner) with `maxoperf external-run start --project ID --name NAME`
  or hosted MCP `start_external_run`. It starts no runners and no load, and returns `runId`, `ingestUrl` and a
  run-scoped `ingestToken` (keep it private). Finish with `maxoperf external-run finish --project ID --run-id ID
  --status passed|failed` or `finish_external_run`. Limits: 3 live runs per account, 100 labels, 1 second buckets,
  5 batches a second, 256 KiB a batch, 5 GB per account in any 30 days. A run stops after 5 minutes without data or after 4 hours.
- **Find MiniPerf source revisions** as a project editor with `maxoperf miniperf sources --project ID --json`
  or hosted MCP `list_miniperf_sources` with `project_id`. Explain the name, sequence and revision.
  Restores repeat the original hash. Keep the chosen hash pinned when new uploads arrive.
- **Compile an uploaded MiniPerf source** with `maxoperf miniperf compile` in preview mode.
  Review the project, test, source revision, new output name, call limit and request key.
  Obtain explicit approval for provider access and charges before using `--apply --authorize-generation`
  or hosted MCP `compile_miniperf_project` with `authorize_generation: true`.
  After interruption use `maxoperf miniperf compile-status` or `get_miniperf_compilation` with
  the identical selection and key. Inspect the returned frozen copy before any launch.
  Cloud compile opens no browser, sends nothing of a page and answers with actions only, so it does not
  detect a partly done step. A new or changed English line needs AI, so call limit 0 fails for it.
  Optionally narrow generation with `--scenario NAME` and at most one of `--step`, `--until` or
  `--changed` (MCP `scenario`, `step`, `until`, `changed`). The frozen copy still needs every
  other step already compiled in the source lock.
- **Run one MiniPerf journey file in the cloud** with `miniperf cloud run shop.yaml --region REGION`
  and `MAXOPERF_API_KEY`. `REGION` is a cloud region (`us-east-1`) or the ID of a shared or private Kubernetes
  location (`pdc-…`, from `list_execution_locations`), which runs one worker. Without a terminal it writes and starts nothing: it prints the account,
  project, targets, files, load and failure criteria, then the approval command. Show that review and
  run the printed command only after explicit approval. It can start billable load, and each start
  adds a saved test. After an unconfirmed start run the printed `cloud status` line before repeating
  the same command. Its key cannot start a second run. The printed `cloud cancel` line stops the run.
  A question with `mode: compiled` runs too once `miniperf compile` has put its rule in the lock, because it
  needs no AI at run time. A question without a rule is refused with the compile command, and runtime AI needs its own review.
  If `miniperf cloud --help` lists no `cloud run FILE`, take the steps below.
- **Run a MiniPerf project in the cloud step by step** with its cloud extension. Preview `miniperf cloud push`
  and review files before transfer. Register the uploaded revision with `miniperf cloud register`.
  Preview `miniperf cloud run` with its review file, destination and launch key. Verify targets,
  load, bindings and any AI evidence permissions. For an approved launch, repeat the preview
  command with `--apply --authorize-load --confirm "$CONFIRM"` using its digest. This can start billable load.

The CLI roles intentionally overlap and may grow. For shared operations, use the same MaxoPerf APIs
and preserve their resource, revision, authorization and retry semantics. Choose one execution path.
After an uncertain launch, check its receipt before retrying with the original key. Never launch
again through the other CLI. Check installed command help and server capabilities first. Keep
both CLIs up to date when they exchange projects.

## Write and run a local journey

For every step key (`click`, `pauseFor`, `scriptEval` and more) call get_agent_skill `miniperf-steps`.

A click on a random link has no fixed target, so do it in a script step. `go` to the address of the link opens the page without a click.

```yaml
- repeat: 10
  steps:
    - scriptEval: |
        const links = [...document.links].filter((a) => a.origin === location.origin && a.offsetParent);
        links[Math.floor(Math.random() * links.length)]?.click();
    - pauseFor: 1s
```

Start with `miniperf run https://demo.maxoperf.com --users 10 --duration 30s`, then use the address of the
user's own application. It writes a journey under
`.miniperf/quick/`, prints the load and fails with exit 3 if any request failed. Neither option means
one request, users alone 30 s, duration alone one user. Both options also override a journey file with
one execution row. `miniperf run FILE` runs a file, including a workload file that only names a script
under `scenario`; `--users`, `--duration` and `--frozen` are refused for it.

```yaml
baseURL: https://demo.maxoperf.com
execution:
  - scenario: shop
scenarios:
  shop:
    steps:
      - transaction: Checkout
        steps:
          - request: /products
          - request: /checkout
            label: Place order
reporting:
  - module: passfail
    criteria:
      - p95 of Checkout > 500ms
      - fail > 1%
```

- **Criteria.** Journeys use failure criteria only; there is no `thresholds` or `expect` key. Operators
  `>=`, `<=`, `==`, `=`, `!=`, `<` and `>` work with or without spaces, a label can be quoted and every
  percentile from `p0` to `p100` is computed. A label that matches nothing is refused before traffic.
  Rules are checked at the end of the run; `stop: true`, time windows, `bytes` and `avg-lt` are refused.
- **Error budget.** With a `fail` rule, a failed step counts the iteration as failed and the user goes on.
  Without one that counts it, the user ends and the run exits 1.
- **Missing labels in workload files.** A local run fails with exit 3 unless the rule has
  `optional: true`. A managed runner only warns.
- **Unknown keys** are errors with line, column and a suggestion (`miniperf check FILE`). A managed run
  only warns about a new check.
- **English steps.** A plain text line under `steps` is a step. New actions need an AI provider: the saved
  or installed one is found once (`miniperf ai use`). Current locks and explicit steps replay without one.
  Old `provider: native` locks replay while the line is unchanged.
- **The page.** For a line that needs the page, a terminal run asks once, then opens a browser. The page is
  shared with the named provider by default: its elements and texts and, on request, parts of the DOM or a
  screenshot. Passwords, project secrets and field values are never sent. An HTTP step without a URL may read up
  to 4 GET or HEAD addresses of the project's own origins, without credentials. Without a terminal this needs
  `--allow-generated`. `--no-share-page` (SDK `sharePage: false`) turns it off. Replay sends nothing.
  The AI can look closer, act on the page to find out more, ask which was meant or refuse, and a partly
  done step fails. This holds for the local CLI, the MiniPerf MCP server and the SDK, not cloud compile.
- **Results.** `miniperf inspect` opens the last run, `--compare` shows the change and `--html FILE` writes
  a report. `miniperf ci` exits 0 pass, 1 error or failed check, 2 usage, 3 criterion breach, 4 frozen
  lock drift, and skips workload files.

## Diagnose a MiniPerf load

For MiniPerf loads, check `get_run_status` → `testConfiguration.miniPerfCaptureStatus` first.
If it is `disabled` or `image_unavailable`, skip body lookups and explain why capture was off.
See [diagnostics](reference/diagnostics.md#match-a-failure-to-its-captured-body) for missing fields.
For step and request errors, pass `sample_kind` to `get_run_errors`. Copy the group's `sampleKind`
and exact `stepLabel` into `sample_kind` and `step_label` on every body list lookup, including retries.

## Match a failure to its captured body

For a managed MiniPerf load, read `testConfiguration.miniPerfCaptureStatus` from
`get_run_status { run_id }` in either response format. Use the run's saved setting even
if the test has since changed.

- `enabled` means the worker was asked to capture representative failures. Check each
  exchange for actual body availability.
- `disabled` means the test had capture turned off. `image_unavailable` means the
  selected worker image lacked the capture capability. In either case, skip body
  lookups and continue with grouped errors and metrics.
- `unknown` or a missing field leaves the policy unresolved. An empty body list
  cannot establish whether the run had errors.

1. Call `get_run_errors { run_id, sample_kind: "request" }` for request failures. Use `"step"`
   for step failures. The default is `"transaction"`.
2. Copy the group's `sampleKind`, `stepLabel` and `signature`. For example, call
   `get_run_error_bodies { run_id, sample_kind: "request", step_label: "Checkout", signature }`.
   Keep the same scope on every retry, including when you switch to a status or category filter.
   A step label requires a sample kind. Omitting the label or passing an empty string selects
   only the root for that kind. Without either field the list returns root transactions.
3. Pass the selected row's opaque `rowId` to `get_run_error_bodies { run_id, row_id }`.
   Omit both scope fields on this detail call. Add `response_format: "detailed"` for full redacted text.

If the tool reports `ERROR_SCOPE_MISMATCH`, stop the lookup and report that the API could
not confirm the requested scope. Removing the filters could attach another failure's body.

Check `requestBodyAvailability` and `responseBodyAvailability` separately. A value of `captured`
means the producer retained data, `known_empty` means it measured zero bytes, and `unavailable`
means it could not supply the body. A null or missing value leaves the capture status unknown.

## MiniPerf projects

| Tool | Args | When to use it |
| --- | --- | --- |
| `list_miniperf_migration_inventory` | `{ project_id, after? }` | Plan migration with project and test editor access. Read up to 100 tests per page. Each row gives the suggested route, saved versions and flow pins, draft and schedule counts, `scheduleDigest`, `dependencyDigest`, Vario and EUX relationships and binding counts. |
| `set_miniperf_test_engine` (write) | `{ project_id, test_id, action: status\|switch\|rollback, native_test_id?, reader_version?, reason? }` | Per-record switch of a saved test to its registered native twin, or back. Read `status` first. `switch` needs the newest native reader version you support. Older readers get `MINIPERF_READER_INCOMPATIBLE`. Both writes are idempotent and audited server-side. Started runs keep their engine. It starts no run. |
| `get_miniperf_composite_review` | `{ project_id, test_id, expected_digest? }` | Compare saved MiniPerf revisions, users and placement for VarioTest members or EUX roles. Read only. |
| `get_miniperf_composite_launch_review` | `{ project_id, test_id }` | Review a VarioTest or EUX start: schedule, criteria, totals (runs, users, workers, seconds, VU-hours), blockers and digest. Read only. |
| `start_miniperf_composite_run` | `{ project_id, test_id, digest, idempotency_key, authorize_start: true }` | Billable. Start the reviewed composite after the user confirmed the digest. Cancels when the digest changed or blockers exist. |
| `get_miniperf_composite_receipt` | `{ project_id, test_id, digest, idempotency_key }` | Read the run for a start key after a lost response. Read only. |
| `get_miniperf_review` | `{ project_id, test_id }` | Inspect a registered test as an editor. The summary includes the revision, placement, users, browsers, estimated VU-hours, binding names, runtime limits, control demand, driver and required synchronization. It omits the launch proof, binding values, private IDs and origins. |
| `list_miniperf_sources` | `{ project_id }` | As a project editor, list uploads and restores newest first. Select the exact name and revision. A restore can repeat a hash with a new sequence. |
| `list_miniperf_local_results` | `{ project_id }` | List imported local results (portable MiniPerf reports) newest first with name, revision, digest and createdAt. No report bodies. |
| `get_miniperf_local_result` | `{ project_id, name, digest, revision? }` | Export one imported report as `payload`. Save it as JSON and run `miniperf import FILE --format miniperf-report` to import it locally again. Omit `revision` for results stored without source. |
| `import_miniperf_local_result` (write) | `{ project_id, name, revision?, payload }` | Import the JSON that `miniperf project report` or `miniperf import --report` writes, including `contentSha256`. Starts no load; the report stays untrusted. Repeating it returns the same receipt. |
| `start_external_run` (write) | `{ project_id, name }` | Register a local test so its results appear live. Returns runId, ingestUrl and a run-scoped ingestToken. Starts no load. |
| `finish_external_run` (write) | `{ project_id, run_id, status }` | Report the verdict (`passed` or `failed`) of a live external run. |
| `compile_miniperf_project` (write) | `{ project_id, name, revision, test_id, output, max_calls, scenario?, step?, until?, changed?, idempotency_key, authorize_generation: true }` | Only after explicit approval of the source, test, separate output name and generation budget of 0–100 calls. A new or changed English line needs AI, so 0 fails for it. Compiles actions only, from no page. Generation may incur charges. It starts no load. |
| `get_miniperf_compilation` | `{ project_id, name, revision, test_id, output, max_calls, idempotency_key }` | After an interruption or a pending response, look up the receipt with the original inputs and key. Check for `ready`, `pending`, `failed` or `missing`. Never retry generation automatically. |

For a complete inventory, omit `after` on the first read. Keep `project_id` fixed and pass
each `nextAfter` as `after` until the response contains `nextAfter: null`. The next page
starts **after** that test ID. Check `draftCount` separately from `versions`. Report
unsupported tests and outstanding dependencies. A suggested route still needs verification.
Inventory reads never change a test or start traffic.

The hosted tool requests `?schedulePins=1&dependencyPins=1` on every API page and
appends `&after={testId}` after page one. These flags are internal to the tool.
Keep both digests with each test ID, even at zero counts. Require 64 lowercase
hexadecimal characters per digest. An older API returning only `scheduleDigest`
cannot support this review. Stop and restart with a compatible API.

Timing or approval edits change `scheduleDigest`. Ordinary recurring runs leave it
unchanged. Compare `dependencyDigest` for changes to binding rows, file metadata,
Vario relationships and EUX identities. Verify referenced resource contents separately.
A change to either digest invalidates export and staging revisions even if counts match.
Preview again before resuming. Neither digest grants approval.

## MiniPerf notes on shared tools

`get_test` adds concise `apmCriteria`. Read detailed `failureCriteria` before editing. `get_run_status` `criteria` includes per-rule status (`pending`, `ok`, `breached`, `skipped`, `no-data`, `unknown`), and required APM `no-data` fails without a measured breach. `unknown` means the runners gave no clear result for this rule. If the run failed, it may be the cause. Check the run log.

| Tool | Args | Returns |
| --- | --- | --- |
| `get_run_errors` | `{ run_id, sample_kind?, response_format? }` | Select `transaction` (default), `step` or `request`. Error rows grouped by signature + category (`http_5xx\|http_4xx\|network\|assertion\|other`); concise top 25 groups. No rows → adds `failure`. Then `get_run_error_bodies { signature }`. |
| `get_run_error_bodies` | `{ run_id, row_id?, sample_kind?, step_label?, from?, to?, runner?, label?, scenario?, error_key?, signature?, response_code?, category?, limit?, response_format? }` | Sampled error bodies + status codes. Lists default to root transactions. Keep `sample_kind` and the exact `step_label` on retries. Omit both with `row_id`. `signature`/`response_code` scope to one error group. No rows → `label`+`response_code`, then `label`+`category` (never `label` alone). Full body text only via `row_id`. |

For live changes, call `get_live_controls` first. Check `nativeSupport` for MiniPerf and use `preview_live_virtual_users` before changing the total. For one scenario, require its ID in the returned `scenarios` list and pass `scope: {type: "scenario", scenarioId: "scn-e84903e40b"}` with that ID on preview, resize, pause and resume. Never remove a rejected scope. Use `redrive_live_control` with the original revision and scope for incomplete delivery. See `platform-features.md`.

## Monitor sources on MaxoPerf

MiniPerf polls ten kinds of monitor source for failure criteria. Use the table to see where each reaches MaxoPerf. Managed workers pass no `--allow-monitor` grant, so a command, SSH, plugin or credential binding in a managed project is refused before the run starts.

| MiniPerf source | Managed run | MaxoPerf surface |
| --- | --- | --- |
| `datadog`, `dynatrace`, `new-relic` | Yes, through a workspace APM integration attached to the test. The worker never sees the key | Console test APM panel and workspace integrations. API `GET/PUT /v1/tests/{id}/apm` and `/v1/workspaces/{workspaceId}/apm-integrations`. MCP `list_apm_integrations`, `upsert_apm_integration`, `test_apm_integration`, `get_test_apm`, `set_test_apm`, `get_run_apm`. CLI `maxoperf miniperf monitor` |
| `prometheus`, `mimir`, `loki`, `elasticsearch`, `influxdb`, `graphite`, `server-agent`, `local` | Yes when the project carries no `*-env` credential binding. Evidence flows with the run | Criteria and verdicts through `get_run_status` `criteria`. No workspace integration to attach |
| `command`, `ssh`, plugin modules, any source with a credential binding | No. Refused at admission with the kind named | Run locally with `--allow-monitor` |

Engine plugins run only in local MiniPerf. Remove plugins from the journey or run it locally.

A managed run always uses one engine thread per runner. To add load, add runners.

Several `executor: http` executions in one API project run locally with `miniperf run --executor ENGINE` as concurrent groups. `plan --executor ENGINE` previews each group and the total users and requests first. A managed native API run takes one execution, so upload each group as its own test.

The vendor connectors read the same shared fixtures as MiniPerf's own adapters (`apm-parity.fixture.json`), so one query returns the same latest value per series in both.

## AI browser steps

A question in `if`, `switch`, `while` or `decide` without a mode is `auto`: preparation makes a fixed rule when the question names a JSON field and its value, a status number, or an exact text in quotes, and a live answer otherwise. A project registered with the CLI is frozen: there a question without a mode and without a lock entry stays live. Tell the user which questions stay live, because each one costs an AI call per visit. To get a rule, name the field and its value or quote the text, or compile with MiniPerf and upload the lock.

For browser and HTTP decisions, preview the revision and the maximum decision count. Review each origin and the masked evidence. Registration needs explicit permission for `--runtime-mode decide` and `--share-evidence`. Strict replay refuses live conditions before traffic. See [Runtime AI](platform-features.md#run-runtime-ai) for approval, reruns, receipts and revocation.

| Tool | Args | Returns |
| --- | --- | --- |
| `get_runtime_ai_authorization` | `{ test_id }` | Browser tests use platform authorization. AI conditions require separate approval. Check interactive `generation` or the registered grant in `controlAuthorization` or `authorization`. |
| `revoke_miniperf_runtime` (write, **destructive**) | `{ test_id, generation? }` | Confirm with the user first. Send the reviewed generation for interactive controls. Omit for permanent registered revocation. Verify `authorization: null`. |
