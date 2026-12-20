<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="MAGO — High-performance Go API Rate Limiter and WAF Ruleset Generator by BeduSec" />
</div>

<br />

<p align="center">
  <a href="https://github.com/BeduSec/MAGO/actions"><img src="https://img.shields.io/github/actions/workflow/status/BeduSec/MAGO/ci.yml?style=flat-square&color=C4FF00&labelColor=0B0D10&label=CI" alt="CI Status" /></a>
  <a href="https://go.dev/"><img src="https://img.shields.io/github/go-mod/go-version/BeduSec/MAGO?style=flat-square&color=F5F6F7&labelColor=0B0D10&label=GO" alt="Go Version" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/BeduSec/MAGO?style=flat-square&color=C4FF00&labelColor=0B0D10&label=LICENSE" alt="Apache-2.0 License" /></a>
  <a href="https://github.com/BeduSec/MAGO/stargazers"><img src="https://img.shields.io/github/stars/BeduSec/MAGO?style=flat-square&color=F5F6F7&labelColor=0B0D10&label=STARS" alt="GitHub Stars" /></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/DOCKER-READY-C4FF00?style=flat-square&labelColor=0B0D10" alt="Docker Ready" /></a>
</p>

<p align="center">
  <a href="#overview"><strong>01&nbsp;OVERVIEW</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#architecture"><strong>02&nbsp;ARCHITECTURE</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#features"><strong>03&nbsp;FEATURES</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#quick-start"><strong>04&nbsp;QUICK&nbsp;START</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#configuration"><strong>05&nbsp;CONFIG</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#structure"><strong>06&nbsp;STRUCTURE</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#contributing"><strong>07&nbsp;CONTRIBUTE</strong></a>
</p>

<br />

<img src="./assets/rule-bar.svg" width="100%" alt="" />

<a id="overview"></a>

## 01 / OVERVIEW

