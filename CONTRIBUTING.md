# Contributing

Issues and pull requests are welcome. Small, focused changes are easiest to review.

## Pick an issue

- Start with [good first issues](https://github.com/s3onghyun/agent-otel-kit/issues?q=is%3Aopen+label%3A%22good+first+issue%22): small tasks with no design decisions. Each one lists the files to touch, the commands to run and when it is done.
- `help wanted` issues are larger or need a design choice first. Comment with a short plan before you start.
- To claim an issue, comment on it. A maintainer assigns it to you; an assigned issue is taken, so pick another or ask in the issue.
- For something without an issue, open one first unless it is a typo-size fix.

## Setup

You need Go (the version in `go.mod`) for the CLI and its tests. Docker is needed only for the stack and the collector checks. Python 3 is needed for `make test-collector`. A Mac is not needed: everything below runs on Linux.

```sh
git clone https://github.com/<you>/agent-otel-kit && cd agent-otel-kit
make build                     # CLI into bin/agent-otel-kit
make up                        # optional: the local stack (Grafana on http://localhost:3000)
make help                      # all targets
```

## Checks

Before opening a pull request, run the checks CI runs:

```sh
make lint test                 # gofmt, go vet, go test (Go only)
make validate                  # compose files and collector config (needs docker)
make check-collector-warnings  # collector start-up log (needs docker)
make test-collector            # collector rules on recorded payloads (needs docker and python3)
```

`go test ./internal/agents -update` rewrites the `setup` golden files in `internal/agents/testdata/`; check the diff before you commit them.

If you change a dashboard, edit `tools/gendashboards` and run `make dashboards`. Do not edit the JSON in `grafana/dashboards/` or `perses/provisioning/dashboards/` by hand: CI regenerates them and fails on any difference.

## What CI does on your pull request

The `ci` workflow (`.github/workflows/ci.yml`) runs on every pull request, including ones from forks, with read-only permissions and no secrets:

- `go`: gofmt, `go vet`, `go test`, and a check that the dashboards match `tools/gendashboards`.
- `config`: `docker compose config` (default, `perses` and debug), `otelcol validate`, the collector start-up warning check, `scripts/test-collector.sh`, and a check that the collector image in `compose.yaml` matches the `Makefile`.

On a first contribution, GitHub waits for a maintainer to approve the workflow run before it starts. The release workflow runs only on version tags.

## Collector config changes

- Check claims about a component (exists, core or contrib, removed, deprecated) on the pinned image: `docker run --rm <image> components`, where `<image>` is `OTELCOL_IMAGE` from the Makefile.
- Run `make validate` and `make check-collector-warnings`.
- Use the current snake_case type names (`otlp_grpc`, `otlp_http`, `delta_to_cumulative`, `signal_to_metrics`, ...), not the older aliases.
- Keep content capture off by default: new content attributes go into `transform/redact`, behind `AGENT_OTEL_KIT_CAPTURE_CONTENT`.
- `otelcol validate` is silent about deprecated aliases and keys; they show up only as warnings when the collector starts, which is what `make check-collector-warnings` looks for.
