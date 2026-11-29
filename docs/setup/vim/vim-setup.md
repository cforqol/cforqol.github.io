---
tags: [vim]
---

# My Personal Vim Setup

How I install and configure Vim on a new machine. Minimum and lightweight.

**Target:** Vim 8.2+ or gVim 8.2+. **No Lua required.**
**Plugin manager:** vim-plug, self-bootstrapping.
**Config:** `~/.vimrc`.

Commands and keymaps live in [Plugin usage](vim-plugins.md) and
[Built-in workflows](vim-builtin-workflow.md). This page is install and upkeep only.

## 1. Purpose

A reference for rebuilding the environment on a new machine: what to install,
what the vimrc expects to find, and what to check when something is missing.

**Scope:** gVim and terminal Vim, sharing one file. No Neovim. Git is used from
the terminal, not inside Vim.

## 2. Why gVim, not Neovim

gVim is the GUI build of Vim and stays close to traditional Vim keybindings and
Ex commands. Neovim is a fork with a different runtime/API model and
intentionally different defaults, so it is excluded.

The same `vimrc` drives both. Anything GUI-specific — clipboard integration,
font, window size — belongs in `~/.gvimrc`.

## 3. Requirements

| Requirement | Needed for | Without it |
| --- | --- | --- |
| **Vim 8.2+** / gVim 8.2+ | `++once` autocmds, `has('wsl')` | vimrc errors on load |
| `python3` build | `gundo.vim` only | guarded by `has('python3')`; `<Leader>g` never maps |
| `fzf` binary | `fzf.vim` engine | `:Files`, `:Rg`, `<Leader>e` fail |
| `rg` (ripgrep) | `grepprg`, `$FZF_DEFAULT_COMMAND` | degraded `:Rg`/`:Files`/`:grep`, startup message |
| `ctags` (universal) | `gutentags`, `tagbar` | tags and tagbar auto-disabled, startup message |
| language servers | LSP features | `no-lsp:<ft>` in the airline error section |

`rg` and `ctags` are checked at load time and degrade gracefully — the vimrc
prints one message and continues. `fzf` is not checked; a missing binary fails
at first use.

### Lua

Not used. Nothing in the vimrc calls Lua, `luaeval`, or a `lua` provider.
`+lua` and `luadll` are irrelevant here; any build that satisfies the version
floor will work.

### Optional variables

`g:vim_cjk` (default `0`) forks `ambiwidth` and the `listchars` glyph set. It is
read once during sourcing, so it must be set **before** the vimrc runs — in
`~/.gvimrc`, or with `vim -c 'let g:vim_cjk=1'`.

## 4. Install

### Linux

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install vim-gtk3        # gVim + terminal Vim, python3 enabled

# Arch
sudo pacman -S gvim

