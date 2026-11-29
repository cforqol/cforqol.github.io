---
tags: [vim]
---

# Vim Editing

Changing text once you are in the right place: text objects, folds, reindenting,
bulk edits, spelling. Everything here works with no plugin.

Getting to the right place first: [Navigation](vim-navigation.md).
Per-plugin commands: [Plugin usage](vim-plugins.md).
Install and prerequisites: [Vim setup](vim-setup.md).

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

`ff`, `fd`, and `fa` shadow `f{char}` for those three characters. Pressing `f`
then `f` stalls for `timeoutlen` (500 ms) while Vim waits to see whether the
second key is a fold command. That delay is the price of the mapping.

Window resizing lives in [Navigation §7](vim-navigation.md#7-buffers-splits-and-windows).

## 3. Text objects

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

## 4. Reindent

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

## 5. Format text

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

## 6. `gn` / `gN`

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

## 7. Bulk editing

| Command | Effect |
| --- | --- |
| `:g/pattern/d` | Delete matching lines |
| `:v/pattern/d` | Delete non-matching lines |
| `:g/pattern/normal @q` | Run a macro on every matching line |
| `:g/^$/d` | Delete blank lines |
| `:%s/\s\+$//e` | Strip trailing whitespace |
| `:cdo cmd` | Run cmd on each quickfix entry |
| `:cfdo cmd` | Run cmd once per file in the quickfix list |
| `:argdo %s/a/b/ge \| update` | Substitute across `:args` files |

Keep only errors in a log → `:v/ERROR/d`. Strip trailing whitespace repo-wide →
`:args **/*.py` then `:argdo %s/\s\+$//e | update`. The `e` flag suppresses
"pattern not found" errors, which is what makes it usable across files that do
not all match.

`:cdo` and `:cfdo` both accept `| update` to write:

```vim
:cdo s/oldName/newName/g | update
:cfdo %s/oldName/newName/g | update
```

Always `:copen` and read the list first — it is a blind bulk edit over files you
have not looked at. Building the list is [Navigation §5](vim-navigation.md#5-search-and-quickfix).

## 8. Completion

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

## 9. Folding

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

## 10. Spell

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

## 11. Line endings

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
