# Browser tests — every supported shape, and the traps

All browser tests (every engine, including `k6/browser`) need the plan's **Browser testing** entitlement at
save and at every run start: 403 `BROWSER_TESTING_NOT_ENTITLED`.

Grounded in TASK-1218's live browser matrix (`e2e/browser-matrix/`, 7 forms × chrome/edge/firefox
× happy/fail = 42 cells). Every claim here was confirmed on a real run against a real browser,
not inferred from source. Where something is NOT supported, that is stated plainly.

## The forms, and when to use each

| Form | What the user uploads | Pick it when |
| --- | --- | --- |
| **Playwright spec** | `.ts`/`.js` importing `@playwright/test`, with `test(...)` blocks | New browser test, no existing asset. **Default.** |
| **Playwright library script** | `.ts`/`.js` importing `playwright`, driving `chromium.launch()` itself | The user already has a plain Playwright automation script |
| **Playwright IIFE script** | Library script whose work is inside `(async () => { … })()` | Same as above — extremely common real-world shape |
| **Selenium test script** | `.py` with a `def test_*()` function | The user has a Selenium script already written as a test |
| **Selenium bare script** | `.py` with top-level code or `if __name__ == '__main__':` | The user has an ordinary Selenium automation script |
| **Interactive (scriptless)** | No file at all — `authoringMode: 'interactive'` + `browserSteps` | The user has no code and wants to describe a journey |
| **MiniPerf YAML** | `entrypoint.yaml` referencing a script | Multiple scenarios/executions in one test |

For the syntax of MiniPerf steps (`click`, `pauseFor`, `scriptEval` and more) call get_agent_skill `miniperf-steps`.

**All of these are supported. Upload the user's script as-is** — never ask them to rewrite it into
a different shape. The platform detects the shape from content and wraps it when needed:

- A Playwright **library** script is wrapped in a generated one-test spec so `playwright test` can
  run it (a library script declares no tests; unwrapped it fails with `No tests found`).
- A Selenium **bare** script is wrapped in a generated `test_maxoperf_entry.py` using
  `runpy.run_path(..., run_name='__main__')` — the `run_name` is what makes an
  `if __name__ == '__main__':` guard actually fire (unwrapped: `Nothing to test`).

## k6/browser

A k6 script importing `k6/browser` is a browser test. It needs `loadOwner: script` and
`browserVirtualUsers` of at least 1 (see platform-features "k6 scripts"). Chrome only. The scenario name is
the transaction name. Video, step timeline, HAR and console are captured for at most the first 64 browser
VUs on each runner (noted in the run log). Typed values (`fill`, `type`) are not shown in step names. A
`.tar` archive entrypoint has no step timeline.

## Playwright: which file runs, and the user's own config

- **The uploaded script runs, whatever it is named.** `checkout.js`, `flow.ts` and `a.spec.ts` all
  work — the platform generates the `playwright.config.ts` that points at exactly that file, for a
  bare upload AND for a MiniPerf YAML `executor: playwright` scenario `script:`. Never rename a file
  to `*.spec.ts` to "make it run".
- **Keep the user's `playwright.config.*` — upload it as an asset, never as the entrypoint**
  (a config as entrypoint fails validation with `playwright_config_as_entrypoint`). It is wrapped,
  not replaced: their `use` (baseURL, viewport, timeouts…), `timeout`, `expect`, `retries` and
  reporters (except html/json) apply; the platform forces `testDir`/`testMatch`/`testIgnore` (only the
  entrypoint runs) and the browser `channel`/launch args. A CommonJS `.js` config next to an ESM
  script is handled for you.
- **Config `projects` → the test's browsers**: chromium / Desktop Chrome → `chrome`, msedge /
  Desktop Edge → `edge`, firefox → `firefox`. **webkit, mobile devices and other channels are not
  supported** (warning
  `playwright_project_unsupported`; it will not run). The synced set shows on `get_test` as
  `browsers` with `browsersSource: "playwright_config"`; a user edit (`browsersSource: "user"`)
  wins over a later re-upload of the same config set.
