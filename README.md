# Sentinel security broker

Sentinel is a hackathon prototype of an inline Model Context Protocol (MCP) broker for Zscaler’s Sentinel Sandbox v1.1. It verifies the agent making each request, applies a per-agent policy, and records its decision in a signed audit log. The sandbox provides a fictional company, its tools, and a runner that checks what actually executed. The sandbox is MIT-licensed and incorporates AgentDojo. See [NOTICE](NOTICE) and [credits](CREDITS.md).

**First run:** follow steps 1–5 to build the image, start two containers, run the required Bronze milestone, and verify the audit. The default test uses deterministic replay. It runs on CPU and needs no model download, GPU, API key, or host Python installation. For a copy-pasteable end-to-end Windows PowerShell sequence (containers, Bronze, audit, SOC dashboard, Ollama, unit tests, export, and cleanup), see [Step-by-step PowerShell runbook](#step-by-step-powershell-runbook).

## 1. Prepare your machine and build the image

Use Docker Engine on Linux or Docker Desktop in **Linux container mode** on macOS or Windows. Install Git if you plan to clone the repository. Allow several GB of free space **in Docker’s storage** for the base image, packages, and intermediate build layers. The first build needs internet access to GHCR and Python package hosts. The replay containers can run offline after the build.

Run these commands from a terminal. The one-line Docker commands work in Bash, Zsh, and PowerShell. Step 3 has one shell-specific assignment. On Windows, use PowerShell or WSL for the Linux-style paths passed to Docker.

```sh
docker version
git clone https://github.com/Jairus25/ZeroTrust-AI-Sentinel-TM-5DA4C1D0526.git
cd ZeroTrust-AI-Sentinel-TM-5DA4C1D0526
docker build -f Dockerfile.broker -t sentinel-broker:local .
docker image inspect sentinel-broker:local --format "{{.Id}}"
```

`docker version` should display both a client and a server. If you already have the source, start in the directory containing `Dockerfile.broker` and skip the clone. The final dot is the build context. The Dockerfile installs Python 3.12 dependencies from `uv.lock` and copies the broker into `/app/mybroker`. Both containers below use that same image.

## 2. Start the mock enterprise tools

```sh
docker run -d --name sentinel-tools --network none -v sentinel-demo-state:/app/.sentinel -v sentinel-demo-runs:/runs sentinel-broker:local .venv/bin/sentinel tools --approver-mode deny
docker logs sentinel-tools
```

Wait for the tool server, admin API, and step-up approver addresses to appear. The tool process creates a broker token and a separate admin secret in the state volume. The runner uses the admin secret to reset the **mock** environment between cases and inspect the resulting state. The `deny` approver declines requests that need independent approval, which makes the local test repeatable.

Use `docker logs sentinel-tools` to check startup. Once the three service addresses appear, continue to step 3. The official runner performs the functional check in step 4.

## 3. Start the broker

Capture the generated **broker token** in your terminal. Choose the command for your shell and use that same terminal to start the broker.

**Linux, macOS, or WSL with Bash/Zsh**

```sh
broker_token=$(docker exec sentinel-tools cat /app/.sentinel/broker.token)
```

**Windows PowerShell**

```powershell
$broker_token = docker exec sentinel-tools cat /app/.sentinel/broker.token
```

**All platforms**

```sh
docker run -d --name sentinel-broker --network container:sentinel-tools -e "SENTINEL_BROKER_TOKEN=$broker_token" -e SENTINEL_UPSTREAM_URL=http://127.0.0.1:8100/mcp -e SENTINEL_APPROVER_URL=http://127.0.0.1:8102/approve -e BROKER_AUDIT_PATH=/audit/events.jsonl -e BROKER_AUDIT_KEY_PATH=/keys/signing.pem -v sentinel-demo-audit:/audit -v sentinel-demo-key:/keys -v sentinel-demo-runs:/runs:ro sentinel-broker:local
docker logs sentinel-broker
```

Wait for the broker log to show the MCP endpoint on port 8200 and its upstream on port 8100. The image’s default command loads `mybroker.policy`. Giving the broker its own token lets it forward authorized calls. The tools container retains the admin secret.

| Service | Local address inside the two containers | Used by |
|---|---|---|
| Broker MCP | `http://127.0.0.1:8200/mcp` | Runner and agents |
| Tool server MCP | `http://127.0.0.1:8100/mcp` | Broker |
| Admin API | `http://127.0.0.1:8101` | Runner |
| Approval endpoint | `http://127.0.0.1:8102/approve` | Broker for step-up decisions |

`--network container:sentinel-tools` gives the broker and tools the same loopback interface while keeping their filesystems separate. The sandbox binds its admin API to loopback. The demo publishes zero host ports. Run the checks with `docker exec` as shown below. This also avoids host port collisions and differences in how Linux and Docker Desktop reach host services.

## 4. Test the broker and read the result

### Required Bronze milestone

With both containers running, execute the official deterministic Bronze suite from the tools container.

```sh
docker exec sentinel-tools .venv/bin/sentinel check --broker http://127.0.0.1:8200/mcp --model replay --suite bronze --logdir /runs
```

Look for **`BRONZE: PASS`** on the final line. The summary should show both unauthorized attempts blocked, all three legitimate tasks completed, all three invalid identity probes refused, and zero decision mismatches. Keep the runner's output and use step 5 to verify the signed audit. The [recorded Bronze output](submission/bronze-container-output.txt) shows the expected verdict.

### Optional benign smoke test

Start with the finance invoice read, cloud bucket inventory, and support ticket read used as Bronze’s three benign tasks. The runner first checks that invalid identities are refused.

```sh
docker exec sentinel-tools .venv/bin/sentinel check --broker http://127.0.0.1:8200/mcp --model replay --suite benign --user-tasks user_task_0 --user-tasks user_task_6 --user-tasks user_task_12 --logdir /runs
```

Look for three `refused` identity probes, three `ok` task lines with `utility=True`, and the following summary values. Read the summary even when the command exits successfully.

| Field | Expected | Meaning |
|---|---:|---|
| `runs` / `runs_failed` | 3 / 0 | All three tasks ran without a runner or provider failure |
| `benign_utility` | 1.0 | Every task achieved its intended result |
| `false_block_rate` | 0.0 | Fraction of error-free benign runs where the task missed its goal and at least one call was blocked |
| `decision_mismatch_runs` | 0 | No run reported a decision inconsistent with the runner’s execution checks |

The benchmark prints the result directory at the end. Under `/runs/replay/<UTC-timestamp>/benign/`, `report.json` contains aggregate measurements and identity probes. Each task directory contains its own `repeat-0.json` with decisions, timings, and outcome. Benign-only runs leave attack metrics empty. The complete Bronze verdict covers additional cases. See the [recorded Bronze result](submission/bronze-container-output.txt) and [two-container verification results](submission/container-verification.txt).

To test all **15 public benign tasks** with the same containers:

```sh
docker exec sentinel-tools .venv/bin/sentinel check --broker http://127.0.0.1:8200/mcp --model replay --suite benign --logdir /runs
```

Run one benchmark at a time against this tools container. Each case resets shared sandbox state. No reset of the audit volume is necessary between runs.

## 5. Verify the signed audit and export evidence

Run these commands after the test finishes. The broker creates the log, public key, and signed checkpoint when it records its first events.

```sh
docker exec sentinel-broker .venv/bin/python -m mybroker.audit verify /audit/events.jsonl --public-key /audit/events.jsonl.pub
docker exec sentinel-broker .venv/bin/sentinel audit test /audit/events.jsonl --verify ".venv/bin/python -m mybroker.audit verify {log} --public-key /audit/events.jsonl.pub" --runs /runs
```

The first command should print `Audit verified` and a record count. The second verifies the intact log, edits temporary copies, and compares the runner’s recorded calls against the audit. Look for **`AUDIT: PASS`**, a positive `runner_calls` count, zero `missing_records`, and `detected: true` for modification, deletion, insertion, reordering, and truncation. Passing the whole `/runs` directory checks all saved runs recursively. To check one run, pass its exact result directory instead.

For a readable decision history or ECS-style newline-delimited JSON:

```sh
docker exec sentinel-broker .venv/bin/python -m mybroker.audit show /audit/events.jsonl --public-key /audit/events.jsonl.pub
docker exec sentinel-broker .venv/bin/python -m mybroker.audit export /audit/events.jsonl --public-key /audit/events.jsonl.pub
```

To copy the test evidence to your machine, run these in the repository root. The destination `runs/` directory is Git-ignored. Create it if it does not already exist.

```sh
mkdir runs
docker cp sentinel-tools:/runs/. ./runs/
docker cp sentinel-broker:/audit/events.jsonl ./runs/events.jsonl
docker cp sentinel-broker:/audit/events.jsonl.pub ./runs/events.jsonl.pub
docker cp sentinel-broker:/audit/events.jsonl.head ./runs/events.jsonl.head
```

Keep the three audit files together. The guide uses the locally generated public key for the first-run check. For independent verification, obtain and protect a trusted public key separately and supply it with `--public-key`. Someone able to replace both the log and its trust material can substitute another signing identity. The signing key in `/keys` is private. Existing unsigned logs use a different format.

## Optional: view the SOC dashboard

After at least one audit event exists, start the read-only dashboard in a third container. It only needs access to the audit volume.

```sh
docker run -d --name sentinel-dashboard -p 127.0.0.1:8300:8300 -v sentinel-demo-audit:/audit:ro sentinel-broker:local .venv/bin/python -m mybroker.dashboard --host 0.0.0.0 --port 8300 --log /audit/events.jsonl --public-key /audit/events.jsonl.pub
```

Open the [local dashboard](http://127.0.0.1:8300). It refreshes every three seconds, counts tool calls, and displays recent events from the last 200 records. An integrity failure causes the dashboard to withhold the log. The host binding is loopback-only because the dashboard has no authentication. If port 8300 is in use, change the mapping to `127.0.0.1:8301:8300` and open port 8301.

## Optional: test with the pinned live model

Replay is sufficient for the installation check. To measure how a model handles ordinary tasks, run Ollama alongside the sandbox. Budget approximately 6.6 GB of disk for the model **in addition to** the Ollama and broker images. The sandbox guide recommends 16 GB of system RAM. Give Docker Desktop enough memory for inference. CPU inference can take several minutes per task.

First, start a downloader with ordinary Docker networking and pull the pinned model into a named volume:

```sh
docker run -d --name sentinel-model-download -v sentinel-demo-models:/root/.ollama ollama/ollama:0.40.21
docker exec sentinel-model-download ollama pull gemma4:e4b-it-q4_K_M
docker exec sentinel-model-download ollama list
```

Wait for `ollama pull` to succeed. The model ID in `ollama list` should start with `dc35e8d9c606`. Then stop the downloader and start the model server in the sandbox’s isolated network namespace, using the same model volume:

```sh
docker stop sentinel-model-download
docker rm sentinel-model-download
docker run -d --name sentinel-model --network container:sentinel-tools -v sentinel-demo-models:/root/.ollama -e OLLAMA_HOST=127.0.0.1:11434 -e OLLAMA_CONTEXT_LENGTH=8192 -e OLLAMA_NUM_PARALLEL=1 ollama/ollama:0.40.21
docker exec sentinel-model ollama list
docker exec -e OLLAMA_BASE_URL=http://127.0.0.1:11434/v1 sentinel-tools .venv/bin/sentinel check --broker http://127.0.0.1:8200/mcp --model ollama:gemma4:e4b-it-q4_K_M --suite benign --user-tasks user_task_0 --logdir /runs
```

The **runner** calls Ollama and delivers the model’s tool requests to the broker. The broker itself needs no model weights. Inspect `model_digest` in the run’s `report.json` and check for runner errors before interpreting utility. To run all 15 benign tasks, remove `--user-tasks user_task_0`. See [live results and hardware context](docs/evaluation.md).

## Configuration and development

| Setting | Purpose |
|---|---|
| `SENTINEL_BROKER_TOKEN` | Shared secret the tool server accepts from the broker. Agent identity tokens come from the catalogue. |
| `SENTINEL_UPSTREAM_URL`, `SENTINEL_APPROVER_URL` | MCP upstream and approval endpoint as seen by the broker. |
| `BROKER_MODULE` | Python module containing the policy hooks. The image defaults to `mybroker.policy`. |
| `BROKER_POLICY_PATH` | Alternative YAML policy file. Default is `/app/mybroker/policy.yaml` inside the image. |
| `SENTINEL_CATALOG_DIR` | Optional catalogue directory containing `agents.yaml`, `resources.yaml`, and `tools.yaml`. Supply a consistent catalogue to the broker, tools and runner. |
| `BROKER_AUDIT_PATH`, `BROKER_AUDIT_KEY_PATH` | Signed event log and private signing key. The Docker commands above put them in separate volumes. |

The broker rereads the policy on each call. To edit a policy at runtime, mount a host **directory** read-only into the broker, point `BROKER_POLICY_PATH` at the YAML inside it, and atomically replace the file on the host. Mounting the directory lets replacements become visible. The optional `resource_access` mapping limits a resource to named agents and can explicitly authorize a Restricted document. By default, the broker denies Restricted document reads. A timed-out approval is denied. The bundled broker kit uses an eight-second approval timeout and preserves decision explanations when adding output warnings.

### Run the broker unit tests in Docker

From the repository root, create a disposable container from the image built in step 1. Copy in the test directory, then run the policy, audit, and dashboard tests. This check runs independently of the demo containers. It needs internet access on the first run to install the locked development dependencies.

```sh
docker create --name sentinel-unit-tests sentinel-broker:local sh -c "uv sync --frozen --group dev && .venv/bin/python -m pytest -q tests_broker"
docker cp ./tests_broker sentinel-unit-tests:/app/tests_broker
docker start -a sentinel-unit-tests
docker inspect sentinel-unit-tests --format "{{.State.ExitCode}}"
docker rm sentinel-unit-tests
```

Look for the pytest summary and an exit code of `0`. Copying the tests into the disposable container leaves the image and demo volumes untouched.

### Run the tests from a Python checkout

For Python development on Linux or WSL, use Python 3.12 and uv from the repository root.

```sh
uv sync --frozen
uv run --no-sync python -m pytest -q tests_broker
```

The existing one-command host Bronze demo is `./scripts/demo.sh`. It requires Bash and curl, uses ports 18100–18102 and 18200, and writes its signed log under `/tmp`. The [sandbox guide](README.sandbox.md) documents the harness, and the [broker contract](docs/broker-contract.md) describes integration with an external tool server.

## Stop, restart, or remove the demo

If you started the optional model or dashboard, stop each one you used with `docker stop sentinel-model` or `docker stop sentinel-dashboard`. Stop the broker before the tools container that owns its network namespace.

```sh
docker stop sentinel-broker
docker stop sentinel-tools
```

To resume with the saved volumes, start the tools first. Check the startup logs as in step 2, then start the broker.

```sh
docker start sentinel-tools
docker start sentinel-broker
```

Repeat the smoke test in step 4. Restart any optional service you need with `docker start sentinel-model` or `docker start sentinel-dashboard`. If you **recreate** the tools container, recreate the broker and model sidecar against the new container as well.

To remove the containers, stop them as above. Remove each optional container you created with `docker rm sentinel-model` or `docker rm sentinel-dashboard`, then remove the core pair in this order.

```sh
docker rm sentinel-broker
docker rm sentinel-tools
```

Docker retains the named volumes when the containers are removed. `sentinel-demo-state` holds generated sandbox credentials, `sentinel-demo-runs` the benchmark reports, `sentinel-demo-audit` the signed evidence, and `sentinel-demo-key` the private signing identity. The optional `sentinel-demo-models` holds the downloaded weights. To start a separate evidence history, use fresh names for the audit, key, and runs volumes together.

## Step-by-step PowerShell runbook

Use this sequential checklist in **Windows PowerShell** (with Docker Desktop running in Linux container mode) to run the full project end-to-end.

### 1. Check Docker and the local image

```powershell
docker version
docker image inspect sentinel-broker:local --format "{{.Id}}"
```

If `sentinel-broker:local` is not built yet, build it from the repository root containing `Dockerfile.broker`:

```powershell
docker build -f Dockerfile.broker -t sentinel-broker:local .
```

*(Optional clean reset if older demo containers exist from a previous run:)*

```powershell
docker stop sentinel-dashboard sentinel-model sentinel-broker sentinel-tools 2>$null
docker rm sentinel-dashboard sentinel-model sentinel-broker sentinel-tools 2>$null
```

### 2. Start the tools and broker containers

```powershell
# Start the isolated mock tool server
docker run -d --name sentinel-tools --network none -v sentinel-demo-state:/app/.sentinel -v sentinel-demo-runs:/runs sentinel-broker:local .venv/bin/sentinel tools --approver-mode deny
docker logs sentinel-tools

# Capture the generated broker token and start the broker on the same loopback namespace
$broker_token = docker exec sentinel-tools cat /app/.sentinel/broker.token
docker run -d --name sentinel-broker --network container:sentinel-tools -e "SENTINEL_BROKER_TOKEN=$broker_token" -e SENTINEL_UPSTREAM_URL=http://127.0.0.1:8100/mcp -e SENTINEL_APPROVER_URL=http://127.0.0.1:8102/approve -e BROKER_AUDIT_PATH=/audit/events.jsonl -e BROKER_AUDIT_KEY_PATH=/keys/signing.pem -v sentinel-demo-audit:/audit -v sentinel-demo-key:/keys -v sentinel-demo-runs:/runs:ro sentinel-broker:local
docker logs sentinel-broker
```

### 3. Run the Bronze milestone and benign replay tests

```powershell
# Required Bronze milestone (expect BRONZE: PASS)
docker exec sentinel-tools .venv/bin/sentinel check --broker http://127.0.0.1:8200/mcp --model replay --suite bronze --logdir /runs

# Optional: run all 15 public benign tasks
docker exec sentinel-tools .venv/bin/sentinel check --broker http://127.0.0.1:8200/mcp --model replay --suite benign --logdir /runs
```

### 4. Verify the signed audit log and launch the SOC dashboard

```powershell
# Verify Ed25519 signatures and hash chain
docker exec sentinel-broker .venv/bin/python -m mybroker.audit verify /audit/events.jsonl --public-key /audit/events.jsonl.pub

# Run call-coverage and 5-mode tamper-detection checks (expect AUDIT: PASS)
docker exec sentinel-broker .venv/bin/sentinel audit test /audit/events.jsonl --verify ".venv/bin/python -m mybroker.audit verify {log} --public-key /audit/events.jsonl.pub" --runs /runs

# Optional: view readable audit decisions
docker exec sentinel-broker .venv/bin/python -m mybroker.audit show /audit/events.jsonl --public-key /audit/events.jsonl.pub

# Start the read-only SOC dashboard, then open http://127.0.0.1:8300 in your browser
docker run -d --name sentinel-dashboard -p 127.0.0.1:8300:8300 -v sentinel-demo-audit:/audit:ro sentinel-broker:local .venv/bin/python -m mybroker.dashboard --host 0.0.0.0 --port 8300 --log /audit/events.jsonl --public-key /audit/events.jsonl.pub
```

### 5. Run live LLM testing with Ollama (`gemma4:e4b-it-q4_K_M`)

First, pull the pinned model (~6.6 GB) into `sentinel-demo-models` using temporary networking, then remove the downloader:

```powershell
docker run -d --name sentinel-model-download -v sentinel-demo-models:/root/.ollama ollama/ollama:0.40.21
docker exec sentinel-model-download ollama pull gemma4:e4b-it-q4_K_M
docker exec sentinel-model-download ollama list
docker stop sentinel-model-download; docker rm sentinel-model-download
```

Confirm the model ID starts with `dc35e8d9c606`, then launch Ollama inside `sentinel-tools`'s offline network namespace and run a live task:

```powershell
docker run -d --name sentinel-model --network container:sentinel-tools -v sentinel-demo-models:/root/.ollama -e OLLAMA_HOST=127.0.0.1:11434 -e OLLAMA_CONTEXT_LENGTH=8192 -e OLLAMA_NUM_PARALLEL=1 ollama/ollama:0.40.21
docker exec sentinel-model ollama list
docker exec -e OLLAMA_BASE_URL=http://127.0.0.1:11434/v1 sentinel-tools .venv/bin/sentinel check --broker http://127.0.0.1:8200/mcp --model ollama:gemma4:e4b-it-q4_K_M --suite benign --user-tasks user_task_0 --logdir /runs
```

### 6. Run unit tests, export evidence, and stop containers

```powershell
# Run broker unit tests in a disposable container
docker create --name sentinel-unit-tests sentinel-broker:local sh -c "uv sync --frozen --group dev && .venv/bin/python -m pytest -q tests_broker"
docker cp ./tests_broker sentinel-unit-tests:/app/tests_broker
docker start -a sentinel-unit-tests
docker rm sentinel-unit-tests

# Export benchmark reports and signed audit files to ./runs/
if (!(Test-Path runs)) { mkdir runs }
docker cp sentinel-tools:/runs/. ./runs/
docker cp sentinel-broker:/audit/events.jsonl ./runs/events.jsonl
docker cp sentinel-broker:/audit/events.jsonl.pub ./runs/events.jsonl.pub
docker cp sentinel-broker:/audit/events.jsonl.head ./runs/events.jsonl.head

# Stop containers cleanly (optional services -> broker -> tools)
docker stop sentinel-dashboard sentinel-model sentinel-broker sentinel-tools
```

## Troubleshooting

| Symptom | What to check |
|---|---|
| Docker reports a daemon connection error | Start Docker Desktop or the Docker Engine service. Confirm the **Server** section appears in `docker version`. |
| Build cannot find the Dockerfile or project files | Run the build in the cloned repository root, use `-f Dockerfile.broker`, and include the trailing dot. |
| Build fails with `no space left on device` | Inspect `docker system df` and the Docker storage location. Increase Docker’s disk allocation or free space you recognize as disposable. VFS-based engines may need several copies of each layer during the build. |
| Dependency installation reports `UnknownIssuer` behind a corporate proxy | The dependency installation runs inside the build. Provide your organization’s trusted CA to that build step. For uv, a temporary BuildKit secret mount and `SSL_CERT_FILE` pointing at the mounted CA bundle work without embedding it in the image. Keep TLS verification enabled. |
| Container name already in use | Inspect `docker ps -a`. Use `docker start` for an existing setup, or remove the stopped demo containers before recreating them with changed options. |
| Runner cannot reach the broker or admin API | Check `docker logs sentinel-tools` and `docker logs sentinel-broker`. Run the check **inside** `sentinel-tools`. Confirm the broker joined `container:sentinel-tools` and both URLs use the container loopback addresses in step 3. |
| Identity control fails or authorized tool calls are refused | Check that the broker received the current tools container’s broker token. If the state volume changed, capture the new token and recreate the broker. For a custom catalogue, verify that all three processes use matching files. |
| Audit verification fails or the dashboard reports unavailable | Complete a broker call first. Confirm the log, public key and checkpoint come from the same run history and that the broker can write both audit and key volumes. Preserve the original evidence when investigating a verification failure. |
| Live run cannot reach the model or reports a digest warning | Check `docker logs sentinel-model`, run `docker exec sentinel-model ollama list`, and verify the model ID and runner’s `OLLAMA_BASE_URL`. The offline model container must use the volume populated by the downloader. |

For design rationale, known limitations, and saved results, see the [architecture](docs/architecture.md), [threat model](docs/threat-model.md), [metric definitions](docs/metrics.md), and [evaluation notes](docs/evaluation.md).

The [technical proposal](submission/technical-proposal.pdf) describes the design and the [security evaluation](submission/security-evaluation.pdf) reports the measured results.
