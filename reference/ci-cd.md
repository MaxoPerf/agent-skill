# CI/CD and GitHub Actions

Load this on demand when the user wants MaxoPerf tests to run from CI (GitHub Actions, GitLab, Jenkins,
any pipeline) or after a deploy (Vercel, Netlify, a generic webhook). Nothing here is needed for a normal
build, upload and run loop.

## Pick the path

| Goal | Use |
|------|-----|
| Tests live in the repo, run on push or pull request | GitHub Action `MaxoPerf/github-action@v1` |
| Same, other CI | `npx @maxoperf/cli push` or `npx @maxoperf/cli run` |
| Jenkins | the native plugin or shared library (below) |
| Run after a deploy lands (preview/staging URL) | a **deploy hook** (a URL that CI or Vercel/Netlify calls) |

## Test file v1 (`.maxoperf/tests/*.yml`)

One YAML file per test, committed with its script and data files. `push` syncs every file to MaxoPerf
(creating or updating the test); `run` pushes, then starts the runs, waits and gates on the failure
criteria. Start from an existing test: `export_test_as_code { test_id }` returns `{ filename, yaml, files }`
where each file has the repository path to commit it at. Secret values are never exported, only binding
names. VarioTests, builder tests, browser tests and tests with aliased or inline bindings are refused with
`422 EXPORT_UNSUPPORTED_TEST` and `details.reasons`: relay the reasons, do not hand-write around them. `export_resource { kind: "test", id }` exports the kinds it refuses (see "Resources as code" in `reference/platform-features.md`).

## GitHub Action

```yaml
- uses: MaxoPerf/github-action@v1
  with:
    api-key: ${{ secrets.MAXOPERF_API_KEY }}   # an mpak_ key
    account-id: ${{ vars.MAXOPERF_ACCOUNT_ID }}
    config-overrides: |
      TARGET_URL=https://shop-pr-${{ github.event.number }}.preview.example.com
```

Inputs: `command` (`run`|`push`), `tests` (glob), `project-id`, `config-overrides` (`KEY=VALUE` lines), `wait`,
`fail-on` (`criteria`|`never`), `timeout-minutes`, `pr-comment`. Outputs: `results`, `run-id`, `status`,
`report-url`, `passed`.

## Jenkins (native)

Install ONE of these; they define the same step names. Neither is in the Jenkins Update Center.

- Plugin: upload `maxoperf.hpi` from https://github.com/MaxoPerf/maxoperf-plugin/releases/tag/v1.0.0 (Manage Jenkins,
  Plugins, Advanced settings). Jenkins 2.555.3+. Global config under Manage Jenkins, System, MaxoPerf (JCasC
  `unclassified.maxoperf`: `credentialsId`, `accountId`, `projectId`, `workspaceId`, `apiBase`, `cliPackage`).
  Freestyle build step "MaxoPerf Load Test"; results panel on the build page.
- Library: global TRUSTED library `maxoperf` from https://github.com/MaxoPerf/jenkins-library.git, version `v1`;
  `@Library('maxoperf@v1') _`. `credentialsId` is required; account from `accountId` or `MAXOPERF_ACCOUNT_ID`.
  Pipeline only.

Steps: `maxoperfRun`, `maxoperfPush`, `maxoperfApply`, `maxoperfPlan`, `maxoperfExport`, `maxoperfValidate`.

```groovy
pipeline {
  agent any
  stages {
    stage('MaxoPerf load test') {
      steps {
        maxoperfRun(credentialsId: 'maxoperf-api-key', accountId: 'acn-0123456789',
                    projectId: 'prj-0123456789', paths: '.maxoperf/tests/checkout.yml')
      }
    }
  }
  post { always { junit allowEmptyResults: true, testResults: "maxoperf-reports/${env.BUILD_NUMBER}/*.xml" } }
}
```

Parameters follow the Action inputs in camelCase (`paths`, `testIds`, `tags`, `configOverrides` and `vars` as
`KEY=VALUE` lines, `wait`, `failOn`, `onFailure: 'failure'|'unstable'`, `timeoutMinutes`, `prComment` with
`githubCredentialsId`, `junitFile`, `cancelOnAbort`, `target`, `source`, `prune`, `dryRun`, `exitCode`, `apiBase`).
`tests` is not accepted: use `paths`. Steps return a map (`passed`, `results`, `runId`, `status`, `reportUrl`,
`output`, `message`).

Rules to tell the user:

