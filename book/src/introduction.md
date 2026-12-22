# Introduction

ordonnanz is a VPN client and server written from scratch in Rust. It implements its own
protocol codecs, shares one routing and DNS engine between the two sides, exposes a control
plane on SQLite, ships a configuration checker with a language server, and adds an MCP layer
so an agent can plan, validate, apply and verify a profile.

The name of the game is *proof before traffic*: a profile that has not been validated does
not start, a tunnel that has not been verified does not report "connected", and a claim an
agent cannot back with evidence is refused.

On the documentation website, the top navigation highlights your current section.
Choose **Tutorials** for step-by-step examples, **Architecture** for how the
components fit together, or **Docs** to return to the documentation home.

The home page includes a silent desktop preview with a simulated connection.
Choose **Download** to check the latest stable installers listed when the site
was built. Select the package for your operating system and processor. The
[installation guide](install.md) explains the permissions each package needs.
Installed apps check this site for signed updates and hand verified packages to
your operating system's installer. If a package is missing, check GitHub Releases.

## What exists today

{{#include media/session.html}}

The workspace implements protocol codecs and transports, one routing and DNS engine,
client TCP/IPv6/UDP termination over the Linux helper/TUN and the macOS Network Extension
bridge, the SQLite control plane and panel, the Tauri desktop client, mobile bindings and
Android/iOS apps, the configuration checker with its language server, and the MCP/agent
layer. `cargo xtask check --strict` is the local gate.

Some checks depend on external inputs and are not claimed from a laptop run: live
reference-oracle interop, signed/notarized macOS builds and signed-extension smoke, store
packages, and on-device/emulator tunnel sessions. Those limits are tracked in the relevant
book pages and ADRs.

## Where the plan lives

The research dossier in `examples/specs/full-core-spec/` is the specification. Start with
`85-implementation-blueprint.md`, then `84-roadmap.md` for gates and `87-task-catalog.md`
for the atomic tasks and their acceptance tests.
