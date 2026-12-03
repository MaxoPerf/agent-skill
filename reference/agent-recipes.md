# Agent recipes — fleets, virtual services, tunnels and runs

These recipes are the agent-side mirror of the MaxoPerf IDE extension commands: an
MCP-capable agent uses the same fleet, virtual-service, tunnel and run lifecycle the VS Code
and JetBrains extensions expose. Every tool name here is a real MCP tool and is verified by
`scripts/mcp-agent-parity.test.mjs` against the server's tool registry — never invent or
rename one. Argument shapes live in `reference/mcp-tools.md`.

Tool names only use inline code. Arguments are plain words so the parity check can tell a
tool from a parameter.

## Recipe 1 — Browser fleet lifecycle

Use when the user wants raw parallel real-browser capacity they drive themselves (not a
MaxoPerf-orchestrated test run).

1. `list_browser_fleets` — find the workspace fleet; note its id and lifecycle state.
2. `get_browser_fleet` — confirm endpoints, regions and token state before starting.
3. `create_browser_fleet` — only when no fleet exists; choose a placement from
   `list_execution_locations` first and create idle with start false if the user is not ready.
4. `start_browser_fleet` — provision runners; `get_browser_fleet` until the fleet is running.
5. `stop_browser_fleet` — release runners but keep the fleet, endpoints and token so it can be
   started again.
6. `delete_browser_fleet` — permanent; only when the user explicitly asks. No recipe stops or
   deletes a fleet on its own.

## Recipe 2 — Virtual service dependencies

Use when the test target depends on a backend the user does not want to hit for real.

1. `list_execution_locations` — pick the private datacenter / region the service lands on.
2. `list_virtual_services` and `get_virtual_service` — reuse an existing mock if one matches.
3. `create_virtual_service` — define the dependency; install a vendor API replica from
   `list_virtual_service_catalog` when that is what the user needs.
4. `deploy_virtual_service` — the start action: deploy the service and poll
   `get_virtual_service` until its state is ready.
5. Point the test at the service endpoint (a test dependency binding or a literal URL).
6. `stop_virtual_service` — reversible stop. `delete_virtual_service` is permanent and only on
   an explicit user request.

## Recipe 3 — Tunnel-backed run

Use when the target runs locally or is not deployed yet.

1. `create_tunnel` — expose the local port; the client token is shown once, never print it.
2. `list_tunnels` and `get_tunnel` — confirm the tunnel is connected.
3. `list_tests` and `get_test` — pick or create the test; use the tunnel host as the target.
4. `start_run` — launch the run.
5. `get_run_status` — poll until the run reaches a terminal state.
6. `get_tunnel_stats` — check traffic before `stop_tunnel` disconnects the client.

## Recipe 4 — Run a test and triage failures

1. `list_tests` and `get_test` — confirm the test configuration before running.
2. `start_run` — launch; `get_run_status` until passed, failed or cancelled.
3. `get_run_summary` — verdict and breached criteria.
4. `get_run_errors`, then `get_run_error_bodies` — failure text grouped by signature.
5. `rerun_run` after a fix. `cancel_run` is destructive and only on an explicit request.

## Guardrails

- Stop, deploy and delete are always explicit calls the user asked for; no tool auto-stops a
  fleet, tunnel or virtual service.
- Never print a token or API key in output or in a recipe: tunnel client tokens, fleet tokens
  and the API key stay out of tool output.
