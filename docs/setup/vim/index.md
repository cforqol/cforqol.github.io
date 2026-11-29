# Vim

One `vimrc`, shared by terminal Vim and gVim, deployed from the bootstrap repo
and symlinked into `$HOME`.

**Source of truth:** [`.vimrc`](https://github.com/cforqol/bootstrap/blob/main/hosts/generic/_user/.vimrc)
in `cforqol/bootstrap`. Where a page here disagrees with that file, the file
wins and the page is wrong.

| Page | Covers |
| --- | --- |
| [Setup](vim-setup.md) | Install, prerequisites, plugin manager, maintenance, troubleshooting |
| [Navigation](vim-navigation.md) | Getting to a file, symbol, or search hit — project root, quickfix, jump list, buffers, splits |
| [Editing](vim-editing.md) | Text objects, folds, reindenting, bulk edits, spelling — no plugins |
| [Plugin Usage](vim-plugins.md) | Per-plugin commands and behaviour |
| [netrw](vim-netrw-file-explorer.md) | Vim's built-in file explorer |

## At a glance

- **Vim 8.2+** or gVim 8.2+. No Lua. `python3` only gates `gundo.vim`.
- **22 plugins**, managed by vim-plug. If `plug.vim` is missing the vimrc
  installs it and runs `PlugInstall --sync` on first launch — no manual step.
- **Optional externals:** `fzf`, `rg`, `ctags`. Each degrades with a startup
  message rather than failing.
- **Leader is `\`.**
- **gVim shares the file.** GUI-only settings belong in `~/.gvimrc`, which is
  not currently in the bootstrap tree.

## Before you debug

Four things that look like bugs and are not:

- **Clipboard does nothing in the terminal.** `clipboard` is deliberately empty;
  use `<Leader>y` / `<Leader>p` for the system clipboard. gVim sets
  `unnamedplus` in `~/.gvimrc`.
- **No diagnostics in the sign column.** LSP signs are off — the sign column
  belongs to `vim-signature`. Check `:LspDiag` or the airline error section.
- **ALE is not installed.** It sits commented out in the file; vim-lsp owns
  diagnostics.
- **Folds are manual.** `ff` / `fd` / `fa` toggle, delete, and create. There is
  no automatic folding outside `xml` and `json`.
