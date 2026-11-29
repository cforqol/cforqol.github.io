---
tags: [vim, netrw, fzf]
---

# Vim's Built-in File Explorer (netrw) with fzf

Using netrw for structural browsing and fzf for rapid file searching — including
how the two stay scoped to the right directory.

Config lives in the
[vimrc](https://github.com/cforqol/bootstrap/blob/main/hosts/generic/_user/.vimrc).
Where this page disagrees with it, the vimrc wins.

## Prerequisites

- Vim 8.2+ — netrw ships with Vim, nothing to install
- `fzf` binary on `PATH`
- `junegunn/fzf.vim` (pulled in by `junegunn/fzf`)
- `tpope/vim-vinegar` for `-`
- `ripgrep` — `:Files` uses `rg --files` as its source, and `:Rg` needs it

## Why it's built this way

A strict division of labour: **netrw browses**, **fzf searches**. netrw answers
"what is in this project and how is it arranged"; fzf answers "open the file
called X" without you knowing where X lives.

I rejected NERDTree — netrw already does the job, and keeping it built-in means
one less plugin to install and keep current. I rejected replacing netrw entirely
with fzf, because fzf is useless at showing the spatial relationship between
directories. I rejected netrw alone, because scrolling a deep tree with `j` and
`k` to find one file is painfully slow.

Browse to orient, then fuzzy-find to move.

## Configuration

Four settings decide the behaviour. Three come from the vimrc, one from vinegar.

| Setting | Value | Source | Effect |
| --- | --- | --- | --- |
| `g:netrw_liststyle` | `3` | vimrc | Tree view — `<Enter>` expands directories inline |
| `g:netrw_keepdir` | `0` | vimrc | Vim's cwd **follows** the browsing directory |
| `g:netrw_banner` | `0` | vinegar | No help banner at the top of the buffer |
| `g:netrw_browse_split` | unset → `0` | netrw default | `<Enter>` on a file **reuses the netrw window** |

```vim
let g:netrw_liststyle = 3
let g:netrw_keepdir  = 0
```

`netrw_keepdir` is the one worth understanding. At its default of `1`, Vim's
current directory is immune to browsing — you can walk the tree without anything
else noticing. At `0`, every directory you enter in netrw becomes Vim's cwd. That
is what makes `f` and `F` below search the directory you are looking at instead
of the one you started in.

The cost: `:grep`, `:Files`, and `:GFiles` all follow the browsing directory
while netrw is open. See [Gotchas](#gotchas).

`g:netrw_browse_split` is **not** set. Opening a file from netrw therefore
replaces the explorer buffer rather than splitting. `set hidden` is on, so the
netrw buffer stays loaded and `:b` returns to it.

### Hiding dotfiles

Not hidden. Vinegar only appends its dotfile pattern to `g:netrw_list_hide` when
your own setting already ends with it, so hiding is opt-in:

```vim
let g:netrw_list_hide = '\(^\|\s\s\)\zs\.\S\+'
```

Add that to the vimrc if you want `.git`, `.github`, and friends out of the tree.
With it in place, `gh` toggles the effect and `a` cycles the three display modes.

## Browsing

| Key | Action |
| --- | --- |
| `<Enter>` on a directory | Expand or collapse inline (tree style only) |
| `<Enter>` on a file | Open it, replacing the netrw window |
| `o` / `v` / `t` | Open the file in a horizontal split, vertical split, or tab |
| `P` | Open in the previous window, leaving the explorer intact |
| `-` | Go to the parent directory (vinegar) |
| `i` | Cycle list style: thin, long, wide, tree |
| `I` | Toggle the banner (off by default here) |
| `a` | Cycle display: all files, hide matches, show only matches |
| `gh` | Toggle hiding of dotfiles |
| `cd` | Make the directory under the cursor Vim's cwd |
| `d` / `%` | Create a directory / file |
| `R` / `D` | Rename / delete the entry under the cursor |
| `:q` | Close the explorer |

`q` on its own is **not** a netrw map — pressing it starts recording a macro.
Close with `:q`, or `:bd` to remove the buffer.

`cd` used to be `c`; netrw renamed it to free `c` for the buffer-list maps. If
`c` does nothing, that is why.

`o`, `v`, `t`, and `P` are netrw's own maps and are the answer to the
`browse_split = 0` default — use one of them when you want to keep the tree
open next to the file.

### Vinegar adds

| Key | Action |
| --- | --- |
| `-` | Open the parent of the current file or directory |
| `~` | Jump to `~/` |
| `.` | Drop the selected path(s) onto the command line |
| `y.` | Yank absolute path(s) of the selection |
| `!` | Run a shell command against the selection |
| `Ctrl-r Ctrl-f` | Insert the selected relative path on the command line |

`-` also works outside netrw: from any file, it opens that file's directory.

### A persistent sidebar

For a tree that stays open while you edit, use netrw's own `:Lexplore` rather
than a split:

```vim
:Lexplore -25     " left-hand explorer, 25 columns
:Lexplore         " toggle it open and closed
:Lexplore!        " open on the right-hand side instead
```

The optional count follows `g:netrw_winsize` rules: **negative means columns**,
**positive means a percentage of the current window**, and zero makes a normal
split. So `:Lexplore 25` is 25% of the window, not 25 columns.

`:Lexplore` is exempt from `g:netrw_browse_split` — files open in the window you
came from, and the explorer stays put. This is the closest thing to a NERDTree
sidebar without installing one.

## fzf integration

Two buffer-local maps, active only inside a netrw buffer:

```vim
autocmd FileType netrw nnoremap <buffer> f :Files<CR>
autocmd FileType netrw nnoremap <buffer> F :GFiles<CR>
```

| Map | Command | Searches |
| --- | --- | --- |
| `f` | `:Files` | Every file under cwd (`rg --files`) |
| `F` | `:GFiles` | Git-tracked files under cwd (`git ls-files`) |

Neither passes `%`, so both are scoped by **Vim's cwd** — and because
`netrw_keepdir = 0`, that is the directory you are currently browsing. Walk into
`src/components/`, press `f`, and you search `src/components/`.

From a normal file buffer, use `<Leader>e` instead:

| Map | Command | Searches |
| --- | --- | --- |
| `<Leader>e` | `:FindFiles` | `:GFiles` if cwd has a `.git`, else `:Files` |

`vim-rooter` has already `cd`'d to the project root by the time you are in a
file buffer, so `<Leader>e` searches the whole repository. That is the
project-wide counterpart to the directory-scoped `f` and `F`.

The whole workflow in three keystrokes: `-` up to the project root, `f` to
fuzzy-find a file, `<Leader>e` when you want repo-wide scope.

## Gotchas

!!! warning "Opening a file replaces the explorer"
    `g:netrw_browse_split` is unset, so it defaults to `0`: `<Enter>` reuses the
    netrw window and the tree disappears. Use `o`, `v`, or `t` to split, `P` to
    open in the previous window, or `:Lexplore` for a sidebar that stays.

!!! warning "Browsing changes Vim's working directory"
    `netrw_keepdir = 0` means every directory you enter becomes cwd. Anything
    cwd-relative — `:grep`, `:Files`, `:GFiles`, `:tag` — narrows to that
    directory. Press `-` back up, or switch to a file buffer where rooter resets
    cwd to the project root.

!!! warning "Tree style is required for inline expansion"
    In thin, long, or wide views, `<Enter>` on a directory replaces the buffer
    with that directory's contents. Only `netrw_liststyle = 3` expands inline.
    Press `i` to cycle styles and check.

## If it breaks

| Symptom | Cause | Fix |
| --- | --- | --- |
| `<Enter>` on a file closes the explorer | `browse_split` defaults to `0` | `o` / `v` / `t` to split, `P` for the previous window, or `:Lexplore` |
| `<Enter>` on a directory opens a new buffer instead of expanding | Not in tree style | Press `i` until the tree appears; check `:echo g:netrw_liststyle` |
| `f` searches only the current subdirectory | Working as designed — `netrw_keepdir = 0` | `-` up first, or `<Leader>e` from a file buffer |
| `F` lists nothing | Not in a git repo, or cwd is outside it | `:GFiles` runs `git ls-files`; use `f` instead |
| `q` starts recording a macro | `q` is not a netrw map | `:q` to close, `:bd` to drop the buffer |
| `c` does nothing | The map is `cd`, renamed from `c` | Press `cd` |
| `-` does nothing | vim-vinegar not loaded | `:PlugStatus`, then `:PlugInstall` |
| No banner | Expected — vinegar sets `netrw_banner = 0` | `let g:netrw_banner = 1` in the vimrc, before plugins load |
| Dotfiles clutter the tree | Hiding is opt-in under vinegar | Add `g:netrw_list_hide` as shown above |
| `f` and `F` do nothing in the tree | Mappings are buffer-local and only apply in a netrw buffer | Check `:set filetype?` — should be `netrw` |
