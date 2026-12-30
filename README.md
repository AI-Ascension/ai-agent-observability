<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="ai-agent-observability by AI Ascension" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**AI Ascension** · [All repositories](https://github.com/AI-Ascension) · [Docs](docs/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
<!-- showcase:nav:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-dark.svg">
  <img alt="AI-Ascension — Inspect how AI requests to a game get fenced, one Rust contract at a time. Bounded runtime host trace confirmed. Deterministic tests: confirmed." src="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

# Ascension Observability

## About

Self-hosted AI-agent observability and experiment tracking for AI-Ascension.

This repository is an operations companion to [Ascension](https://github.com/AI-Ascension/sts2-harness), the AI Ascension flagship toolkit. **The Climb — by AI Ascension** may link to approved run context, while this repository keeps its private telemetry and deployment boundaries intact.

This repository provides an isolated Docker Compose deployment that runs on Docker or rootful Podman:

- MLflow for experiment, run, parameter, metric, and artifact tracking.
- Laminar for trace-native agent execution, evaluation, and debugging views.
- OpenTelemetry Collector as the single OTLP/HTTP and OTLP/gRPC ingestion boundary, exporting the same trace to both systems.
- PostgreSQL, RustFS, ClickHouse, RabbitMQ, and Quickwit as the stateful services required by those platforms.

This repository owns deployment and operational tooling, not agent or game behavior. Host listeners bind to `127.0.0.1` by default. See [Architecture](docs/ARCHITECTURE.md), [Privacy](docs/PRIVACY.md), and [Evidence](docs/EVIDENCE.md) for data ownership, privacy boundaries, and what repository checks can establish.

The repository name is intentionally product-oriented rather than vendor- or host-oriented. It leaves room for additional AI-agent research consumers without putting deployment files in the Rust-only STS2 harness repository.

## Install

The deployment runs on Linux hosts with one of these container runtimes:

- Docker Engine with Docker Compose v2. This is the default (`COMPOSE_ENGINE=docker`).
- Rootful Podman through its Docker-compatible API socket. Set `DOCKER_HOST=unix:///run/podman/podman.sock` and run the initializer as root, for example `sudo env DOCKER_HOST=unix:///run/podman/podman.sock COMPOSE_ENGINE=docker ./init.sh`. See [Deployment operations](docs/OPERATIONS.md).
- Podman Compose with `COMPOSE_ENGINE=podman`. This uses rootless storage.

OpenSSL is always required to generate secrets. The initial target is amd64; other architectures are unverified. Host ports must be free, or changed in the generated `.env`.

From a checkout on the target host, run the initializer:

```bash
cd deploy
./init.sh
```

`init.sh` creates `deploy/.env` with fresh local secrets and mode `0600` when the file does not exist, validates the Compose model, and starts the stack. It does not overwrite an existing `.env`. Review [Deployment operations](docs/OPERATIONS.md) before changing listeners or setting up a host.

## Quick Start

After initialization, the default local endpoints are:

| Service | Default endpoint | Purpose |
| --- | --- | --- |
| MLflow | `http://127.0.0.1:15000` | Runs, experiments, and artifacts |
| Laminar UI | `http://127.0.0.1:15667` | Trace and evaluation UI |
| Laminar HTTP | `http://127.0.0.1:18000` | Direct OTLP/HTTP and API access |
| Laminar gRPC | `127.0.0.1:18001` | Direct OTLP/gRPC access |
| OTLP Collector HTTP | `http://127.0.0.1:14318` | Recommended agent endpoint |
| OTLP Collector gRPC | `127.0.0.1:14317` | Recommended agent endpoint |
| OTEL Collector metrics | `http://127.0.0.1:18888/metrics` | Owner-side quiescence observer |

The operator should use an SSH tunnel or an approved private reverse proxy for browser access. The initial deployment does not configure a public route, and it intentionally does not modify shared Caddy routes.

To check the stack with Docker Compose, run these from the `deploy` directory:

```bash
docker compose -p ai-agent-observability -f compose.yaml ps
docker compose -p ai-agent-observability -f compose.yaml logs --tail=100 otel-collector
```

Do not use `down -v` or prune commands. For more status and log commands, see the [deployment directory guide](deploy/README.md).

## Usage

Configure an agent that supports OTLP/HTTP JSON to send traces to the Collector:

```text
OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:14318
OTEL_EXPORTER_OTLP_PROTOCOL=http/json
```

The Collector handles downstream authentication and fans traces out to MLflow and Laminar. It does not redact arbitrary input or output. Apply an approved redaction policy before export, and do not send secrets or personal data. Direct SDK access is available for diagnostics, but normal research traces should use the Collector.

### Recorded-run import (candidate)

The independent recorded-run consumer validates portable ZIP recordings and stores immutable local snapshot revisions in SQLite. It can deliver admitted tracking metadata as inspection-only spans through the existing Collector. It supports `1.0.0-candidate.3`. This format is not an admitted release, and interoperability with real Train exports is a separate gate. It does not read Train recording directories, execute imported content, or provide replay or live control.

The importer requires Node 24.16.0 and has no npm dependencies. From the repository root, import a portable recording into an operator-owned database, then inspect the run:

```sh
node deploy/recorded-run/import.mjs import recording.zip imports.sqlite
node deploy/recorded-run/import.mjs inspect imports.sqlite RUN_KEY
```

Replace `RUN_KEY` with the `runId` that the import command prints.

Import is offline by default. Optional delivery accepts only a literal loopback HTTP Collector URL that ends in `/v1/traces`:

```sh
node deploy/recorded-run/import.mjs import recording.zip imports.sqlite \
  --collector http://127.0.0.1:14318/v1/traces
```

The input ZIP is read-only. The CLI validates it before writing the database, does not fetch artifact URLs, and does not read deployment credentials. See [Recorded-run consumer](docs/RECORDED_RUN.md) for Collector delivery, duplicate and update behavior, exact contract pins, and the disposable MLflow runtime test.

## Configuration

`./init.sh` reads `COMPOSE_ENGINE` and `COMPOSE_BUILD` from the shell environment on every run. It does not write them to `deploy/.env`, so pass them on the command line, for example `COMPOSE_ENGINE=podman ./init.sh`.

| Variable | Default or accepted values | Purpose |
| --- | --- | --- |
| `COMPOSE_ENGINE` | `docker` or `podman` | Selects Docker Compose or the Podman Compose provider |
| `COMPOSE_BUILD` | `true` or `false` | Build images on startup or use existing images |

On the first run, `./init.sh` writes the settings below to `deploy/.env`. It uses the shell environment value of each one if it is set. Edit the file and run `./init.sh` again to apply later changes.

| Variable | Default | Purpose |
| --- | --- | --- |
| `BIND_ADDRESS` | `127.0.0.1` | Host address for published service ports |
| `MLFLOW_PORT` | `15000` | MLflow host port |
| `LAMINAR_FRONTEND_PORT` | `15667` | Laminar UI host port |
| `OTEL_HTTP_PORT` | `14318` | Collector OTLP/HTTP host port |
| `OTEL_GRPC_PORT` | `14317` | Collector OTLP/gRPC host port |

Other service ports and generated credentials are in `deploy/.env.example`. Keep `.env` private and mode `0600`. Do not change `BIND_ADDRESS` without reviewing authentication, firewall, TLS, and trace-data exposure. See [Compatibility](docs/COMPATIBILITY.md) for pinned component inputs and supported runtime boundaries.

## Development

The repository's offline contract and consumer tests require Node 24.16.0:

```bash
node --test tests/recorded-run-*.test.mjs
node --test tests/operator-query-*.test.mjs
```

Additional shell, Compose, and Dockerfile checks are listed in [Contributing](CONTRIBUTING.md). These checks establish repository or build evidence, not a running deployment or end-to-end trace persistence. The optional real Collector and MLflow recorded-run test has separate prerequisites documented in [Recorded-run consumer](docs/RECORDED_RUN.md).

### Evidence status

Repository checks are source/build evidence. A successful Compose parse or image build does not prove a running deployment, trace ingestion, persistence, or a public route. Live checks are recorded separately by the operator using the evidence vocabulary in [`AGENTS.md`](AGENTS.md) and [`docs/EVIDENCE.md`](docs/EVIDENCE.md).

### Repository map

- [`deploy/compose.yaml`](deploy/compose.yaml) — complete service topology.
- [`deploy/Dockerfile.mlflow`](deploy/Dockerfile.mlflow) — pinned MLflow
  runtime wrapper.
- [`deploy/Dockerfile.laminar`](deploy/Dockerfile.laminar) — Laminar app,
  frontend, and bootstrap image targets.
- [`deploy/init.sh`](deploy/init.sh) — non-destructive first-run setup.
- [`deploy/laminar/operator-query.mjs`](deploy/laminar/operator-query.mjs) —
  bounded read-only operator query consumer for gameplay acceptance.
- [`deploy/otel-collector.yaml`](deploy/otel-collector.yaml) — OTLP fan-out.
- [`docs/OTEL_HEALTH_PROBE.md`](docs/OTEL_HEALTH_PROBE.md) — Collector readiness
  contract and native probe boundary.
- [`systemd/ai-agent-observability.service`](systemd/ai-agent-observability.service)
  — boot-time service definition for rootful Podman.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — ownership and data flow.
- [`docs/OPERATIONS.md`](docs/OPERATIONS.md) — deploy, inspect, back up, and
  upgrade procedures.
- [`docs/OPERATOR_QUERY.md`](docs/OPERATOR_QUERY.md) — separate operator query
  credential, exact Laminar/MLflow contract, and read-only privilege scope.
- [`docs/PRIVACY.md`](docs/PRIVACY.md) — retention, redaction, and egress
  boundaries.
- [`docs/MAP_ARTIFACTS.md`](docs/MAP_ARTIFACTS.md) — bounded optional map
  artifact telemetry contract; source-derived only until both backends are
  queried.
- [`prompts/AI_AGENT_OBSERVABILITY_ORCHESTRATION_PROMPT.md`](prompts/AI_AGENT_OBSERVABILITY_ORCHESTRATION_PROMPT.md)
  — the reusable orchestration prompt requested for multi-agent completion.

## License

The repository is MIT-licensed; see [LICENSE](LICENSE). Container images remain governed by their upstream licenses; see [Third-party notices](THIRD_PARTY_NOTICES.md) before redistributing an assembled image set.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