# Fedora
sudo dnf install vim-X11
```

Ubuntu's gVim package is `vim-gtk`/`vim-gtk3`; Arch's is `gvim`. For a
terminal-only install, `vim` is enough — the same vimrc drives it.

Also install the external binaries:

```bash
sudo apt install ripgrep universal-ctags fzf
```

### Windows

Install official gVim, then put `fzf.exe`, `rg.exe`, and `ctags.exe` on `PATH`.
For `python3`, a matching `python3xx.dll` must sit beside `gvim.exe` or be
findable via `:set pythonthreedll=...`.

### macOS

MacVim, or Homebrew `vim` built with `+python3`:

```bash
brew install macvim ripgrep universal-ctags fzf
```

## 5. Verify

```vim
:version
:echo has('python3')
:echo has('termguicolors')
```

`:version` should show `+python3` or `+python3/dyn`. If it does not, `gundo.vim`
is skipped and everything else still works.

```vim
:echo executable('rg')
:echo executable('ctags')
```

Both `1` means `:grep`, `:Rg`, tags, and tagbar are fully enabled.

## 6. Config location and deployment

| Path | What |
| --- | --- |
| `~/dotfiles/<host>/_user/.vimrc` | The real file, versioned |
| `~/.vimrc` | Symlink to it, created by `dots apply-all` |
| `~/.gvimrc` | GUI-only settings — **not in the bootstrap tree** |
| `~/.vim/plugged` | Plugins |
| `~/.vim/view` | Per-file view state, created on first load |
| `~/.cache/tags` | `gutentags` ctags cache |

Editing `~/.vimrc` edits the repo copy through the symlink. Nothing writes to
`~/.vimrc` directly, so there is nothing to reconcile.

Because `~/.gvimrc` is unmanaged, a fresh gVim install has no GUI settings —
including `clipboard=unnamedplus`, which the vimrc deliberately leaves off in the
terminal. Add that file by hand until it lands in `hosts/generic/_user/`.

## 7. Plugin manager

vim-plug installs itself. On first launch, if `~/.vim/autoload/plug.vim` is
missing, the vimrc curls it, then runs once on `VimEnter`:

```vim
PlugInstall --sync | redraw! | source $MYVIMRC
```

So a bare machine with the vimrc in place needs no manual step — start Vim, wait
for the install, and the config reloads itself. To install by hand instead:

```bash
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
  https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

```vim
:PlugInstall
```

## 8. Plugins

