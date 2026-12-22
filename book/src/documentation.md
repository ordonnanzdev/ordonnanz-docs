# Documentation map

The repository keeps several kinds of documentation, each with one owner:

| Location | What it contains |
| --- | --- |
| `README.md` | Project overview, build/use commands, repository map and non-negotiables |
| `docs/README.md` | Documentation hub: start-by-question, complete doc map and verification notes |
| `docs/IMPLEMENTATION.md` | Infrastructure-to-UI implementation inventory with source paths, entry points, state paths, APIs and verification limits |
| `docs/FLOWS.md` | End-to-end flows and failure branches across startup, profiles/subscriptions, connect/probes/teardown, data plane, DNS, network map, server and UI |
| `docs/COMPATIBILITY.md` | Why the product owns its Rust core, why existing cores are not embedded, what compatibility covers and what stays an explicit limit |
| `docs/DECISIONS.md` | Index of architecture decisions, supersession map, operating decisions and open/deferred gates |
| `docs/UI-MAP.md` | 14 desktop screens with hash routes, source files, tabs/modals, API calls and tests |
| `docs/book/src/` | This operator and developer book |
| `docs/README.md` and `docs/*.md` | Canonical documentation hub, implementation map, flows, compatibility rationale, decisions and UI map; synced into the site |
| `website/` | Docusaurus site source: landing page, `/releases`, `/agents`, tutorials, blog, theme, sync and verification scripts, GitHub Pages build |
| `website/README.md` | Site authoring, local commands, generated files and deployment notes |
| `spec/adr/` | Canonical architecture decision records |
| `spec/schema/`, `spec/openapi/` | Generated configuration/trace/event schemas and the control API OpenAPI document |
| `docs/specs/`, `docs/task/` | Feature specifications and task/acceptance ledgers |
| `docs/diagrams/` | Editable Excalidraw diagrams and metadata |
| `docs/man/` | Man pages installed by the Core installer |
| `examples/specs/full-core-spec/` | Read-only research dossier and original build plan |
| `tests/e2e/README.md`, `tests/conformance/README.md` | Container verification suites and pinned oracle rules |

## Short answer on core compatibility

The product ships its own Rust core (protocols, transports, one routing/DNS
engine, leak invariants and probes, config checker/LSP, control plane and
platform adapters) and reuses audited infrastructure libraries for crypto, TLS/
QUIC plumbing, SQLite, HTTP, CLI/LSP, FFI and UI. Existing VPN cores are pinned
as test oracles at most; they are not linked, embedded or downloaded on the
shipping path, and foreign configs/share links are parsed as inert data with an
explicit loss report. The full rationale, licence/provenance rules, supported
formats and honest interop limits are in `docs/COMPATIBILITY.md`; the decision
list is in `docs/DECISIONS.md`.

## Keeping docs accurate

{{#include media/agent.html}}

The version and date under a video describe the example as recorded. If the
controls on your device differ, compare your version in **Diagnostics** and
check the written steps for your operating system. Maintainers can find every
page and heading using a clip in `website/static/llms/demos.json` after running
`npm --prefix website run sync`.

- Change generated artifacts only by editing their source and running the
  owning `cargo xtask` command.
- Code and generated contracts win when they disagree with prose; correct the
  prose and, for user-visible changes, update `CHANGELOG.md` and this book.
- For a boundary or dependency decision, add or supersede an ADR from
  `spec/adr/TEMPLATE.md` and update the digest in `docs/DECISIONS.md`.
- For a new screen or flow, update `docs/UI-MAP.md` or `docs/FLOWS.md` together
  with the matching book page.
- Check relative links in the docs hub pages and run the project checks listed
  in `docs/README.md`.
