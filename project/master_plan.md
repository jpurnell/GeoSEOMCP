# GeoSEOMCP Master Plan

**Purpose:** Source of truth for project vision, architecture, and goals.

> **Provenance:** Written 2026-08-05 from README, `Package.swift`, and the source tree.

---

## Project Overview

### Mission

An MCP server providing 29 tools for **Generative Engine Optimization** — analysing how
well a page is understood, cited, and retrieved by AI systems rather than ranked by search
engines.

### Target Users
- Anyone whose content should be found and cited by AI assistants
- Agents auditing a site's machine-readability
- Authors deciding whether a page is citable in the form an LLM actually consumes

### Key Differentiators
- **Optimises for citation, not ranking.** Classic SEO targets a results page; this targets
  being quoted correctly by a model that read the page once
- **Knows the AI crawlers specifically** — `AICrawlerRegistry`, `AICrawler`, `AIPlatform`,
  and access analysis, because a `robots.txt` that admits Googlebot and excludes GPTBot is
  a decision most tooling will not surface
- **Passage-level citability**, not page-level scores — the unit a model quotes is a passage

---

## Architecture

- **Language:** Swift 6 · **Build:** SwiftPM · **Testing:** Swift Testing
- **Dependencies:** `SwiftMCPServer`, `swift-sdk`
- **Products:** `GeoSEOMCP` (library), `geoseo-mcp-server` (executable)

Transport, framing, and authentication come from
[`SwiftMCPServer`](../../SwiftMCPServer/project/master_plan.md); this package supplies
domain tools only.

16 source files, 14 test files — near parity, appropriate for a package that is mostly
analysis logic.

---

## Current Status

- [x] 29 tools across crawler access, content statistics, heading structure, citability,
      schema validation, and platform readiness
- [x] DocC catalogue at `Sources/GeoSEOMCP/GeoSEOMCP.docc` — all 84 public symbols
      curated into 12 topic sections. Satisfies the "DocC on public types" bar below,
      which until 2026-08-26 was stated but not met: there was no catalogue at all, so
      the doc checkers had nothing to examine and reported that as a failure rather than
      a pass
- [x] Quality gate at 0 errors / 0 warnings across 40 of 45 checkers
- [x] Built on SwiftMCPServer 5.0.0 (2026-10-04): loopback bind by default, so the public
      deployment must pass `--host 0.0.0.0`; `ResourceError` conforms to
      `CallerVisibleError` so an unknown resource URI is still answered by name

- [x] Built on SwiftMCPServer 9.0.0 (2026-12-09, release 1.0.0): TLS offers X25519MLKEM768 and
      secp384r1 only by default; API keys are in `api-keys.sqlite` (8.0.0)
- [x] Built on SwiftMCPServer 9.1.0 (2026-12-10, unreleased): refuses to listen beyond loopback
      without enforced authentication

### Priorities
**[NEEDS INPUT]**

### A connection worth noting

The `Ignite` fork's structured-data work and this server's schema analysis are two halves of
one pipeline: generate pages carrying machine-readable schema, then audit whether AI systems
can actually use it. Neither plan currently states that as a goal. **[NEEDS INPUT]** —
whether it is one.

## Quality Standards

`coding_rules.md`, Swift 6 strict concurrency, zero warnings, DocC on public types —
the catalogue is the thing that makes the last of those checkable rather than aspirational.
**Analysis runs against fixed HTML fixtures, never live sites** — a test that fetches a real
page fails when that page changes, and reports someone else's edit as your regression.

## Roadmap

**[NEEDS INPUT]** — the crawler registry is the part most exposed to the outside world;
new platforms appear and user-agent strings change, so it needs a maintenance story.

---

**Last Updated:** 2026-12-10 — added SwiftMCPServer 9.1.0 to Current Status; previously 2026-12-09 — reconciled Current Status with SwiftMCPServer 9.0.0 / release 1.0.0 (CHANGELOG, README TLS note); previously 2026-11-22 — resolved swift-nio 2.105.0 / swift-nio-ssl 2.37.6 (security advisories); previously 2026-10-04 — SwiftMCPServer 5.0.0. Added the migration to Current Status.
The architecture line is unchanged in substance — transport, framing, and authentication
still come from `SwiftMCPServer` — but two of that package's defaults moved and are now
this server's behaviour: the HTTP listener is loopback-only until `--host` says otherwise,
and an error reaches the caller only if its type conforms to `CallerVisibleError`. The
`[NEEDS INPUT]` markers under Priorities, Roadmap, and the `Ignite` connection are
unchanged and still open. (Previous: 2026-08-26 — reconciled Current Status against shipped
code: added the DocC catalogue and the quality-gate standing.)