- **Validation is static and catches "no tests" before a run**: `playwright_no_runnable_tests`
  (no `test(...)`/`describe(...)` and no library launch), `playwright_script_not_found` (the YAML
  scenario's `script` was not uploaded), `playwright_script_not_supported` (not `.js/.ts/.mjs/
  .cjs/.mts/.cts`). Warnings never block a run but explain one — read `validation.warnings` on
  `get_test` and relay them.
- **`waitUntil: 'networkidle'` / `waitForLoadState('networkidle')`** (warning `playwright_networkidle`, with file + line) may never
  settle on pages with analytics, chat widgets or bot protection → navigation timeouts. Suggest
  `waitUntil: 'load'` plus a locator wait (`await expect(page.getByRole(...)).toBeVisible()`).
- **Runner size follows browsers per runner** on managed clouds: ≤3 → `s`, ≤6 → `m`, more → `l`
  (the larger of that and the configured size). Each browser is a real process; overloaded runners
  now fail as `runner_overloaded` — suggest fewer browsers (VUs) per runner or a larger size.

## Browser selection

`browsers` on the test is an ordered list of `chrome` | `edge` | `firefox` (`browser` is always
`browsers[0]`, kept for old clients). All three are live-validated across every scripted form.

- **`chrome` means real vendor Google Chrome**, not Chromium. A script calling `chromium.launch()`
  gets vendor Chrome automatically (the runner injects `channel: 'chrome'`); `edge` maps to
  `channel: 'msedge'`. Firefox is a separate engine, not a channel.
- For a **Selenium** script the browser the script itself constructs wins (`webdriver.Chrome()` vs
  `webdriver.Firefox()`); the platform pins the matching driver binary but cannot launch a
  different browser than the code asks for. Say so if the user's `browser` selection and their
  script disagree.
- **Multi-browser in ONE run**: set `browsers: ['chrome','firefox']` (`create_test`, or
  `PATCH /v1/tests/:id` `{"browsers": [...]}` via `call_platform_api` — send a JSON array, never a
  string). Virtual users are split evenly (any remainder goes to the first browsers, in order), each browser gets its
  own runner group, and VU-hours stay the same. Errors: `BROWSERS_MISMATCH` (`browser` ≠
  `browsers[0]`), `BROWSERS_EXCEED_VUS` (each browser needs ≥1 VU), `BROWSER_NOT_STEERABLE` on save
  (`PATCH` once the script is uploaded) and at run start (a Selenium test that picks its own
  browser — a bare script, or a MiniPerf YAML scenario with a `script:` or its own
  `browser`/`capabilities` — also a `browser_not_steerable` validation warning; select one browser,
  or rebuild the flow as a MiniPerf `requests:` scenario or in the scriptless browser builder).
  **Check `browsersSteerable` on `get_test` before sending more than one browser** — `false`
  means `browsers` takes a single entry.
- Chromium-family launches without a `channel` (`chromium.launch()`, `launchPersistentContext`,
  `launchServer`) run on vendor Chrome (Edge on an `edge` run); Playwright's bundled Chromium is
  not installed on runners.

## Why a browser run failed — read it, don't guess

`get_run_status` on a `failed`/`cancelled` run returns `failure { cause, title, summary, detail }`
and `runnerFailures[]` (`runnerId`, `browser`, `cause`, `summary`, `detail`); `get_run_errors`
attaches the same when the run has no error rows. `detail` is the engine's own error text
(redacted, ≤1024 chars) — quote it. Named causes: `playwright_no_tests_found`, `script_load_error`,
`script_dependency_missing`, `browser_launch_failed`, `browser_navigation_timeout`,
`target_unreachable`, `script_error_all_iterations`, `engine_no_results`, `engine_config_error`,
`runner_overloaded` (fewer browsers per runner / larger size). They cover Selenium too. A browser run where no iteration passed is `failed` with one of these causes even if the engine exited 0 (a Playwright run cut by its duration whose finished tests all failed also ends `failed`; one cut while a test is still running writes no result and still ends `passed`). Correlate
further only when the cause is generic.

Playwright captures every failing response (status ≥400, or a `requestfailed` network error) and
Selenium only while recording (Chrome: full body; Edge/Firefox: metadata only, samples written at
session end) — read them with `get_run_error_bodies { signature }`.

## What a healthy browser run produces

Assert these when validating; a run missing any of them is not healthy even if it says `passed`:

| Signal | Notes |
| --- | --- |
| **samples** | KPI rows. Zero samples means nothing was measured, regardless of verdict. |
| **video** | Live HLS. Requires a *headful* browser — see traps. |
| **browser registered** | A `browserId` must resolve, and its name must match the selected browser. Video with no browser behind it means no per-browser views. |
| **steps** | REAL steps. `Before Hooks`/`After Hooks` alone is an empty Steps view. |
| **HAR** | In-browser requests, with usable labels. |
| **console** | Only present if the page actually logs — absence is not automatically a bug. |
| **transactions** | Transaction labels back the Transactions view and every label filter. |

## Traps — each of these shipped as a real bug

**`headless: true` is overridden when the run records.** Video is an ffmpeg grab of the Xvfb
framebuffer, so a headless browser paints nothing → no video → no browser registers → the
per-browser Steps/HAR/console/transaction views are all empty. Do not "fix" a user's script by
removing `headless: true`; the runner handles it.

**An un-awaited top-level IIFE.** `(async () => { … })();` is not awaited by the module, so a naive
wrapper's `await import(...)` resolves the instant the IIFE *starts* and the browser is torn down
mid-journey. The platform waits for the script's browsers to close. Do not tell the user to
restructure their script.

**Top-level `await` needs ESM.** A library script using `const b = await chromium.launch()` at
module scope only parses as a module; the generated bundle ships `package.json {"type":"module"}`.
A CommonJS `.js` using `require()` should be named `.cjs`.

**A bare `webdriver.Chrome()` needs container flags.** The runner injects `--no-sandbox` and
`--disable-dev-shm-usage` itself. User scripts do not need them; harmless if present.

**Never spell out the word `apiritif` inside a Selenium `.py`** — not even in a comment. Engine
classification content-sniffs the whole file for it and will silently reclassify the test.

**A criterion's `label` is a scope filter, not a display name.** Use `''` to match all labels; a
human-readable label matches zero KPI rows and the criterion can never breach.

**`apiritif` is not browser-capable.** Its executor never translates the `actions:` DSL into
browser-driving code, and the API rejects `browser` for that engine. Use `selenium` for a
steps-DSL browser test.

**`.side` (Selenium IDE) and TypeScript *Selenium* scripts do not run.** the engine rejects `.side`
outright and routes `.ts` to Playwright's runner. Tell the user to export a Selenium **Python**
script, or use the interactive builder. Do not promise these.

## Failure criteria for browser tests

- Plan tiers are **per engine class**: browser engines get a single-digit VUs-per-runner ceiling
  (typically 3–10), protocol engines hundreds to thousands. Enforcement follows the **detected**
  engine, so a browser test always gets the browser tier.
- A criterion evaluated server-side (`evaluator: global-backend`) is ignored under
  `verdictMode: 'per_runner'`. If the test carries only backend-evaluated criteria, its settings
  must use `either`/`combined`, or the gates are inert — the run reports `passed` at 100% error
  rate. Tests created through the API get this right by default.
- Evaluate cumulatively rather than on a narrow rolling window, or a sparse browser journey never
  trips the criterion.
- A failure buried at the end of one long transaction cannot be observed until that transaction
  closes. Prefer several short transactions over one long one.

## Interactive (scriptless) browser tests

`authoringMode: 'interactive'` + `interactiveKind: 'browser'` + `browserSteps`. No file upload.
Use it when the user has no code. It produces the same live signals as a scripted run.

An empty model (no scenario, transaction or step) saves, so a draft can be built incrementally, but it cannot run: only the FIRST scenario runs, and `POST /v1/runs` (and `start_run`, `rerun_run`, schedules) answers `409 RUN_START_BLOCKED` with `startBlockedReason.reason` `browser_test_no_steps` until that scenario has a step. The test detail reports `validation.status` `fail` with reason code `BROWSER_TEST_NO_STEPS`.

**Page-contains assertion** (no locator; works in every browser-test authoring path):

```jsonc
{ "action": "assertPageContains", "text": "Order Confirmed", "match": "contains", "ignoreCase": false, "negate": false }
{ "action": "assertPageContains", "text": "Order #\\d+", "match": "regex", "ignoreCase": true }
{ "action": "assertPageContains", "text": "Fatal error", "match": "contains", "negate": true }   // fails when the text IS present
```

It tests the visible text (`innerText`) of the CURRENT frame at run time (after `switchFrame`; the TOP
frame at compile time; child-frame text is never merged). `contains` collapses whitespace; `regex` sees
the raw text (use `[\s\S]` to span lines). Max 500 characters; invalid patterns are rejected at save, and
a pattern that hangs the page can still stall a run, so keep patterns simple. A miss FAILS the step after
waiting up to ~5 s for the text to appear; use an explicit `waitFor`/`pauseFor` for longer waits.

### Browser variables and compatibility

Use Remember steps for text, value, title, attribute, URL, cookie or storage, and Store string or Store JavaScript for a string or expression; missing sources fail. Set cookie writes on the current domain. Use `@name` in supported values and AI lines, `${name}` in values and locators, and `vars.name` or `vars['name']` in builder scripts. Unknown words and emails stay literal, `@@name` escapes a reference, and `@compiled`/`@runtime` are directives. Existing literal `@word` now resolves when it matches a known variable or data column. After removing `${name}` references, remaining braces prevent `@name` expansion and cause a warning; `${base}/orders/@id` expands. Page-contains resolves a known `@name`, but leaves `${name}` literal. That existing check now requires the new runner image.

There are at most 50 variables. Reset with a step, an AI instruction, `vars.reset('name')` or `vars.reset()` to restore the initialized value or unset it. `vars.reset` is always the function; those reserved names still save with a warning. A missing value fails `Variable @name is not set` (old compatible images retain their native unset error). `variablesLifetime` defaults to `iteration` (Start clean each iteration); `virtualUser` keeps values for that virtual user, never across users. A start value may read other variables, in any order; a circle fails the run with `Variable cycle at name`.

`vars` values are strings and only literal names are supported; computed access warns and is unsupported. Scripts declaring their own `vars` are untouched; use `window.vars` for a page global. An existing `vars.x` page-global read now requires the new image. Uploaded scripts get no helper. Runtime AI runs containing Run script steps fail `RUNTIME_AI_BUNDLE_UNTRUSTED`. Stored Runtime instructions with `@knownName` fill that value and require `runtime-ai/v2`. Only non-sensitive values fill Runtime instructions.

Secrets, captured cookies or storage, scripts reading cookie or storage and derived values are sensitive. A secret typed into a page or URL and captured back via text, value or URL is not recognized as sensitive. Masking includes raw, whitespace-collapsed, URL-encoded, form-encoded and base64 forms, but excludes values shorter than four characters. Video and screenshots can still reveal values; output and live HAR before first capture and base64 response bodies are not masked; capability-free Runtime plans carry no sensitive list. Compile uses a sensitive variable only when named in the line, never in an address. Your Chrome 1.3.0 confines captured cookie or storage values and derivatives to the capture host, including navigation destinations and replay scripts. Use cloud compile to set a cookie from a secret. Script steps and `vars` are unavailable during Your Chrome compile; replay runs scripts with consent.

Update pinned runner images and the CLI for these steps. Managed AWS and private datacenter support the capability; managed GCP and Azure refuse runs that need it. `BROWSER_VARIABLES_RUNNER_UNSUPPORTED` and `RUNTIME_AI_RUNNER_UNSUPPORTED` indicate missing capability. A 503 `RUNNER_CAPABILITY_CHECK_UNAVAILABLE` means the image check failed; retry, rather than treating it as unsupported. A 409 `RUNNER_IMAGE_LOADING` means the private location is still loading the runner image; retry after a few seconds. `RUNNER_IMAGE_LOAD_FAILED` means it cannot load the image; the log of the location's agent has the reason. Retry once, then repair the location or use another one.

Hidden, disabled, covered or stale elements retry for 10 seconds from first attempt. Missing elements retain the implicit wait (30 seconds unless configured) without another retry. `waitFor` retains its timeout; wait until clickable waits for coverage to clear until timeout and passes as before if only coverage remains. Compile waits at least 10 seconds or the test timeout. If only readiness remains false after 10 seconds and the browser reports no error, the action proceeds as before; covered clicks still fail natively in load runs and cloud compile. Old images retain their behavior and hand-written MiniPerf YAML is unaffected.

## Reuse steps: flows and the page map

Interactive AI-step tests can share steps. In plain-English lines:

- `Use login` runs the saved flow `login`; `Use login with USER=bob` sets its parameters (`PASSWORD=secret:shop-password` passes a workspace secret). A flow cannot contain `If`/`Repeat` blocks or runtime-AI lines, and flows nest at most 5 levels.
- A line that starts with Use calls a saved flow when it gives the flow's exact name, or a name with NAME=value. Any other line is a normal instruction. `Use JavaScript to …` is not a flow call.
- **Choose how a flow compiles** with its `compileMode` (`update_flow` `compile_mode`, flow file `compileMode`; default `compiled`; `get_flow` / `list_flows` return it, plus `uses`, the flows it uses): `compiled` = "Fully compiled" (the stored steps run, as before), `onrun` = "Compiled at start" (the flow's source lines are compiled again at the start of each run, so a changed page is followed without a new flow version), `runtime` = "Runtime AI" (an AI provider decides each step during the run; it makes AI decisions that count toward the run's 30-decision budget). One `Use` line overrides the flow with `@compiled`, `@onrun` or `@runtime` before it, e.g. `3: @onrun Use login with USER=bob` (`@onrun` is valid only on `Use` lines). Changing the mode saves a new flow version with the same steps. To recompile a `Use` line, call the compile tool with `recompile_line_id` (it AI-compiles the flow's source lines inside that test; no flow version; not applicable to a `@runtime` line). As-code: `compileMode: runtime` in the `flow` file (omit for `compiled`); a test source line may carry `executionMode: onrun` on a `Use` line only.
- Save lines as a flow with `save_flow_from_test` (`replace_lines` swaps them for one `Use` line). Fix a flow with the same tool and `flow_id` + `base_version` + `edit_line_id` (the open "Edit flow" block). A test keeps its pinned flow version: a newer one shows as "Update available" until `update_tests_to_latest`.
- The page map names every page and element the compiler saw. Do not edit a locator test by test: `get_page_map`, then `update_page_map_element` with the new `locators`, then `update_tests_to_latest` for the tests that use it (`get_page_map` shows `behind`). `merge_into` joins duplicates on one page.
- **Directive library:** saved, named guidance texts a test copies into its test directive (a Test setting that guides every line) or a line's guidance; `list_directives` / `get_directive` / `create_directive` / `update_directive` / `delete_directive`, CLI `maxoperf apply -f directive.yml` (`kind: directive`). Copying is one-way: a later edit of the entry does not change tests. Tools and errors: `reference/platform-features.md` "Directive library (AI steps)".
- Updates are new active test versions; roll back with `activate_browser_step_version`. Console wording is "Update"; REST/CLI/MCP say `bump`.
- CLI: `maxoperf get flow`, `maxoperf apply -f flow.yaml`, `maxoperf bump test <id> [--flows a,b] [--page-map]`, `maxoperf bump flow <name> --tests a,b`, `maxoperf delete flow <name> --yes [--force]`. The page map has no CLI kind.

## Dependency references (interactive `urlBase` / `go` / `openWindow`)

A `go` step's `url` and an `openWindow` step's `target` (also the interactive HTTP builder's
`urlBase` — see `reference/platform-features.md`'s "Test data in scripts" for the analogous CSV
path) can carry a **live dependency reference** instead of a literal string, so the target tracks a
tunnel or virtual service instead of a URL frozen at build time:

```jsonc
{ "kind": "dependency", "dependencyKind": "virtual_service" /* or "tunnel" */, "entityId": "vs-0123456789", "envVarName": "PETSTORE" }
```

It renders to `${MAXOPERF_RUNTIME__MAXOPERF_VS_PETSTORE_URL}` (tunnel: `MAXOPERF_TUNNEL_<name>_URL`)
at run time — the same runtime-secrets placeholder form secret references already use, so no runner
change is needed. To reach a path under it, add `"path": "/checkout"` to the browser step value
(appended after the URL); in the HTTP builder the request's own `url` is appended to `urlBase`.
Valid ONLY on `go.url` / `openWindow.target` (and the HTTP builder's `urlBase`) —
any other step/field rejects it. Use a **tunnel** when the target is running locally or not yet
deployed, a **virtual service** when it's a mock standing in for a flaky/costly real dependency (see
`reference/platform-features.md`'s decision table) — build the reference with `bind_test_dependency`
first (Dependencies, `reference/mcp-tools.md`) so the binding exists, then reference its
`entity_id`/`env_var_name` here; saving the test auto-creates/reconciles an `origin: 'inline'`
binding for you either way, but the console's own picker always binds first.

## Validating a browser test you just built

Run it, then confirm samples + video + a correctly-named browser + real steps + HAR + transactions.
If steps show only hooks, or video exists with no browser behind it, the run is not healthy — say
so rather than reporting success.
