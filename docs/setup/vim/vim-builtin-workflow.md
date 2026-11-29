---
tags: [vim]
---

# Vim Built-in Workflows

Everything on this page works with no plugin. Quickfix and `:grep` use ripgrep
when it is on `PATH` and fall back to system `grep` otherwise; nothing else here
needs an external binary.

Plugin-driven equivalents live in [Plugin usage](vim-plugins.md). Install and
prerequisites: [Vim setup](vim-setup.md).

## 1. Essentials

```
i        insert mode
Esc      normal mode (or jj)
:w       save
:q       quit
:wq      save and quit
:q!      quit without saving
u        undo
Ctrl-r   redo
/word    search
n        next match
N        previous match
gg       top of file
G        bottom of file
0        start of line
$        end of line
dd       delete line
yy       yank line
p        paste
```

## 2. Maps the vimrc adds

These wrap built-in commands. Nothing here is a plugin.

| Map | Expands to | Note |
| --- | --- | --- |
| `jj` | `<Esc>` | Insert mode only |
| `vv` | `^vg_` | Select the current line, keep indent |
| `Q` | `q` | Otherwise enters Ex mode |
| `ff` | `za` | Toggle fold (normal and visual) |
| `fd` | `zd` | Delete fold (normal and visual) |
| `fa` | `zF` | Create fold (normal and visual) |
| `sf` / `sb` | `]s` / `[s` | Next / previous misspelling |
| `s=` | `z=` | Spelling suggestions |
| `<Esc><Esc>` | `:nohlsearch` | Clear the search highlight |
| `Ctrl-right` / `Ctrl-left` | `5<C-w>>` / `5<C-w><` | Widen / narrow a split by 5 |
| `Ctrl-up` / `Ctrl-down` | `5<C-w>+` / `5<C-w>-` | Grow / shrink a split by 5 |

`ff`, `fd`, and `fa` shadow `f{char}` for those three characters. Pressing `f`
then `f` stalls for `timeoutlen` (500 ms) while Vim waits to see whether the
second key is a fold command. That delay is the price of the mapping.

## 3. Search and quickfix

`:grep` is the entry point. When ripgrep is present the vimrc sets:

```vim
set grepprg=rg\ --vimgrep\ --smart-case
set grepformat=%f:%l:%c:%m
```

Two consequences worth knowing:

- **Dotfiles are not searched.** There is no `--hidden`. Add it to `grepprg` if
  you want `.env`, `.github/`, and friends in results.
- **`--smart-case` is on.** An all-lowercase pattern matches case-insensitively;
  any uppercase character makes it case-sensitive.

The vimrc also adds:

```vim
autocmd QuickFixCmdPost grep cwindow
```

so `:grep` opens the quickfix window itself when there are results. `:vimgrep`
does **not** — it fires a different `QuickFixCmdPost` event, so it still needs a
manual `:copen`.

| Command | Fills quickfix | Notes |
| --- | --- | --- |
| `:grep pattern` | Yes | Runs `grepprg` in cwd |
| `:grep pattern src/` | Yes | Restrict to a subdirectory |
| `:grep -tpy pattern` | Yes | ripgrep: Python files only (`rg --type-list`) |
| `:vimgrep /pattern/ **/*.java` | Yes | Built-in, no external tool, slower |
| `:Rg pattern` | No | fzf.vim picker — see [Plugin usage](vim-plugins.md) |
| `:BLines` / `:Lines` | No | Fuzzy buffer search — same page |

Shortcuts: `<Leader>rg` drops you at `:grep ` with a space; `<Leader>rw` greps
the word under the cursor and jumps straight to the results.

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

### Acting on every hit

| Command | Runs on |
| --- | --- |
| `:cdo cmd` | Each entry, line by line |
| `:cfdo cmd` | Each file, once |

Both accept `| update` to write:

```vim
:cdo s/oldName/newName/g | update
:cfdo %s/oldName/newName/g | update
```

Always `:copen` and read the list before `:cfdo`. It is a blind bulk edit over
files you have not looked at.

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

