# Orbit

Orbit is a stack driver that reads an `orbit.yaml` manifest and plans and
applies the Terraform stacks it declares, per plane (for example `floci`,
`aws`, or `dev`). It resolves stack outputs and env values into Terraform
variables, manages per-stack state ledgers, assumes per-stack IAM roles
through a carrier, and guards applies against duplicate live resources. It
ships a terminal UI for interactive runs and a CLI for scripted ones.

## Install

Requires Go 1.27 or newer (the Go toolchain handles the exact version
declared in `go.mod` automatically when `GOTOOLCHAIN=auto`, the default).

```sh
go install github.com/kunalPisolkar24/orbit/cmd/orbit@latest
```

Pin a specific release instead of tracking the latest:

```sh
go install github.com/kunalPisolkar24/orbit/cmd/orbit@v0.1.0
```

`@latest` always resolves to the newest version tagged on `main`. Work in
flight on `dev` is only installable by commit:

```sh
go install github.com/kunalPisolkar24/orbit/cmd/orbit@<commit-sha>
```

Terraform must be installed and available on `PATH`; AWS credentials and
plane configuration come from your environment and the manifest.

## Usage

Run `orbit` from the directory containing `orbit.yaml`, or any subdirectory
below it — the manifest is discovered by walking up from the current
directory.

```sh
orbit                # interactive TUI
orbit --help         # CLI verbs: check, plan, apply, verify, destroy, state, session
orbit check --plane floci
orbit apply --plane aws <stack>
```

## Development

```sh
make build   # go build -o orbit ./cmd/orbit
make vet     # go vet ./...
make test    # go test ./...
```

`go test ./...` runs the unit suite plus repository integration tests that
validate a real `orbit.yaml` found above the test tree; those skip
automatically in a standalone checkout with no manifest above it.

This repository was extracted from the detectAI monorepo, where Orbit lived
under `tools/orbit/`. The pre-extraction history (85 commits) is preserved
here verbatim; only the module path changed, in the commit immediately
following the extraction tip.

## Branching and releases

Three long-lived branches, promoted in order:

- `dev` — integration branch; all changes land here first via pull request.
- `staging` — promoted from `dev` via pull request.
- `main` — promoted from `staging` via pull request; the only branch that
  carries release tags.

Version tags (`vX.Y.Z`) are created on `main` after a promotion. Never tag
`dev` or `staging`.

## License

MIT — see [LICENSE](LICENSE).
