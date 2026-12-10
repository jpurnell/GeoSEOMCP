# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed (SwiftMCPServer 9.1.1)
- A server that cannot start (port in use, unusable certificate, bad flag) now writes why and exits with status 1 instead of crashing.

### Changed (behavior)
- **The server no longer listens beyond loopback without enforced authentication.** `main.swift` now calls
  `.refuseUnauthenticatedExposure()`: with `--host` set to a non-loopback address and authentication off
  (`MCP_AUTH_REQUIRED=false` on a server with no keys and no OAuth), startup prints the refusal and exits with
  status 1. Authenticated listeners, loopback listeners and stdio are unchanged.
- SwiftMCPServer `from: "9.0.0"` -> `from: "9.1.0"` (`KitTransport` trait unchanged).

## [1.0.0] - 2026-12-09

**Major: the HTTPS listener's TLS now offers X25519MLKEM768 then secp384r1 only, by default.** SwiftMCPServer `from: "8.1.0"` -> `from: "9.0.0"` (with the `KitTransport` trait), which brings SwiftHTTPService 2.0.0 and SwiftTLSKit 2.0.0. No source change in this package; `Package.swift`/`Package.resolved` only. The version matches the `1.0.0` the server already reports as its `serverVersion`.

### Operator notes (read before deploying)
- **TLS key exchange.** A listener started with TLS offers X25519MLKEM768 then secp384r1 and nothing else, where it used to offer the TLS library's wider list. A client that offers only x25519 and secp256r1 (an older OpenSSL or Go build, a library with neither group) is refused in the handshake with `handshake_failure`. Measured upstream: current macOS URLSession and the portfolio's Swift client connect on TLS 1.3 with the hybrid group. Under TLS 1.2 a P-384 leaf is not served to a client lacking secp384r1. A listener without TLS is unchanged.
- **No option here to widen it.** This server does not set SwiftMCPServer's `HTTPServiceOptions.keyExchangeGroups`, and exposes no flag or environment variable for it; widening means a source change (`.serviceOptions(...)` with `.libraryDefault` in `Sources/GeoSEOMCPServer/main.swift`).
- **Unchanged:** command-line flags (`--http`, `--host`, `--generate-key`, `--import-keys`), environment variables, ports, the `api-keys.sqlite` key store and its file format, and the stdio transport. TLS certificate and key paths are not configured by this package; they come from SwiftMCPServer's own TLS settings, and 9.0.0 did not change them.
- Resolved: SwiftMCPServer 9.0.0, SwiftHTTPService 2.0.0, SwiftTLSKit 2.0.0, SwiftOAuthServer 0.16.1, SwiftSigning 0.3.0 (new in the graph).

### Earlier unreleased changes, now released

### Changed
- SwiftMCPServer 8.1.0: server info reports the authentication the listener actually enforces.

### Changed (behavior)
- **SwiftMCPServer `from: "7.0.0"` -> `from: "8.0.0"`: API keys move to an owner-only SQLite database (`api-keys.sqlite`).**
  No source change; `Package.swift`/`Package.resolved` only. **Deploy per SwiftMCPServer `project/runbooks/KeyStoreSqliteRollout.md`:
  build in a separate directory, rehearse the import on a copy, then in one window stop the service, install the binary,
  run `<binary> --import-keys` once against the live key directory, and start it.** Until that import runs, an 8.0.0 server that finds
  `api-keys.json` refuses every call. The old file is kept as `api-keys.json.imported-<date>`. Rolling back after the import loses keys
  issued or revoked since.
- **SwiftMCPServer `from: "6.0.0"` -> `from: "7.0.0"`: API keys stored as digests, not plaintext.**
  SwiftMCPServer 7.0.0 converts `api-keys.json` to store a SHA-256 digest of each key rather than the
  key itself (dual read: a file from an older build still verifies). No source change; `Package.swift`/
  `Package.resolved` only. **Deploy per SwiftMCPServer `project/runbooks/APIKeyDigestRollout.md`:
  redeploy, then run `<binary> --migrate-keys` once to convert the live `api-keys.json`** (it backs up
  the plaintext file to `api-keys.json.pre-digest` first; existing keys keep working unchanged).
