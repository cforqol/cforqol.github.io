---
tags: [vim]
---

# Vim Project Workflow

How I move around a project: opening files, jumping to definitions, walking
results, and getting back. Companion to [Vim setup](vim-setup.md); every map
here comes from the
[vimrc](https://github.com/cforqol/bootstrap/blob/main/hosts/generic/_user/.vimrc).

Plugin commands: [Plugin usage](vim-plugins.md).
Quickfix, text objects, and folds: [Built-in workflows](vim-builtin-workflow.md).

## 1. Where am I

`vim-rooter` `cd`s to the project root when a file opens. That one behaviour is
what makes every relative command on this page work — `:Files`, `:GFiles`,
`:grep`, `:tag`, and ctags all run from the top of the tree without you typing
`cd` first.

```vim
let g:project_markers = ['.git', 'pom.xml', 'build.gradle', 'package.json',
      \ 'Cargo.toml', 'go.mod', 'pyproject.toml', 'Makefile']
let g:rooter_patterns     = g:project_markers
let g:rooter_silent_chdir = 1
```

The first directory walking upward that contains one of those markers becomes
cwd. Silent means no message — check with `:pwd` if results look wrong. No marker
anywhere means cwd stays wherever you launched Vim, and every search is scoped
to that instead.

One interaction to know: netrw is configured with `g:netrw_keepdir = 0`, so
browsing directories moves cwd with it. Opening a file from netrw fires rooter
again and cwd snaps back to the project root. See
[netrw](vim-netrw-file-explorer.md).

## 2. Quick decision table

| I want to… | Use |
| --- | --- |
| Open a file by name | `<Leader>e` — `:GFiles` in a repo, `:Files` otherwise |
| Open a file you haven't committed yet | `:Files` |
| Switch to a file already open | `:Buffers` |
| Find a line in this file | `:BLines` |
| Find a line in any open buffer | `:Lines` |
| Jump to a definition | `gd` (needs a server) |
| See every use of a symbol | `gr` |
| Jump to a type's definition | `gy` |
| Jump to an implementation | `gi` |
| Read the docs for a symbol | `K` |
| Find a symbol by name, project-wide | `<Leader>ss` |
| List symbols in this file | `<Leader>ds` |
| Outline the file in a sidebar | `<Leader>t` (tagbar) |
| Jump to a ctags tag | `Ctrl-]`, `:tag`, `:tselect` |
| Search text, act on results | `:grep` — opens quickfix itself |
| Search text, explore interactively | `:Rg` |
| Go back where I came from | `Ctrl-o` |
| Go forward again | `Ctrl-i` |
| Return to my last edit | `g;` |
| Browse this file's directory | `-` |
| Open the path under the cursor | `gf` |
| Jump to a mark | `` `a `` |
| Close a buffer, keep the window | `:bd` |
| Close every other split | `Ctrl-w o` |

## 3. Scenarios

### 3.1 "I know the filename, not the path"

```
<Leader>e
```

`FindFiles` checks cwd for a `.git` and runs `:GFiles` if it finds one, `:Files`
if not. Since rooter has already moved cwd to the project root, that means
tracked files only inside a repo — no `node_modules`, `build`, or `.venv` in the
results.

`:Files` is the wider net, but not by as much as it looks. It runs
`rg --files`, which respects `.gitignore` and skips hidden paths, so it picks up
files you have created but not committed yet — the ones `:GFiles` misses — while
still excluding everything git ignores.

Neither picker shows ignored files. For those, from a shell:

```bash
rg --files --no-ignore --hidden
```

Either picker: `Enter` opens in the current window, `Ctrl-v` vertical split,
`Ctrl-x` horizontal split, `Ctrl-t` new tab.

### 3.2 "I was just in that file, where did it go?"

```
:Buffers
```

Small, already-loaded list — usually faster than `:Files`.

Adjacent: `:BLines` searches lines in this buffer, `:Lines` searches lines across
every open buffer. `:Lines` is the underrated one — when you remember the comment
but not the file, it finds it.

### 3.3 "I'm on a symbol, take me to its definition"

```
gd          definition
gr          references
gy          type definition
gi          implementation
K           hover
```

All five are **buffer-local**, mapped on `User lsp_buffer_enabled`. In a buffer
with no language server attached they do not exist, and `gd` falls back to Vim's
built-in "go to local declaration". `Ctrl-o` returns.

If they do nothing at all, look for `no-lsp:<filetype>` in the airline error
section — that means the filetype is recognised but no server is running for it.
`:LspStatus` confirms.

### 3.4 "I know the symbol name, not the file"

```
<Leader>ss      workspace symbols — project-wide
<Leader>ds      document symbols — this file only
```

Type `parseConfig`, get every match with file and line. Works in any language
with a running server; no ctags involved.

Without a server, `:Tags` (ctags, built by gutentags) does the same job one step
worse, and `<Leader>t` gives you the tagbar outline for the current file.

### 3.5 "Find every place this string appears"

Explore interactively:

```
:Rg someString
```

Act on a list:

```
:grep someString
```

`:grep` opens the quickfix window itself — the vimrc hooks
`QuickFixCmdPost grep cwindow`. No `:copen` needed. `:cnext`/`:cprev` walk the
hits, `Enter` in the quickfix window jumps.

Dotfiles are **not** searched: `grepprg` is `rg --vimgrep --smart-case` with no
`--hidden`.

Restrict by filetype when you know it:

```
:grep -tpy "TODO" src/
:grep -tjs "deprecated" frontend/
```

Rule: **exploring → `:Rg`. Acting → `:grep`.** For the bulk-edit side of this
(`:cdo`, `:cfdo`), see [Built-in workflows §3](vim-builtin-workflow.md#3-search-and-quickfix).

### 3.6 "Take me back"

Three separate histories:

| Key | History | Typical trigger |
| --- | --- | --- |
| `Ctrl-o` / `Ctrl-i` | Jump list | `G`, `gg`, `/`, `:tag`, Enter from quickfix |
| `g;` / `g,` | Changelist | Back to where you last edited |
| `:colder` / `:cnewer` | Quickfix history | A previous `:grep` result set |

They are not interchangeable. `Ctrl-o` returns to the file you came from; `g;`
returns to the spot you edited. Full detail in
[Built-in workflows §4](vim-builtin-workflow.md#4-jump-list-and-changelist).

### 3.7 "Browse the directory manually"

```
-               netrw at this file's directory
```

Inside netrw: `<Enter>` expands a directory in tree style, `-` goes up, `f` and
`F` hand off to fzf, `:Lexplore -25` gives you a 25-column sidebar that stays
open. Full walkthrough: [netrw](vim-netrw-file-explorer.md).

### 3.8 "Open the file whose path is under my cursor"

```
gf
```

Works for imports, includes, `require()` paths, and most string literals that
look like paths. `Ctrl-o` returns.

If it can't find the file, check `:set path?`. For project-local paths,
`:set path+=.,**` makes `gf` search the whole tree — worth adding to the vimrc if
you use it often.

### 3.9 "Split it, don't replace my view"

| Context | Keys |
| --- | --- |
| Any fzf picker | `Ctrl-v` vertical, `Ctrl-x` horizontal, `Ctrl-t` tab |
| netrw | `o` horizontal, `v` vertical, `t` tab, `P` previous window |

### 3.10 "Close this without losing my layout"

| Command | Effect |
| --- | --- |
| `:bd` | Remove the buffer, keep the window |
| `:bw` | Remove and wipe it — frees memory, loses undo |
| `:q` | Close the window, buffer stays loaded |
| `Ctrl-w o` | Close every other split |
| `Ctrl-w =` | Equalise split sizes |

`:q` on a quick-look split leaves the buffer loaded, so it keeps showing up in
`:Buffers`. `:bd` is the one you want.

### 3.11 "Navigate between splits"

| Key | Direction |
| --- | --- |
| `Ctrl-w h/j/k/l` | Left / down / up / right |
| `Ctrl-w w` | Next split |
| `Ctrl-w p` | Previous split |
| `Ctrl-w H/J/K/L` | Move the split itself |

Resizing is already on `Ctrl-right` / `Ctrl-left` / `Ctrl-up` / `Ctrl-down`, five
units per press. Those need modified-arrow entries in terminfo — verify with
`Ctrl-v Ctrl-Right` in insert mode.

## 4. What is already mapped

The vimrc covers this page's territory. Nothing here needs adding; the full index
is in [Plugin usage §1](vim-plugins.md#1-map-index).

| Map | Does |
| --- | --- |
| `<Leader>e` | `:FindFiles` — GFiles in a repo, Files otherwise |
| `<Leader>rg` | `:grep` with a space, ready for a pattern |
| `<Leader>rw` | `:grep` the word under the cursor |
| `<Leader>t` | Tagbar toggle |
| `<Leader>li` | `:LspInstallServer` for this filetype |
| `gd` `gy` `gi` `gr` `K` | LSP jumps, buffer-local |
| `<Leader>ss` `<Leader>ds` | Workspace / document symbols |
| `<Leader>rn` `<Leader>ca` | Rename, code action |
| `-` | netrw at the current file's directory |
| `vv` | Select the current line |
| `<Esc><Esc>` | Clear search highlight |

One thing that genuinely is missing: quickfix walkers. If you want them, they are
four lines in the vimrc:

```vim
nnoremap <silent> ]q :cnext<CR>
nnoremap <silent> [q :cprev<CR>
nnoremap <silent> ]Q :clast<CR>
nnoremap <silent> [Q :cfirst<CR>
```

Or install `tpope/vim-unimpaired` and get `]q`/`[q` plus a hundred other pairs.

## 5. Rules of thumb

- **Know the name → `<Leader>e`. Know the symbol → `<Leader>ss`. Know the text →
  `:Rg` or `:grep`.**
- **Exploring → `:Rg`. Acting on results → `:grep`, then `:cfdo`.**
- **`Ctrl-o` is "where I came from". `g;` is "where I last edited". Not the same
  key, not the same list.**
- **`:bd` closes a buffer, `:q` closes a window.**
- **Open from the picker into a split (`Ctrl-v`/`Ctrl-x`) rather than navigating
  away — you keep both views.**
- **Before a project-wide rename, `:copen` and read the list. `:cfdo` is blind.**
- **If a jump does nothing, check `no-lsp:<ft>` in the statusline before
  suspecting the mapping.**
  