22 declarations, one conditional. The authoritative list is the
[vimrc](https://github.com/cforqol/bootstrap/blob/main/hosts/generic/_user/.vimrc).

| Plugin | Purpose |
| --- | --- |
| `junegunn/fzf` | Fuzzy finder engine (binary) |
| `junegunn/fzf.vim` | `:Files`, `:GFiles`, `:Rg`, `:Buffers`, `:BLines`, `:Lines` |
| `vim-airline/vim-airline` | Statusline |
| `vim-airline/vim-airline-themes` | `powerlineish` theme |
| `tpope/vim-vinegar` | netrw enhancement (`-` opens parent dir) |
| `tpope/vim-surround` | Add/change/delete surrounding chars |
| `jiangmiao/auto-pairs` | Auto-close brackets/quotes |
| `kshenoy/vim-signature` | Marks in the sign column |
| `godlygeek/tabular` | `:Tabularize` — must precede `vim-markdown` |
| `preservim/vim-markdown` | Markdown syntax, frontmatter, fenced langs |
| `noahfrederick/vim-hemisu` | Colourscheme; falls back to built-in `desert` |
| `prabirshrestha/vim-lsp` | LSP client (client only — needs a server) |
| `prabirshrestha/vim-lsp-settings` | Server registry, `:LspInstallServer` |
| `preservim/tagbar` | Tag browser sidebar |
| `ludovicchabant/vim-gutentags` | Automatic ctags, cached in `~/.cache/tags` |
| `airblade/vim-rooter` | `cd` to the project root on open |
| `tpope/vim-fugitive` | `:Git` integration |
| `whiteinge/diffconflicts` | Three-way merge conflict resolution |
| `tpope/vim-commentary` | `gcc`, `gc` comment toggling |
| `dhruvasagar/vim-table-mode` | Live table formatting |
| `lervag/vimtex` | LaTeX, lazy via `{ 'for': 'tex' }` |
| `sjl/gundo.vim` | Undo tree — registered only when `has('python3')` |

Two ordering constraints are load-bearing: `tabular` before `vim-markdown`, and
`g:tex_flavor` before `filetype plugin indent on` — otherwise a `.tex` without
`\documentclass` is detected as `plaintex`.

`dense-analysis/ale` sits in the file as a commented-out line. It is not
installed; vim-lsp owns diagnostics.

### Why Hemisu is a plugin

`vim-hemisu` is CC BY-NC 3.0. The bootstrap repo is GPL-3.0, so the theme is
referenced as a plugin rather than vendored. If it fails to load, the vimrc
falls back to `desert` silently.

## 9. Language servers

vim-lsp is a **client only**. It spawns a server as a background job on file
open, over stdio pipes. No server means no LSP features for that filetype —
and no error, unless you notice the airline marker.

**Install a server** — open a file of the target type, then:

```vim
:LspInstallServer
```

Or `<Leader>li`. Detects the filetype, installs the matching server, registers
it. Once per language. `:LspStatus` shows what is running.

Signs are disabled (`g:lsp_signs_enabled = 0`) because the sign column belongs
to `vim-signature`. Diagnostics go to `:LspDiag` and the location list. The
airline error section shows `no-lsp:<filetype>` whenever a buffer has no server
attached — that marker disappearing is the confirmation that a server is live.

### Offline / no-internet use

vim-lsp itself never needs the network. LSP traffic is stdio, not TCP. The only
network step is `:LspInstallServer`, which downloads the server binary.

For a fully offline machine:

1. Install the server on a connected machine (`:LspInstallServer`, or your
   package manager / `pip` / `npm` / `cargo`).
2. Copy the binary over and put it on `PATH`.
3. vim-lsp-settings finds it and registers it — no download attempted.

If `:LspInstallServer` fails offline, that is expected: the server is already
there, so use it.

## 10. Maintenance

```vim
:PlugUpdate      " update plugins
:PlugClean       " remove plugins deleted from the vimrc
:PlugStatus      " what is installed and loaded
```

Pin and restore versions:

```vim
:PlugSnapshot ~/.vim/plugins.lock    " write lock file
:PlugRestore  ~/.vim/plugins.lock    " restore exact versions
```

## 11. Troubleshooting

| Problem | Check |
| --- | --- |
| Plugin not loading | `:PlugStatus`, then `:PlugInstall` |
| `vimrc: rg not found` | Install ripgrep; `:grep`/`:Rg`/`:Files` degraded until then |
| `vimrc: ctags not found` | Install universal-ctags; tagbar and tags disabled |
| `fzf.vim not loaded` on `<Leader>e` | `:PlugInstall`, then retry |
| gundo absent | `:echo has('python3')` → `1`; else use `mbbill/undotree` |
| LSP does nothing | `:LspStatus`; check for `no-lsp:<ft>` in the statusline |
| No diagnostics in the sign column | Expected — signs are off; use `:LspDiag` |
| `:LspInstallServer` fails offline | Expected — install elsewhere, copy onto `PATH` |
| Colours look wrong | `:echo g:colors_name` — `desert` means `hemisu` failed to load |
| Clipboard empty in terminal | Expected — use `<Leader>y` / `<Leader>p`, or `~/.gvimrc` |
| `<Leader>` then `\|` pauses | `timeoutlen=500`; the map waits for a possible continuation |
| `f` then `f` pauses | `ff`/`fd`/`fa` are fold maps and shadow `f{char}` |
| Split resize keys do nothing | `Ctrl-right` needs modified arrows in terminfo |
| Slow startup | `gvim --startuptime /tmp/gvim.log`, inspect plugins |
| Keymap conflict | `:verbose map <key>` |
| Where was an option set? | `:verbose set <option>?` |
| Startup errors | `:messages` |
| Load order | `:scriptnames` |

## 12. Rebuild Checklist

- [ ] Install Vim/gVim **8.2+** (no Lua needed)
- [ ] Verify `:echo has('python3')` returns `1` (for gundo)
- [ ] Install `fzf`, `rg`, `ctags` and put them on `PATH`
- [ ] Deploy the vimrc (`dots apply-all`) and confirm `~/.vimrc` is a symlink
- [ ] Start Vim once — vim-plug bootstraps and runs `:PlugInstall` automatically
- [ ] Verify `:PlugStatus` shows no missing plugins
- [ ] Add `~/.gvimrc` by hand (`clipboard=unnamedplus`) for gVim
- [ ] Run `:LspInstallServer` per language (needs internet once)
- [ ] Confirm `no-lsp:<ft>` clears once a server attaches