## 4. Jump list and changelist

Every motion that jumps across files or a long distance is recorded: `G`, `gg`,
`/`, `n`, `:tag`, and Enter from the quickfix window.

| Key / command | Action |
| --- | --- |
| `Ctrl-o` | Jump back |
| `Ctrl-i` | Jump forward |
| `g;` | Previous change location |
| `g,` | Next change location |
| `:jumps` | Show the jump list |
| `:changes` | Show the change list |

`:grep` Enter lands you in another file; `Ctrl-o` returns to where you were
without touching the quickfix list. Edited somewhere, scrolled away, forgot
where — `g;` walks back through your own edits, which is usually faster than
undoing and redoing.

## 5. Reindent

| Command | Action |
| --- | --- |
| `gg=G` | Reindent the whole file |
| `=` (visual) | Reindent the selection |
| `==` | Reindent the current line |

The vimrc sets `filetype plugin indent on`, `ts=4`, `sw=4`, `expandtab`, and
`shiftround`, so reindenting converts to 4 spaces and `>>` rounds to a multiple
of `shiftwidth` instead of drifting.

Pasted code with broken indentation → `gg=G`. Added an `if` block by hand and
left the body flat → `==` on the body line.

## 6. Format text

`gq` reflows to `textwidth`. `gw` does the same but leaves the cursor where it
was.

| Command | Action |
| --- | --- |
| `gqap` | Format the current paragraph |
| `gqq` | Format the current line |

When `textwidth` is `0`, Vim formats to the window width, so `gqap` on a wide
terminal still produces long lines. Markdown buffers are the exception — the
vimrc's filetype autocmd sets `textwidth=80`, so `gqap` reflows prose to 80
columns.

## 7. Text objects

Pattern: `[operator][i|a][object]`. `i` is inner, `a` is around (delimiters
included).

| Command | Meaning |
| --- | --- |
| `ciw` | Change inner word |
| `ci"` | Change inside quotes |
| `ci(` / `ci{` | Change inside parens / braces |
| `cit` | Change inside an HTML/XML tag |
| `dat` | Delete around a tag, tag included |
| `yip` / `vip` | Yank / select inner paragraph |
| `di[` | Delete inside brackets |

Cursor inside a string → `ci"` replaces the contents and leaves the quotes.
Editing a function call → `ci(` clears the argument list. HTML or JSX →
`cit` / `dat`.

## 8. `gn` / `gN`

`gn` selects the next match of the last search without moving the cursor there
first. `gN` selects backwards.

The killer combo is `cgn` followed by `.`:

```
/oldName        search
cgn             type newName, Esc
.               repeat on the next match
.               again
```

`dgn` deletes the next match, `ygn` yanks it. This is the fastest local rename
when no language server is attached.

## 9. Bulk editing

| Command | Effect |
| --- | --- |
| `:g/pattern/d` | Delete matching lines |
| `:v/pattern/d` | Delete non-matching lines |
| `:g/pattern/normal @q` | Run a macro on every matching line |
| `:g/^$/d` | Delete blank lines |
| `:%s/\s\+$//e` | Strip trailing whitespace |
| `:argdo %s/a/b/ge \| update` | Substitute across `:args` files |

Keep only errors in a log → `:v/ERROR/d`. Strip trailing whitespace repo-wide →
`:args **/*.py` then `:argdo %s/\s\+$//e | update`. The `e` flag suppresses
"pattern not found" errors, which is what makes it usable across files that do
not all match.

## 10. `Ctrl-x` completion

| Combo | Completes |
| --- | --- |
| `Ctrl-x Ctrl-f` | Filenames — the one you will use most |
| `Ctrl-x Ctrl-l` | Whole lines from the buffer |
| `Ctrl-x Ctrl-o` | Omni — LSP, via `omnifunc=lsp#complete` |
| `Ctrl-x Ctrl-n` | Keywords from the buffer |
| `Ctrl-x Ctrl-k` | Spelling suggestions (`complete+=kspell`) |