- **SwiftMCPServer `from: "5.9.2"` -> `from: "6.0.0", traits: ["KitTransport"]`: moved to the kit HTTP transport.**
  Found missing from an outside-vantage probe run (`swiftpentest`) against the live server: no `Strict-Transport-Security`,
  `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` or `Cache-Control: no-store`, and a wildcard
  `Access-Control-Allow-Origin` despite requiring authentication. The kit transport (`SwiftHTTPService`/`SwiftTLSKit`,
  pulled in only by the trait) sends all of those on every response, negotiates HTTP/2, rate-limits by default (30/s
  burst 120 on authenticated routes, 1/s burst 30 on `/register`/`/token`/`/authorize`), and sends HSTS off by
  default pending a deliberate `--hsts` turn-on. Resolves to SwiftMCPServer 6.2.0 (the latest 6.x; `from: "6.0.0"`
  deliberately stays below 7.0.0's unrelated API-key-digest change, a separate rollout). `Package.swift`/
  `Package.resolved` only; no source change. **Deploy per SwiftMCPServer `project/runbooks/KitTransportRollout.md`
  (C3): first deploy carries `--hsts off`; redeploy needed.**

### Security
- **swift-nio family brought to latest (resolved-version change only; no manifest or source change).**
  Resolved before -> after: swift-nio 2.103.0 -> 2.105.0, swift-nio-ssl 2.37.0 -> 2.37.6,
  swift-nio-extras 1.35.1 -> 1.35.2, async-http-client 1.33.1 -> 1.37.0; swift-nio-http2 (1.46.0),
  swift-nio-transport-services (1.28.0) and SwiftMCPServer (5.8.0) were already latest/unchanged.
- Advisories addressed: swift-nio-ssl GHSA-xfxg-9975-pc2j (critical; vulnerable 2.18.0 to 2.37.1, was resolving 2.37.0);
  swift-nio GHSA-qcc5-f287-vgmq (high, <= 2.100.0), GHSA-r3rc-9hpw-54v9, GHSA-rj37-6j9x-74q6.
- **Rebuild and redeploy needed: deployed binaries still contain the old version.**

### Docs
- **Public port moved to 90xx.** roseclub.org serves this on :9081 (was :8081) since
  2026-10-19: the home router's own 80xx forwarding rules silently overrode UPnP, so the
  public ports moved +1000, same port inside and out. README's public example and the
  master plan's deployment item now say :9081. OAuth issuer URLs carry the port, so
  `MCP_OAUTH_ISSUER` is now `https://roseclub.org:9081`. No code changed.

### Security
- **SwiftMCPServer 5.0.2** (was 5.0.1), which moves its exact swift-oauth pin from
  1.0.0-beta.6 to 1.0.0-beta.7. No SwiftMCPServer source changed, and nothing in this
  package touches the OAuth API, so no source change was needed here. What it changes for
  a deployment that runs with OAuth enabled:
  - **The token database is migrated on first open, one way.** Client secrets are hashed
    at rest (schema 7) and each client's `application_type` is stored (schema 8). Once a
    5.0.2 build has opened the database, a 5.0.1 build (swift-oauth beta.6) cannot read
    it. **Rolling back means restoring the database from a copy taken before the
    upgrade** — take that copy at deploy time; this repository holds no deploy script.
  - `/authorize` defaults to the deployment's `scopesSupported`. SwiftMCPServer passes
    `MCPServer.mcpScopes`, the same three MCP scopes as before, so nothing changes.
  - The `client_credentials` grant is opt-in and off under `.core`.
- **SwiftMCPServer 5.0.0** (was 4.4.3). A security release of the package this server is
  built on, and a breaking one. What it changes here:
  - **The HTTP listener binds `127.0.0.1` unless asked for more.** Under 4.x the address
    was written into the package and every interface was listened on. A deployment that
    is reached from another machine — the public one on roseclub.org, port 8081 — must
    now be started with `--host 0.0.0.0`, or it will come up and be unreachable. The
    README's new "Running over HTTP" section shows both forms. **This repository holds no
    launch configuration** (no plist, no deploy script), so the live service's launchd
    arguments have to be changed where they live, at deploy time; nothing here does it.
  - **A failed `resources/read` keeps its message.** 5.0.0 returns an error's text only
    if its type conforms to `CallerVisibleError`, and otherwise answers with a generic
    sentence and a reference id. `ResourceError` now conforms — its one message,
    `Resource not found: <uri>`, repeats the caller's own URI and nothing about the
    server — so an unknown URI is still answered with that sentence.
  - **Tool errors lose a prefix.** Every tool here throws only `ToolError`, which the
    package itself conforms, so the text is unchanged except that the registry no longer
    prepends `Execution error: `. A client that matched on that prefix must stop.
  - Session ids are 64-character random tokens rather than UUIDs, request bodies over
    4 MiB are refused with `413` before authentication, and API keys are hashed with
    SHA-256 and compared in constant time. None needs a change in this package.

### Added
- `ResourceError: CallerVisibleError`, with four tests pinning the exact text an unknown
  URI is answered with, both on the type and through `MCPServer.readResource(from:uri:)`
- DocC documentation catalogue at `Sources/GeoSEOMCP/GeoSEOMCP.docc`, curating all 84
  public symbols into 12 topic sections with an overview of the nine analysis dimensions

### Changed
- Bumped swift-tools-version to 6.2
- Switched to jpurnell/swift-sdk fork (0.10.3) for Swift 6.3 concurrency fix
- Replaced String(format:) with .formatted() API throughout
- Added 100% public API documentation coverage
- Declared the DocC catalogue as an explicit target resource in `Package.swift`, because
  SwiftPM 6.4 does not auto-handle `.docc` directories and otherwise warns about them

### Fixed
- **`calculate_eeat_score` graded a rating that was not a number.** A NaN is false against
  every threshold in the grading chain, so it fell to the trailing `else` and came back
  as `Final Score: NaN / 110 — Very Poor`; an infinity clamped to a confident 0 or 110.
  The sum is now tested before it is graded, and a non-finite rating is refused as
  `Invalid arguments: <name> must be a finite number` (finite ratings that overflow as
  `Invalid arguments: the ratings are too large to add up`). JSON cannot carry these values, so
  no client over the wire could have sent one; a caller of the handler in-process could.
  Found by the gate's `fallback` checker (`fallback.classification-omits-nan`), which
  was reporting it as a warning on `main`
- SendingRisksDataRace diagnostics under Swift 6.3 strict concurrency
- Floating-point division zero guards in citability scoring
- Weak test assertions replaced with precise value checks
- `parseRobotsTxt` split lines on `CharacterSet.newlines`, which counts a CRLF as two
  separators and yields an empty element between every pair of lines. Now splits on
  `\.isNewline`. No behaviour change in practice — the parser already skipped empty
  lines — but the hazard is gone and the split no longer allocates a String per line

## [0.1.0] - 2026-07-05

### Added
- 29 MCP tools across 9 categories (citability, content, crawler, schema, technical, brand, llms.txt, composite, utility)
- Structured JSON output for all tools via GeoSEOResult envelope
- 5 workflow prompt templates for GEO analysis
- 16 resource documents (guides, templates, examples)
- Linux compatibility with canImport(NaturalLanguage) guards
- 183 tests covering domain logic, tool registration, and schema contracts

[Unreleased]: https://github.com/jpurnell/GeoSEOMCP/compare/1.0.0...HEAD
[1.0.0]: https://github.com/jpurnell/GeoSEOMCP/compare/0.1.0...1.0.0
[0.1.0]: https://github.com/jpurnell/GeoSEOMCP/releases/tag/0.1.0
