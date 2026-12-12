# CDAS: Getting Started

CDAS (Codebase Deep Analysis System) is a local MCP server for reviewing software projects. It inventories a codebase, explains its build and test setup, and produces evidence-based review reports. Where supported, it can run approved builds and tests in an isolated container.

## What you need

- Git
- Node.js 24 LTS and npm
- Windows x64 or Linux x64 (Windows Subsystem for Linux - run Linux on Windows without an OS Manager - note it will need space for a virtual disk)
- Docker with a working Linux container engine for sandboxed builds and tests
- An MCP-compatible AI client running on the same machine or environment as CDAS

Docker is optional for source review and environment planning. CDAS can report when an operation could not run.

## Install

Clone or download the [CDAS repository](https://github.com/l-shapira/CDAS), then open an AI cli terminal in the folder containing the root `package.json`.

Choose a writable data folder outside any project you plan to review. CDAS stores its cache, reports, logs, and workspaces there.

### Windows PowerShell Example

```powershell
Set-Location 'E:/apps/cdas'
New-Item -ItemType Directory -Force 'E:/cdas-data' | Out-Null
$env:CDAS_TEMP_DIR = 'E:/cdas-data'
npm.cmd ci
npm.cmd run typecheck
```

### Linux or WSL

```sh
cd /home/you/apps/cdas
mkdir -p /home/you/cdas-data
export CDAS_TEMP_DIR=/home/you/cdas-data
npm ci
npm run typecheck
```

The MCP server entry point is `packages/mcp/dist/main.js`. The client configuration should launch it with Node.js and set `CDAS_TEMP_DIR` to the data folder. See the repository’s [user guide](https://github.com/l-shapira/CDAS/blob/main/user_guide.md) for configuration examples for Codex, Claude, Gemini, VS Code, Copilot, and other clients.

## First connection

Start a new session in your MCP client and ask it to call:

```text
cdas_get_status with interactive_setup: true
```

Complete any setup form shown. Keep CDAS’s data folder outside the repositories you review. If the client cannot show a form, configure the missing values through `cdas_get_status` using its `set` argument.

## Run a first review

Start with source-only review. Give the client an absolute path to a project that CDAS can access. For example:

```text
Run CDAS Stage 0 and inventory for E:/projects/example. Show me the report path and any checks that could not run.
```

Review the report’s status and limitations. A check marked blocked or not performed has not passed. Builds and tests are separate operations; CDAS asks for authorization according to its configured approval policy. Downloads and build/test approval are separate settings.

## MCP command reference

CDAS exposes these tools to the connected MCP client. You can ask the assistant to use a tool by name or describe the task in plain language.

| Command | Purpose |
| --- | --- |
| `cdas_get_status` | Shows server status and settings; can prompt for or save setup. |
| `cdas_stage0_preflight` | Reads project configuration and reports declared languages and build details. |
| `cdas_inventory` | Inventories languages, projects, endpoints, and build metadata. |
| `cdas_toolchain` | Inspects and manages CDAS toolchain images and component versions. |
| `cdas_environment_plan` | Previews detected build or test environments and requirements. |
| `cdas_analyze_python` | Analyzes Python syntax, risky calls, imports, and return forwarding. |
| `cdas_get_context` | Gathers changed files, symbols, callers, tests, policies, and known gaps. |
| `cdas_build` | Runs a project build in an isolated container after authorization. |
| `cdas_test` | Runs project tests in an isolated container after authorization. |
| `cdas_trace_dataflow` | Traces data to sensitive operations in supported JavaScript and TypeScript. |
| `cdas_get_attack_graph` | Builds an attack graph of entry points, data flow, checks, and side effects. |
| `cdas_challenge_plan` | Checks a structured plan against requirements and evidence. |
| `cdas_sandbox_status` | Inspects the project’s sandbox declaration and Docker containment status. |
| `cdas_record_inception_snapshot` | Records a project baseline for later comparison. |
| `cdas_submission_report` | Reports on a proposed submission and returns an acknowledgement identifier. |
| `cdas_acknowledge_submission` | Acknowledges a submission using its identifier and report digest. |
| `cdas_mutate_request` | Generates controlled adversarial test cases from a declared contract. |
| `cdas_replay_request` | Replays selected adversarial cases against recorded baselines. |
| `cdas_test_contract` | Checks behavior against a declared contract. |
| `cdas_run_adversarial` | Runs applicable adversarial security checks. |
| `cdas_test_authorization` | Tests authorization boundaries and access-control behavior. |
| `cdas_test_workflow` | Tests workflow and state-transition behavior. |
| `cdas_test_concurrency` | Tests concurrency behavior and race conditions. |
| `cdas_endpoint_coverage` | Assesses coverage of discovered application endpoints. |
| `cdas_test_webhooks` | Tests webhook handling and security behavior. |
| `cdas_test_transport` | Checks transport security configuration and behavior. |
| `cdas_test_buffer` | Checks supported C++ code for buffer-boundary risks. |
| `cdas_test_crash` | Runs crash-focused checks against declared behavior and baselines. |
| `cdas_test_offline_license` | Verifies offline license tokens against trusted project keys. |
| `cdas_validate_finding` | Validates a finding against its hypothesis, source revision, and scope. |
| `cdas_run_poc` | Runs a declared proof of concept in a contained sandbox and records evidence. |
| `cdas_chain_findings` | Checks whether findings form a bounded and authorized chain. |
| `cdas_evaluate_design` | Evaluates architecture constraints, complexity, failure paths, and design fitness. |
| `cdas_supply_chain_review` | Reviews dependencies and supply-chain risks using available approved scanners. |
| `cdas_request_human_decision` | Starts the formal human decision process for production release authorization. |
| `cdas_submit_human_decision` | Records a signed human release decision. |
| `cdas_verify_release_authorization` | Verifies a release authorization receipt. |
| `cdas_get_decision_receipt` | Retrieves an immutable decision receipt by identifier. |
| `cdas_revoke_decision` | Records an emergency revocation of a decision receipt. |
| `cdas_view_reports` | Reads CDAS reports and can launch the report viewer. |

## Reports and data

CDAS writes generated data beneath the configured external data folder. Use `cdas_view_reports` to inspect reports. Run logs can be turned off in setup; when enabled, they contain activity and reason information, not source file contents or credentials.

## Troubleshooting

- **The client cannot find Node.js:** configure the full path to the Node executable. Desktop clients may have a different `PATH` from your terminal.
- **The client cannot find `packages/mcp/dist/main.js`:** run `npm ci` and `npm run typecheck` from the CDAS checkout with `CDAS_TEMP_DIR` set.
- **No MCP tools appear:** check the client’s MCP server configuration and permissions, then restart the client session.
- **Docker checks are blocked:** run `docker info` on the same host or environment as the MCP client, start Docker, and retry the requested operation.
- **A project path is missing:** provide an absolute path visible to the server process. Under WSL, use a Linux path.
- **A build or test is waiting for approval:** review the exact requested action and any dependency downloads in the client before responding.

## Feedback

Please report reproducible bugs and suggestions through [GitHub Issues](https://github.com/l-shapira/CDAS/issues). Include your operating system, CDAS version or commit, the tool you called, and the relevant report excerpt. Remove secrets and private source code before sharing logs or reports.