Typing an import path or `#include` → `Ctrl-x Ctrl-f`. Repeating boilerplate
struct fields → `Ctrl-x Ctrl-l`. Nothing opens a popup on its own; completion is
always explicit. `Enter` accepts a visible popup and otherwise passes through:

```vim
inoremap <expr> <CR> pumvisible() ? "\<C-y>" : "\<CR>"
```

## 11. Buffers and splits

| Command | Why |
| --- | --- |
| `:bd` | Close the buffer without closing the window |
| `:ls` | List buffers with numbers |
| `:b 3` | Jump to buffer 3 |
| `Ctrl-w o` | Close every other split |
| `Ctrl-w =` | Equalise split sizes |
| `Ctrl-w h/j/k/l` | Move between splits |

`:bd` is the one that matters. `:q` on a quick-look split leaves the buffer
loaded, so it keeps showing up in `:ls` and `:Buffers`; `:bd` removes it.

The vimrc sets `splitright` and `splitbelow`, so `:vs` and `:sp` open where you
expect rather than pushing the current window around. Resizing is on
`Ctrl-right` / `Ctrl-left` / `Ctrl-up` / `Ctrl-down`, 5 units at a time — those
need modified-arrow entries in terminfo, so verify with `Ctrl-v Ctrl-Right` in
insert mode before relying on them.

## 12. Folding

Folds are **manual** (`foldmethod=manual`). Nothing folds automatically, and
there is no `foldlevel` to set — you create folds where you want them.

| Map | Ex command | Action |
| --- | --- | --- |
| `ff` | `za` | Toggle the fold under the cursor |
| `fd` | `zd` | Delete the fold under the cursor |
| `fa` | `zF` | Create a fold over `[count]` lines |
| — | `zf{motion}` | Create a fold over a motion, e.g. `zfap` |
| — | `zD` | Delete folds recursively |
| — | `zE` | Eliminate all folds in the buffer |
| — | `zo` / `zc` | Open / close |
| — | `zR` / `zM` | Open / close all |
| — | `zj` / `zk` | Next / previous fold |

`3fa` folds three lines; `zfip` folds the current paragraph. Because folds are
manual, they survive across sessions: the vimrc saves and restores views
(`~/.vim/view`, with `viewoptions-=options`), so folds are part of the per-file
state that comes back when you reopen it.

The fold text is custom (`NeatFoldText`), rendering the first line, the indent
depth as a fill run, and a right-aligned line count:

```
+-- function parse_config(...)  ------------------------ |  42 lines |
```

Two filetypes override the method: `xml` uses `foldmethod=indent` with
`foldlevelstart=4`, and `json` uses `foldmethod=syntax`. Both set
`foldminlines=0` so single-line blocks fold too.

## 13. Spell

Spell checking is on globally, `en_us`, with seven suggestions:

```vim
set spell
set spelllang=en_us
set spellsuggest=7
set complete+=kspell
```

| Map | Action |
| --- | --- |
| `sf` | Next misspelling (`]s`) |
| `sb` | Previous misspelling (`[s`) |
| `s=` | Suggest replacements (`z=`) |
| `Ctrl-x Ctrl-k` | Spell suggestions during insert completion |

`zg`, `zG`, `zw`, `zW`, `zuw`, `zug`, `zuW`, and `zuG` are mapped to `<Nop>` on
purpose — the spellfile cannot be modified from the keyboard. Add words to it
deliberately, by editing the file, not by accident while typing.

Toggle per buffer with `:setlocal spell!`. Markdown buffers get spell enforced
by the filetype autocmd regardless.

## 14. Line endings

```vim
set fileformats=unix,dos
set fileformat=unix
```

Both formats stay in the detection list. With `unix` alone, a CRLF file is read
as unix and every `\r` shows up as a literal `^M` in the buffer.

To convert the current file in place:

```vim
:FixEOL
```

It strips trailing CRs, sets `fileformat=unix`, and writes. It refuses — with
`FixEOL: cannot write here` — when the buffer is read-only, unmodifiable, or the
path is not writable.