**MAGO** is an open-source, high-performance **Go API rate limiter and Web Application Firewall (WAF) ruleset generator** built for cloud and edge deployment by [BeduSec](https://github.com/BeduSec).

It runs as a single binary, Docker container, or Kubernetes sidecar to inspect requests, enforce configurable token-bucket rate limits with optional **x86_64 assembly acceleration**, and expose health, Prometheus metrics, and authenticated dynamic rule reloads. Its companion Python CLI (`tools/rulesgen`) compiles YAML policy files into validated JSON rulesets and supports live testing against running instances.

<br />

<div align="center">
  <img src="./assets/matrix.svg" width="100%" alt="MAGO Stack Matrix — Go + ASM, rulesgen, Prometheus, Docker and Kubernetes" />
</div>

<br />

<img src="./assets/rule-bar.svg" width="100%" alt="" />

<a id="architecture"></a>

## 02 / ARCHITECTURE

<br />

<div align="center">
  <img src="./assets/flow.svg" width="100%" alt="MAGO Request Enforcement Pipeline — Client, WAF Engine, Rate Limiter, Store Layer, Upstream API" />
</div>

<br />

<img src="./assets/rule-bar.svg" width="100%" alt="" />

<a id="features"></a>

## 03 / FEATURES

| Capability | Description |
| :--- | :--- |
| **Token-Bucket Rate Limiter** | Pluggable storage backends supporting single-node in-memory state and distributed Redis clusters |
| **WAF Inspection Engine** | Evaluates client IP, request path, headers, and JSON body payloads using safe custom evaluators |
| **x86_64 Assembly Fast Path** | Hot-path assembly stubs for token-bucket decrement with a pure-Go fallback for portability |
| **Dry-Run Mode** | Logs WAF matches safely without blocking production traffic (`MAGO_WAF_DRY_RUN=true`) |
| **Dynamic Rule Reload** | Updates active rulesets at runtime via an authenticated HTTP admin endpoint (`MAGO_ADMIN_TOKEN`) |
| **Python Ruleset Generator** | `tools/rulesgen` translates high-level YAML policies into validated JSON rulesets and runs live tests |
| **Observability** | Structured JSON logging via `zap`, Prometheus metrics at `/metrics`, and liveness probe at `/healthz` |
| **Cloud-Native Packaging** | Production `Dockerfile`, `docker-compose.yml` with Redis, and Kubernetes manifests under `k8s/` |
| **Integration Suite** | Go tests in `tests/go` simulating concurrent clients and WAF evaluation scenarios |
| **Automated CI** | GitHub Actions workflow (`ci.yml`) executing linting, unit tests, and release artifact uploads |

<br />

<img src="./assets/rule-bar.svg" width="100%" alt="" />

<a id="quick-start"></a>

## 04 / QUICK START

### Prerequisites

- **Go 1.20+**
- **Python 3.10+** (for `tools/rulesgen`)
- **Docker** (optional)
- **Redis** (optional, required for distributed rate limits)

### Build and Run Locally

```bash
git clone https://github.com/BeduSec/MAGO.git
cd MAGO
make build
./mago serve --config config.yaml
```

Verify the server on `http://0.0.0.0:8080`:

```bash
curl http://localhost:8080/healthz
```

### Docker Compose (MAGO + Redis)

```bash
docker-compose up --build
```

Redis activates automatically when `MAGO_STORE_TYPE=redis` is set.

### Kubernetes

Ensure the `mago-config` ConfigMap contains your `config.yaml` and JSON ruleset, then apply:

```bash
kubectl apply -f k8s/deployment.yaml
```

<br />

<img src="./assets/rule-bar.svg" width="100%" alt="" />

<a id="configuration"></a>

## 05 / CONFIGURATION

MAGO loads defaults from `config.yaml` and applies overrides from environment variables.

### Example `config.yaml`

```yaml
server:
  host: "0.0.0.0"
  port: 8080
store:
  type: memory
rate_limiter:
  default_rate: 100
  default_burst: 200
  cleanup_interval_sec: 60
waf:
  rules_file: examples/rulesets/default.json
  dry_run: false
admin_token: "secret-token"
log_level: info
log_json: true
```

### Environment Variables

| Variable | Description |
| :--- | :--- |
| `MAGO_SERVER_HOST` | Bind address (for example `0.0.0.0`) |
| `MAGO_SERVER_PORT` | HTTP listen port (default `8080`) |
| `MAGO_STORE_TYPE` | Storage backend: `memory` or `redis` |
| `MAGO_REDIS_URL` | Redis connection URL for distributed limits |
| `MAGO_RATE_DEFAULT` | Default sustained rate limit in requests per second |
| `MAGO_RATE_BURST` | Maximum burst allowance per bucket |
| `MAGO_WAF_RULES_FILE` | Path to compiled JSON WAF ruleset |
| `MAGO_WAF_DRY_RUN` | Set `true` to log matches without blocking |
| `MAGO_ADMIN_TOKEN` | Bearer token protecting dynamic rule reload and admin endpoints |
| `MAGO_LOG_LEVEL` | Logging threshold (`debug`, `info`, `warn`) |
| `MAGO_LOG_JSON` | Set `true` for structured JSON output via `zap` |

### Core Endpoints

| Method | Path | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/healthz` | Health and readiness check | None |
| `GET` | `/metrics` | Prometheus metrics scrape endpoint | None |

<br />

<img src="./assets/rule-bar.svg" width="100%" alt="" />

<a id="structure"></a>

## 06 / REPOSITORY STRUCTURE

```text
MAGO/
├── .github/             CI workflows, Dependabot, issue & PR templates
├── api/proto/           gRPC / protobuf service definitions
├── cmd/mago/            Go service entrypoint
├── examples/            Sample configs and JSON rulesets
├── internal/            Core WAF, rate limiter, and server packages
├── k8s/                 Kubernetes deployment manifests
├── pkg/                 Reusable public Go packages
├── scripts/             Build and utility scripts
├── tests/go/            Integration and concurrency tests
├── tools/rulesgen/      Python YAML-to-JSON ruleset generator CLI
├── Dockerfile           Container image specification
├── docker-compose.yml   Local MAGO + Redis stack
├── config.yaml          Default runtime configuration
├── makefile             Build and test targets
├── go.mod / go.sum      Go module manifest and checksums
├── SECURITY.md          Vulnerability reporting policy
├── CONTRIBUTING.md      Contribution guide
├── CODE_OF_CONDUCT.md   Community standards
├── CITATION.cff         Citation metadata
└── LICENSE              Apache-2.0 License
```

<br />

<img src="./assets/rule-bar.svg" width="100%" alt="" />

<a id="contributing"></a>

## 07 / COMMUNITY &amp; GOVERNANCE

- **Contribute:** Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening a pull request.
- **Security Reports:** Follow responsible disclosure steps in [`SECURITY.md`](./SECURITY.md). Do not open public issues for security vulnerabilities.
- **Support:** Check [`SUPPORT.md`](./SUPPORT.md) for usage questions and troubleshooting.
- **Code of Conduct:** Participation is governed by [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
- **Changelog:** Release history is tracked in [`CHANGELOG.md`](./CHANGELOG.md).
- **Cite:** Use GitHub's *Cite this repository* menu powered by [`CITATION.cff`](./CITATION.cff).

If MAGO helps harden your API edge, consider starring the repository to support ongoing development by [BeduSec](https://github.com/BeduSec).

<br />

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="BeduSec / MAGO — Viviamo per il rispetto" />
</div>

<p align="center">
  <a href="https://github.com/BeduSec/MAGO">REPOSITORY</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/BeduSec/MAGO/issues">ISSUES</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/BeduSec/MAGO/blob/main/SECURITY.md">SECURITY</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/BeduSec/MAGO/blob/main/LICENSE">APACHE-2.0</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/BeduSec">BEDUSEC</a>
</p>
