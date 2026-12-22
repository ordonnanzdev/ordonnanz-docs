# Editors

The same analysis that `ordonnanz check` runs is served over the Language Server Protocol by
`ordonnanz lsp`. Editors launch the binary; there is no plugin per editor, and the editor
owns the document text — the server never reads files.

## Neovim

A ready-made config is in `editors/nvim/ordonnanz.lua`; this is what it does:

```lua
vim.filetype.add({ extension = { ordn = "jsonc" } })

vim.lsp.config("ordonnanz", {
  cmd = { "ordonnanz", "lsp" },
  filetypes = { "jsonc" },
})
vim.lsp.enable("ordonnanz")
```

## VS Code

The VS Code client is in `editors/vscode`: `npm install && npm run compile`, then press F5
for an Extension Development Host. Set `ordonnanz.server.path` when the binary is not on
`PATH`. Any other editor can point a generic LSP client at `ordonnanz lsp` and associate the
`.ordn` extension with JSON with comments.

## What the server does today

{{#include media/editors.html}}

- `initialize` advertises incremental document sync (UTF-16 ranges), open/close
  notifications, document symbols, semantic tokens, push diagnostics, pull diagnostics,
  completion, hover and quick-fix code actions.
- `textDocument/didOpen`, incremental `didChange` and `didClose` update the editor-owned
  document and publish diagnostics; `textDocument/diagnostic` returns the same analysis as
  a full pull report for clients that request diagnostics on demand.
- Each diagnostic carries its stable `ORD` code, severity, an exact range, the source
  `ordonnanz` and a documentation link.
- `textDocument/documentSymbol` returns nested object/array-item symbols with key selection
  ranges for the outline and breadcrumbs.
- `textDocument/semanticTokens/full` emits relative tokens with the
  `property`/`string`/`number`/`keyword`/`comment` legend; comments, keys and scalar
  values stay distinct in themes that support semantic highlighting.
- Completion lists the fields the schema allows at the cursor and the members of an enum,
  with each field's doc comment as its documentation.
- Hover shows the description, type, allowed values and default of a key or value.
- Quick fixes turn every diagnostic repair into a workspace edit.

## Verify without an editor

`apps/ordonnanz-cli/tests/lsp_session.rs` starts the real binary, speaks framed JSON-RPC and
asserts the diagnostics an editor would show. Run it with:

```bash
cargo test -p ordonnanz-cli --test lsp_session
```