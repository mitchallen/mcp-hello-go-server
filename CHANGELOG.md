# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.6] - 2026-12-16

Automated dependency release; no code changes.

### Changed

- deps: bump github.com/modelcontextprotocol/go-sdk from 1.9.0 to 1.9.1 in the go-minor-patch group (#19)

## [0.1.5] - 2026-12-10

Automated dependency release; no code changes.

### Changed

- ci: weekly auto-release of bot-merged dependency updates (#15)
- Gate dependency resolution at 3 days (#16)
- deps: bump github.com/modelcontextprotocol/go-sdk from 1.8.0 to 1.9.0 in the go-minor-patch group (#17)

## [0.1.4] - 2026-10-22

Security rebuild; no code, dependency or behavior changes.

### Security

- Built with Go 1.27.3 (via the floating `golang:1.27-alpine` builder) and on
  the current `cgr.dev/chainguard/static` base with `ca-certificates-bundle`
  20260909-r3. Both fix CVE-2026-111943 (HIGH, `crypto/x509`
  man-in-the-middle via untrusted intermediate certificates), which the
  scheduled Trivy scan flagged on the published v0.1.3 image (Go 1.27.2) on
  2026-10-21.

## [0.1.3] - 2026-10-13

### Changed

- **Fewer Dependabot PRs.** Each ecosystem (`gomod`, `docker`, `github-actions`)
  now groups its minor + patch bumps into a single weekly PR, and a 7-day
  `cooldown` skips releases until they have settled, so a burst of upstream
  releases arrives as one bump to the latest rather than a PR each. Major bumps
  still come as individual PRs, and security updates are not delayed by the
  cooldown.

## [0.1.2] - 2026-10-12

### Changed

- `github.com/modelcontextprotocol/go-sdk` 1.6.1 → 1.8.0 (#3, #8).
- Build image `golang:1.26-alpine` → `golang:1.27-alpine` (#4). The runtime
  image is unchanged (`cgr.dev/chainguard/static`).
- Releases now go through a `release/vX.Y.Z` PR so the tagged commit has
  passed the required checks (#6), with a `make docs-pr` target for
  non-release changes (#7).
- CI: Dependabot auto-merge matches the `go_modules` ecosystem name (#5);
  `actions/setup-go` 6 → 7 (#2).
- README: Docker Hub, GHCR, publish and license badges.

### Verified

- Confirmed the **stdio** transport works against the published Docker image
  (`docker run -i --rm -e MCP_TRANSPORT=stdio …`): the MCP `initialize` handshake
  and a `greet` tool round trip both succeed over stdio.

## [0.1.1] - 2026-07-13

### Changed

- Clarify the stdio-over-Docker setup in the README: the published image is all
  you need (nothing to build or install), and pulling it up front avoids the
  first-run download racing an MCP client's connect/startup timeout.

### Dependencies

- Bump `actions/checkout` from 5 to 7 (#1).

## [0.1.0] - 2026-07-13

### Added

- Initial release: a minimal MCP server built with **Go** and the official
  [`go-sdk`](https://github.com/modelcontextprotocol/go-sdk), exposing two tools —
  - `server_info()` — a health/status check reporting the app name, version,
    uptime, supported greeting languages, and default language.
  - `greet(language?, name?)` — a friendly greeting in one of a handful of
    languages (english, spanish, french, german, italian, portuguese, japanese,
    hawaiian), defaulting to English. Accepts a language name, alternate
    spelling, or ISO code (case-insensitive), and an optional `name` to
    personalize the message.
- Serves over **stdio** (default) or **streamable HTTP** (`MCP_TRANSPORT=http`),
  selected at runtime; the MCP endpoint is `/mcp`.
- A test suite driven through an in-memory client (`mcp.NewInMemoryTransports`)
  in `server_test.go`, plus unit tests for the greeting resolver/builder in
  `greetings_test.go`.
- Multi-stage **Docker** build producing a static (`CGO_ENABLED=0`) binary on a
  distroless Chainguard/Wolfi `static` base — a ~17 MB image that runs as a
  non-root user and scans **0 known vulnerabilities** with Trivy. The build
  cross-compiles per target arch with Go's own toolchain, so multi-arch builds
  need no QEMU emulation.
- **CI**: a `ci` workflow (gofmt + vet + tests), a `govulncheck` workflow
  scanning dependencies and the standard library against the Go vulnerability
  database, an `image-scan` workflow that fails on fixable CRITICAL/HIGH image
  vulnerabilities, a daily `scan-scheduled` re-scan of the published `:latest`
  image, and GHCR + Docker Hub `publish` workflows gated behind a pre-push Trivy
  scan.
- A Dependabot config opening weekly update PRs for Go modules, the Docker base
  image, and GitHub Actions, with low-risk updates auto-merged once CI passes.

[unreleased]: https://github.com/mitchallen/mcp-hello-go-server/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/mitchallen/mcp-hello-go-server/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/mitchallen/mcp-hello-go-server/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/mitchallen/mcp-hello-go-server/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/mitchallen/mcp-hello-go-server/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/mitchallen/mcp-hello-go-server/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/mitchallen/mcp-hello-go-server/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/mitchallen/mcp-hello-go-server/releases/tag/v0.1.0
