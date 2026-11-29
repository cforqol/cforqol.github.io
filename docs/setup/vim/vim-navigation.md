---
tags: [vim]
---

# Vim Navigation

How I get to a file, a symbol, a search hit, or back where I was. Every map here
comes from the
[vimrc](https://github.com/cforqol/bootstrap/blob/main/hosts/generic/_user/.vimrc).

Changing text once you are there: [Editing](vim-editing.md).
The file browser in depth: [netrw](vim-netrw-file-explorer.md).
Install and plugin inventory: [Vim setup](vim-setup.md).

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
again and cwd snaps back to the project root.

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

## 3. Open a file

### By name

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

### By path under the cursor

```
gf
```

Opens whatever path is under the cursor. Works for imports, includes,
`require()` paths, and most string literals that look like paths. `Ctrl-o`
returns.

If it can't find the file, check `:set path?`. For project-local paths,
`:set path+=.,**` makes `gf` search the whole tree — worth adding to the vimrc if
you use it often.

### By browsing

```
-               netrw at this file's directory
```

`<Enter>` expands a directory in tree style, `-` goes up, `f` and `F` hand off to
fzf, `:Lexplore -25` gives you a 25-column sidebar that stays open. Full
walkthrough: [netrw](vim-netrw-file-explorer.md).

## 4. Jump to a symbol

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

By name instead of by cursor position:

```
<Leader>ss      workspace symbols — project-wide
<Leader>ds      document symbols — this file only
```

Type `parseConfig`, get every match with file and line. Works in any language
with a running server; no ctags involved.

Without a server, `:Tags` (ctags, built by gutentags) does the same job one step
worse, and `<Leader>t` gives you the tagbar outline for the current file.

## 5. Search and quickfix

The one-screen flag reference is [Native Vim Search](../../quickstarts/vimgrep.md).

Explore interactively:

```
:Rg someString
```

Act on a list:

```
:grep someString
```

`:grep` opens the quickfix window itself — the vimrc hooks
`QuickFixCmdPost grep cwindow`. No `:copen` needed. `:vimgrep` does **not** — it
fires a different `QuickFixCmdPost` event, so it still needs a manual `:copen`.

Dotfiles are **not** searched: `grepprg` is `rg --vimgrep --smart-case` with no
`--hidden`.

| Command | Fills quickfix | Notes |
| --- | --- | --- |
| `:grep pattern` | Yes | Runs `grepprg` in cwd |
| `:grep pattern src/` | Yes | Restrict to a subdirectory |
| `:grep -tpy pattern` | Yes | ripgrep: Python files only (`rg --type-list`) |
| `:vimgrep /pattern/ **/*.java` | Yes | Built-in, no external tool, slower |
| `:Rg pattern` | No | fzf.vim picker |
| `:BLines` / `:Lines` | No | Fuzzy buffer search |

Shortcuts: `<Leader>rg` drops you at `:grep ` with a space; `<Leader>rw` greps
the word under the cursor.

### Navigating results

| Command | Action |
| --- | --- |
| `:copen` / `:cclose` | Open / close the quickfix window |
| `:cwindow` | Open only if the list is non-empty |
| `:cnext` / `:cprev` | Next / previous hit |
| `:cfirst` / `:clast` | First / last hit |
| `:cc 5` | Jump to hit 5 |
| `:clist` | Print every hit |
| `:colder` / `:cnewer` | Back / forward through previous lists |

`]q` and `[q` are **not** built in and the vimrc does not map them. Either add
`tpope/vim-unimpaired` or map them yourself.

### Workflows

- **Where is X defined?** `:grep def parse_config` → Enter on a hit.
- **Every reference before changing it.** `:grep -F get_user_id` — `-F` is
  `--fixed-strings`, so regex metacharacters in the identifier are literal.
- **Project-wide rename without LSP.** `:grep -F oldName` → review → `:cfdo
  %s/oldName/newName/g | update`. Prefer `:LspRename` when a server is attached.
- **One subtree only.** `:grep -tpy TODO src/api/` — `-t` filters by filetype
  (`py`, `js`, `ts`, `rust`, `go`, `java`, `c`, `cpp`, `sh`, `md`, …).
- **Which files touch a config key?** `:grep -F DATABASE_URL`.
- **Exploring vs acting.** `:Rg` for browsing, `:grep` for a list you intend to
  act on.
- **Back to the previous search.** `:colder`.

Rule: **exploring → `:Rg`. Acting → `:grep`.** The bulk-edit side of acting
(`:cdo`, `:cfdo`, `:g`) is in [Editing §7](vim-editing.md#7-bulk-editing).

## 6. Jump list and changelist

Three separate histories, none of which is the other:

| Key | History | Typical trigger |
| --- | --- | --- |
| `Ctrl-o` / `Ctrl-i` | Jump list | `G`, `gg`, `/`, `:tag`, Enter from quickfix |
| `g;` / `g,` | Changelist | Back to where you last edited |
| `:colder` / `:cnewer` | Quickfix history | A previous `:grep` result set |

| Key / command | Action |
| --- | --- |
| `Ctrl-o` | Jump back |
| `Ctrl-i` | Jump forward |
| `g;` | Previous change location |
| `g,` | Next change location |
| `:jumps` | Show the jump list |
| `:changes` | Show the change list |

`Ctrl-o` returns to the file you came from; `g;` returns to the spot you edited.
Scenario: `:grep` Enter lands you in another file, you edit a method, then scroll
away. `g;` gets you back to the edit; `Ctrl-o` gets you back to where the search
started. Not the same key, not the same list.

## 7. Buffers, splits, and windows

| Command | Effect |
| --- | --- |
| `:bd` | Remove the buffer, keep the window |
| `:bw` | Remove and wipe it — frees memory, loses undo |
| `:ls` | List buffers with numbers |
| `:b 3` | Jump to buffer 3 |
| `:q` | Close the window, buffer stays loaded |
| `Ctrl-w o` | Close every other split |
| `Ctrl-w =` | Equalise split sizes |

`:q` on a quick-look split leaves the buffer loaded, so it keeps showing up in
`:Buffers` and `:ls`. `:bd` is the one you want.

The vimrc sets `splitright` and `splitbelow`, so `:vs` and `:sp` open where you
expect rather than pushing the current window around.

| Key | Direction |
| --- | --- |
| `Ctrl-w h/j/k/l` | Left / down / up / right |
| `Ctrl-w w` | Next split |
| `Ctrl-w p` | Previous split |
| `Ctrl-w H/J/K/L` | Move the split itself |
| `Ctrl-right` / `Ctrl-left` | Widen / narrow by 5 |
| `Ctrl-up` / `Ctrl-down` | Grow / shrink by 5 |

The resize keys need modified-arrow entries in terminfo — verify with
`Ctrl-v Ctrl-Right` in insert mode before relying on them.

From any picker, open straight into a split rather than replacing your view:
`Ctrl-v` vertical, `Ctrl-x` horizontal, `Ctrl-t` tab. From netrw it is `o`, `v`,
`t`, or `P`.

## 8. What is already mapped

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

## 9. Rules of thumb

- **Know the name → `<Leader>e`. Know the symbol → `<Leader>ss`. Know the text →
  `:Rg` or `:grep`.**
- **Exploring → `:Rg`. Acting on results → `:grep`, then `:cfdo`.**
- **`Ctrl-o` is "where I came from". `g;` is "where I last edited".**
- **`:bd` closes a buffer, `:q` closes a window.**
- **Open from the picker into a split (`Ctrl-v`/`Ctrl-x`) rather than navigating
  away — you keep both views.**
- **Before a project-wide rename, `:copen` and read the list. `:cfdo` is blind.**
- **If a jump does nothing, check `no-lsp:<ft>` in the statusline before
  suspecting the mapping.**
