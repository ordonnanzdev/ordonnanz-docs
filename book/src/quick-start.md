# Quick start

This exercise checks a local file without starting the daemon, requesting permissions
or opening a tunnel. It needs an [initialized workspace](install.md#from-source).
For the app instead, use [Your first desktop session](first-session.md).

## Check a profile

{{#include media/check.html}}

```bash
cargo run -p ordonnanz-cli -- check spec/schema/examples/minimal.json
```

```
spec/schema/examples/minimal.json: 0 error(s), 0 warning(s)
```

Exit code `0` means no errors. Exit code `1` can indicate validation failure or a
file that could not be read. Check the message before editing the profile. For a
missing file, verify your current directory and path first.

## Machine-readable output

```bash
cargo run -p ordonnanz-cli -- check spec/schema/examples/minimal.json --format json
```

```json
{
  "schema_version": 1,
  "tool": { "name": "ordonnanz", "version": "0.1.0" },
  "config": { "path": "spec/schema/examples/minimal.json", "config_version": 1 },
  "summary": { "errors": 0, "warnings": 0, "infos": 0, "hints": 0 },
  "diagnostics": []
}
```

Read `summary.errors` first and review warnings before using the file. The report
includes the input path. Keep paths and diagnostic details private when they include
sensitive information. The example specifies a local listener on port 2080 and names a
placeholder server. Checking it does not open that port or verify a remote service.

## Start from a template

Use a new filename. Shell redirection overwrites an existing file.

```bash
cargo run -p ordonnanz-cli -- template
cargo run -p ordonnanz-cli -- template bypass > profile.ordn
```

Three profiles ship: `bypass` (Iranian destinations direct, everything else through the
exit), `full-tunnel` (everything through the exit) and `server` (a VLESS inbound whose users
are database rows). Each is a fixture, so a template that stops validating fails CI.

`spec/schema/examples/minimal.json` is the smallest valid profile: one local mixed inbound,
one VLESS outbound, and a `final` route that uses it.

## Keep it tidy

```bash
cargo run -p ordonnanz-cli -- fmt profile.ordn --check   # exit 1 when not formatted
cargo run -p ordonnanz-cli -- fmt profile.ordn --write
cargo run -p ordonnanz-cli -- migrate profile.ordn --check
```

Run the check again after formatting. A migration check tells you whether the file
needs a version update. Keep a backup before making any changes to a working profile.

Continue to the [routing lab](route-lab.md) for a self-contained example that
needs no geographic lists, or [review diagnostic codes](diagnostics.md).
