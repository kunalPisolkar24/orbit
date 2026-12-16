# Contributing

## Branching model

- `dev` is the integration branch. Open pull requests against `dev` only.
- Promote `dev` → `staging` → `main` with pull requests, in that order.
- Release tags (`vX.Y.Z`) are created on `main` only, after promotion.
  `@latest` installs resolve to these tags.
- Open pull requests as drafts and wait for human review; never merge your
  own pull request.

## Commits and pull requests

Commits are one line. Pull request titles are one line. Both use clean
sentences with no prefixes.

- No `feat:`, `fix:`, `chore:`, or `docs:` prefixes.
- No brackets like `[Bug]` or `[Feature]`.
- No ticket codes in the title. Put references in the body.
- Use sentence case, specific and outcome-focused.

Pull request bodies answer what changed and why, plus testing evidence under
`Testing`.

## Verification

Before opening a pull request:

- `go vet ./...`
- `go test ./...`
- `gofmt -l .` reports nothing

Behavior changes get tests: update existing ones or add focused new ones.
No failing or skipped tests left behind — except the repository integration
tests under `tests/integration/`, which skip by design when no `orbit.yaml`
exists above the test tree (standalone checkout).
