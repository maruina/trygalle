# Agent Instructions

Reference for building, testing, and changing this repository.

## Layout

| Path | Contents |
|---|---|
| `internal/rpc` | JSONL framing, protocol records, and the Pi RPC client |
| `internal/runtime` | Coordinator event loop, operation state machine, reserved commands, startup ladder, shutdown |
| `internal/harness` | Live-test gate, mock model server, and synthetic test extension |
| `internal/telegram` | Telegram transport: outbound rendering and delivery, inbound poll loop, offset discipline, and the numeric allowlist |
| `cmd/trygalle-repl` | Dev-only REPL demo binary |
| `cmd/trygalle` | Production binary joining the coordinator and the Telegram transport |
| `plans/` | Committed design and plan records |

## Build and test

```bash
go build ./...
go vet ./...
go test ./...            # unit tier; live tests skip without the pinned pi
go test -race ./...
go test -race -short ./...   # what CI's short job runs
go fix -diff ./...
gofmt -l ./cmd ./internal
```

`go fix -diff ./...` must print nothing before a commit; the module targets Go 1.27.

## Live contract tests

Most protocol behavior is proven by contract tests that spawn the real `pi --mode rpc` binary with a mock model server and temporary session directories.

| Setting | Behavior |
|---|---|
| `TRYGALLE_PI_TESTS=auto` (default) | Run live tests when the pinned version is available; skip with instructions when the binary is missing or reports another version |
| `TRYGALLE_PI_TESTS=on` | Fail when the binary is missing or the version differs from the pin |
| `TRYGALLE_PI_TESTS=off` | Skip before any binary lookup |
| `TRYGALLE_PI_BIN` | Binary path; default `pi` from `PATH` |
| `go test -short` | Skips every live test |

A binary that exists but cannot report `--version` fails in every mode.

Run the full suite against the pin:

```bash
npm install --global @earendil-works/pi-coding-agent@1.10.0
TRYGALLE_PI_TESTS=on go test -race ./...
```

## Pinned Pi version

The supported version is `1.5.2`, declared as `harness.PinnedPiVersion`. The live suite is the upgrade evidence gate: changing the pin requires the complete live suite green against the new version, and the pin, the plan records, and `.github/workflows/ci.yml` must move in one change. Do not weaken the version check to make a test pass.

Renovate manages that pin across four surfaces in one bump PR: `internal/harness/harness.go`, `.github/workflows/ci.yml`, `AGENTS.md`, and the npm install line in `Dockerfile`. `KUBECTL_VERSION` in the Dockerfile is deliberately not Renovate-managed.

## Image and chart

Build and smoke-check the image locally; the script asserts the missing-token exit, the pinned Pi/Trygalle/kubectl versions, the UID 1000 runtime, and the entrypoint args:

```bash
docker build -t trygalle:smoke . && scripts/image-smoke.sh trygalle:smoke
```

The chart needs chart-testing (`brew install chart-testing`). Lint every `deploy/trygalle/ci/*-values.yaml` fixture and render them for inspection:

```bash
ct lint --config ct.yaml --all
helm template trygalle deploy/trygalle -f deploy/trygalle/ci/ci-default-values.yaml
helm template trygalle deploy/trygalle -f deploy/trygalle/ci/ci-existing-secret-values.yaml
helm template trygalle deploy/trygalle -f deploy/trygalle/ci/ci-rbac-values.yaml
```

The chart's bare default values fail the strict `values.schema.json` by design; always pass a fixture with `-f`. CI installs the current Helm and chart-testing releases (`azure/setup-helm`, `helm/chart-testing-action`), so a tool release that changes lint or schema behaviour is a plan amendment, not a silent drift.

## Releases

Every push to `main` runs semantic-release (`.github/workflows/release.yml`): `feat` publishes a minor version, `fix` and `chore` publish a patch, and every other type publishes nothing. A published release pushes `ghcr.io/maruina/trygalle:v<version>` and `:latest` as one `linux/amd64,linux/arm64` manifest after the smoke script passes; a push with no release-warranting commit publishes no image. Renovate must emit `chore(deps):` squash titles (`.github/renovate.json5` sets `semanticCommits: enabled`) so a dependency bump releases.

## Architecture constraints

- Pi is the authority on session and run state. Do not add session-file parsing, command expansion, queueing, or completion detection as competing sources of behavior.
- One coordinator event loop is the only consumer of the client event and extension-UI channels, and the only writer of operation state.
- Every reserved command and the shutdown sequence runs as a loop command: the caller performs the bounded RPC sequence and posts the outcome, and the loop alone writes state and emits the notice.
- `agent_settled` is the only completion signal; `agent_end` with `willRetry: true` is not.
- The `internal/rpc`, `internal/runtime`, and `internal/harness` packages use the Go standard library only. The `internal/telegram` transport adds exactly one third-party dependency, pinned: `github.com/go-telegram/bot`. Do not add others; changing or upgrading the pin is a plan-record amendment in the same change as `go.mod`.
- The pinned library's only polling surface (`bot.Start`) advances its offset before handlers run and treats `getUpdates` conflicts as retryable. The transport-owned poll loop in `internal/telegram/poll.go` is the load-bearing offset discipline and failure taxonomy; do not replace it with the library's poller.
- Do not use `bufio.Scanner` in the protocol framing path; its default 64 KiB limit breaks long records.

## REPL demo

```bash
go run ./cmd/trygalle-repl --session-dir /tmp/trygalle-demo
```

The REPL is a developer surface, not the container entrypoint. It reads stdin lines, prints Pi responses on stdout, prints `[trygalle]`-prefixed notices on stdout, and writes diagnostics to stderr. It exits 0 on end of input, SIGINT, and SIGTERM; 1 on a fatal runtime error; and 2 on a usage error. Run `--help` for the full flag list.

## CI

`.github/workflows/ci.yml` runs two jobs on every pull request and push to `main`:

- Short: `go test -race -short ./...`, where live tests skip by design.
- Full: installs pi 1.5.2, sets `TRYGALLE_PI_TESTS=on`, and runs `go test -race ./...`.

A daily scheduled run repeats the full suite.