- Agents need Node 20+, `npm`, npm registry access and direct API access (no HTTP proxy support).
- Never give fork pull requests the credentials.
- Anyone who can edit a job or its environment (`NODE_OPTIONS`, `PATH`, `npm_config_registry`) can run code with the
  credentials that job can use. Where job authors are not trusted, use folder-scoped credentials.
- Pass `projectId` unless the account has one project, or the test file (`project:`/`projectId:`), `targets.yml`, the
  global configuration or `MAXOPERF_PROJECT_ID` names it; otherwise: `project is required and ambiguous`.
- Abort cancels the started runs. Exceptions: the library on Windows agents does not cancel; a run being started when
  the process is killed is not cancelled.
- A step does not survive a controller restart (the MaxoPerf run continues).
- Windows and macOS agents are supported but not covered by automated tests.
- `junit` marks the build UNSTABLE when the report has failures, even with `failOn: 'never'`.

## CLI 1.7+

- `maxoperf run --junit <path>`: JUnit XML (one suite per test, one case per failure criterion plus `run verdict`).
- `maxoperf run --pr-comment`: one sticky GitHub pull request comment; token in `MAXOPERF_GITHUB_TOKEN`. GitHub Actions,
  or Jenkins on a github.com repository (or with `GITHUB_API_URL`). A failure to comment is only a warning.
- A waiting `run` cancels the runs it started on `SIGINT`, `SIGTERM` or when the `--abort-file <path>` file appears,
  and exits 3. `--no-cancel-on-abort` turns this off; `--no-wait` never cancels. The GitHub Action does the same unless
  `cancel-on-abort: false`.
- `maxoperf ci <params.json> --result <file> [--abort-file <path>]`: the entry point the Jenkins adapters use.
- The CLI retries HTTP 429 on every call; it retries 5xx and network errors on the run-start request and on run status
  polling, and on no other call.

## CircleCI and GitLab CI

Needs a CLI release that includes `ci --from-env`.

- `maxoperf ci --from-env --result maxoperf-result.json`: parameters from `MAXOPERF_INPUT_<KEY>` variables (keys named
  like the GitHub Action inputs, upper case with `_`, plus `JUNIT` and `ACCOUNT_ID`). Credentials are
  `MAXOPERF_API_KEY` and `MAXOPERF_ACCOUNT_ID`.
- `maxoperf ci --cancel maxoperf-result.json.runs` in a step that also runs after a failure or cancel: cancels the runs
  the first command left behind, and does nothing when there are none.
- `--pr-comment` also works on CircleCI (GitHub pull requests, `MAXOPERF_GITHUB_TOKEN`) and on GitLab merge request
  pipelines (`MAXOPERF_GITLAB_TOKEN`, scope `api`).

## Per-run config overrides

`start_run { test_id, config_overrides: { KEY: "value" } }` (and `POST /v1/runs` `configOverrides`) sets
config values for that one run only, overriding the workspace Config values of the same name. Rejected:
a key that collides with a secret (`CONFIG_OVERRIDE_SECRET_COLLISION`), a reserved key, and engines that do
not support overrides (`CONFIG_OVERRIDES_UNSUPPORTED`).

## Deploy hooks

A deploy hook is a secret URL `https://app.maxoperf.com/v1/hooks/deploy/mpdh_...` that starts one run per
test carrying the hook's tag. The deploy URL is passed as a config override (the hook's `urlConfigKey`).
Optional signature check (a workspace secret) for GitHub, Vercel, Netlify or the generic
`X-Maxoperf-Signature: sha256=<hex>`.

**Console only.** Hooks are created, rotated and edited in the console (Workspace settings, Deploy hooks)
because the URL is a capability and is shown once. You can only `list_deploy_hooks { workspace_id }`
(no URL returned) and `delete_deploy_hook { workspace_id, hook_id }` (destructive: confirm first;
every CI job calling it then fails). `call_platform_api` refuses hook create, rotate and update. Tell the
user to create the hook in the console and paste the URL into their CI secret store; never ask them to
paste the URL into the chat.

## Run provenance and filtering

Runs started by CI carry `ciContext` (provider, repository, branch, sha, PR number, run URL).
`get_run_status` returns it; `list_runs { branch }` filters to one git branch.

## Idempotency

`POST /v1/runs` enforces `Idempotency-Key` for 24 hours: the same key replays the first response
(`200`, `Idempotent-Replayed: true`) and starts nothing new. CI clients send a per-attempt key. The MCP
`start_run` dedupes a double-fire within the same minute only; a later start is a new run.
