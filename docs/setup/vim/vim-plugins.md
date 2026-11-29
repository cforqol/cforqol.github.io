---
tags: [vim]
---

# Vim Plugin Usage

What each plugin in the vimrc does, what the vimrc configures for it, and what
it maps. Plugin defaults are noted separately from maps the vimrc adds — when
the two disagree, the vimrc wins.

Install and prerequisites: [Vim setup](vim-setup.md).
Plugin-free workflows: [Built-in workflows](vim-builtin-workflow.md).

## 1. Map index

Every map the vimrc adds, in one place. Leader is `\`.

| Map | Plugin | Action |
| --- | --- | --- |
| `<Leader>e` | fzf.vim | `:GFiles` in a repo, `:Files` otherwise |
| `<Leader>rg` | built-in + rg | `:grep` with a space, ready for a pattern |
| `<Leader>rw` | built-in + rg | `:grep` the word under the cursor, opens quickfix |
| `<Leader>t` | tagbar | Toggle the tag sidebar |
| `<Leader>g` | gundo | Toggle the undo tree (only with `+python3`) |
| `<Leader>li` | vim-lsp-settings | `:LspInstallServer` for the current filetype |
| `<Leader>ss` | vim-lsp | Workspace symbols (buffer-local) |
| `<Leader>ds` | vim-lsp | Document symbols (buffer-local) |
| `<Leader>rn` | vim-lsp | Rename symbol (buffer-local) |
| `<Leader>ca` | vim-lsp | Code action (buffer-local) |
| `gd` `gy` `gi` `gr` `K` | vim-lsp | Definition, type, implementation, references, hover (buffer-local) |
| `<Leader>dc` | diffconflicts | Resolve a merge conflict |
| `<Leader>\|` | vim-table-mode | Toggle table mode |
| `f` / `F` | fzf.vim | `:Files` / `:GFiles` inside a netrw buffer |
| `<Leader>y` `<Leader>Y` | built-in | Yank to the system clipboard, or the whole file |
| `<Leader>p` `<Leader>P` | built-in | Paste from the system clipboard |

## 2. Fuzzy finding — fzf + fzf.vim

`fzf` is the engine (a binary, not a plugin); `fzf.vim` is the Vim layer.

The vimrc sets the file source to ripgrep:

```vim
let $FZF_DEFAULT_COMMAND = 'rg --files'
```

so `:Files` respects `.gitignore` and skips hidden paths by default.

| Command | Source |
| --- | --- |
| `:Files` | Files under cwd, minus gitignored and hidden paths |
| `:GFiles` | Git-tracked only (reads the index) |
| `:Rg pattern` | Live ripgrep search, interactive picker |
| `:Buffers` | Open buffers |
| `:BLines` / `:Lines` | Lines in the current / all open buffers |
| `:History` | Recently opened files |

`<Leader>e` picks the right one automatically:

```vim
function! s:FindFiles() abort
  if exists(':GFiles') != 2
    echomsg 'fzf.vim not loaded — run :PlugInstall'
    return
  endif
  if !empty(globpath(getcwd(), '.git'))
    GFiles
  else
    Files
  endif
endfunction
```

In a repo it searches tracked files only, so build output and vendored trees stay
out of the results. Outside a repo it falls back to every file ripgrep will list.

`fzf` is not checked at load time. If the binary is missing, `:Files` fails on
first use rather than at startup.

## 3. File browsing — netrw + vim-vinegar

netrw is built into Vim; vinegar makes it pleasant. The vimrc configures:

```vim
let g:netrw_liststyle = 3      " tree view
let g:netrw_keepdir  = 0       " cwd tracks the browsing directory
```

and adds two buffer-local maps so browsing can hand off to fuzzy finding:

| Map | Action |
| --- | --- |
| `f` | `:Files` |
| `F` | `:GFiles` |

`netrw_keepdir` is what decides the scope of those two maps. At `0`, Vim's cwd
follows the directory you are browsing — walk into `src/components/`, press `f`,
and you search `src/components/`. The default of `1` pins cwd to wherever you
started, so the picker would search the whole project no matter what the tree is
showing. Either behaviour is defensible; this setup scopes the search to what you
are looking at.

The cost is that `:grep`, `:Files`, `:GFiles`, and `:tag` also follow the
browsing directory while netrw is open. Opening a file resets cwd to the project
root via vim-rooter.

Vinegar also sets `g:netrw_banner = 0`, so there is no help banner at the top of
the buffer — press `I` to bring it back. It does not hide dotfiles; that is
opt-in with `g:netrw_list_hide`.

Full walkthrough: [netrw](vim-netrw-file-explorer.md).

## 4. Project root and tags — rooter, gutentags, tagbar

### vim-rooter

`cd`s to the project root when a file opens, so `:grep`, `:Files`, and ctags all
work from the top of the tree without manual `cd`.

```vim
let g:project_markers = ['.git', 'pom.xml', 'build.gradle', 'package.json',
      \ 'Cargo.toml', 'go.mod', 'pyproject.toml', 'Makefile']
let g:rooter_patterns     = g:project_markers
let g:rooter_silent_chdir = 1
```

Silent means no message on chdir — worth knowing, because it is easy to be
surprised that Vim's cwd is not where you launched it.

### vim-gutentags

Generates and updates `tags` in the background on save. Cache lives outside the
repo so nothing gets committed:

```vim
let g:gutentags_cache_dir = expand('~/.cache/tags')
let g:gutentags_ctags_exclude = ['*.min.js', '*.min.css', '*.lock',
      \ 'node_modules', 'target', 'build', 'dist', 'vendor', '.git']
let g:gutentags_ctags_extra_args = ['--fields=+niazS', '--extras=+q']
```

`--extras=+q` adds qualified tags, which is what makes `:tag Foo.bar` work in
object-oriented languages.

If `ctags` is not on `PATH`, the vimrc disables the plugin and says so at
startup rather than failing on every save.

### tagbar

`<Leader>t` toggles it. Configured with `width=30`, `sort=0` (definition order,
not alphabetical), and `autofocus=1` — the cursor jumps into the sidebar when it
opens, so `j`/`k` navigate tags immediately.

Tagbar needs ctags and reads the same tag data gutentags produces.

## 5. Language servers — vim-lsp + vim-lsp-settings

vim-lsp is the client. vim-lsp-settings supplies the server registry and
`:LspInstallServer`. Neither ships a server.

### Configuration

```vim
let g:lsp_diagnostics_enabled = empty(globpath(&rtp, 'autoload/ale.vim')) ? 1 : 0
let g:lsp_document_highlight_enabled = 0
let g:lsp_signs_enabled              = 0
let g:lsp_inlay_hints_enabled        = 0
let g:lsp_log_file                   = ''
```

The first line is a trap worth reading twice: **if ALE is ever installed, LSP
diagnostics switch off.** The vimrc assumes vim-lsp owns diagnostics and treats
the presence of ALE as a signal to stand down. Since ALE is commented out, this
evaluates to `1` today — but installing ALE silently removes LSP diagnostics.

Signs are off because the sign column belongs to `vim-signature`. Inlay hints
are off. The log is off.

### Buffer-local maps

Applied on `User lsp_buffer_enabled`, so they cost nothing in a buffer with no
server:

| Map | Action |
| --- | --- |
| `gd` | Definition |
| `gy` | Type definition |
| `gi` | Implementation |
| `gr` | References |
| `K` | Hover |
| `<Leader>ss` | Workspace symbols |
| `<Leader>ds` | Document symbols |
| `<Leader>rn` | Rename |
| `<Leader>ca` | Code action |

`gd`, `gr`, and `K` shadow built-in commands; that shadowing only exists inside
a buffer with a server attached.

### Completion

```vim
setlocal omnifunc=lsp#complete
```

Trigger with `Ctrl-x Ctrl-o`. Nothing opens a popup automatically. The vimrc
maps `Enter` in insert mode to accept a visible popup and otherwise pass
through:

```vim
inoremap <expr> <CR> pumvisible() ? "\<C-y>" : "\<CR>"
```

### No-server indicator

`s:LspCheck` runs on `FileType` and sets `b:lsp_missing` when no server is
allowed for the buffer. Airline renders it:

```vim
let g:airline_section_error = '%{get(b:, "lsp_missing", "")}'
```

So `no-lsp:python` in the statusline means the filetype is recognised but no
server is attached. `User lsp_buffer_enabled` clears the marker.

### Commands

| Command | Action |
| --- | --- |
| `:LspStatus` | Running servers |
| `:LspDiag` | Diagnostics → location list |
| `:LspDocumentFormat` | Format buffer |
| `:LspDocumentHighlight` | Highlight occurrences (disabled by config) |
| `:LspRestartServer` / `:LspStopServer` | Restart / stop |

`:LspDefinition`, `:LspReferences`, `:LspRename`, and the rest exist as Ex
commands too; the maps above are the intended path.

## 6. Editing — surround, auto-pairs, commentary, tabular

### vim-surround

No configuration. Defaults only.

| Map | Action |
| --- | --- |
| `ys{motion}{char}` | Add surroundings |
| `cs{old}{new}` | Change surrounding |
| `ds{char}` | Delete surrounding |
| `S{char}` (visual) | Surround the selection |
| `Ctrl-s` (insert) | Surround while typing |

### auto-pairs

No configuration. Pairs include `(`, `[`, `{`, `"`, `'`, and the backtick.

- `<BS>` inside an empty pair deletes both halves.
- `<CR>` between a pair expands to a multi-line block.
- A closing character typed over an existing one skips instead of duplicating.

### vim-commentary

| Map | Action |
| --- | --- |
| `gcc` | Toggle the current line |
| `gc{motion}` | Toggle a range |
| `gc` (visual) | Toggle the selection |
| `:Commentary` | Toggle the current line from Ex |

Comment style comes from `commentstring`, so it follows the filetype.

### tabular

No configuration, but the load order is deliberate: `godlygeek/tabular` must be
declared before `preservim/vim-markdown`, because vim-markdown uses it for
`:TableFormat`.

```vim
:Tabularize /|
:Tabularize /,/r1c1
:Tabularize /=/
```

Alignment specs are `r`/`l`/`c` plus a column index, so `r1c1` right-aligns the
first field and centres the second.

Tabular also ships a visual-mode `<Leader>a` default. It is not listed in the
vimrc's leader comment, so treat it as inherited rather than chosen — and note
it is one keystroke away from a stray `a`.

## 7. Markdown — vim-markdown + table-mode

### vim-markdown

```vim
let g:vim_markdown_folding_disabled  = 1
let g:vim_markdown_conceal           = 0
let g:vim_markdown_frontmatter       = 1
let g:vim_markdown_strikethrough     = 1
let g:vim_markdown_fenced_languages  = ['java', 'sh', 'json', 'yaml', 'sql']
```

Folding is off (folds are manual everywhere in this setup), conceal is off
(markup stays visible), YAML frontmatter is recognised, and `~~text~~` renders
as strikethrough. The fenced-language list only controls syntax highlighting
inside code fences.

| Command | Action |
| --- | --- |
| `:Toc` | Outline in a sidebar |
| `:HeaderIncrease` / `:HeaderDecrease` | Promote / demote the heading |
| `:TableFormat` | Align the table under the cursor |
| `:FencedCodeBlock` | Wrap the selection in a fence |

Markdown buffers also get `spell spelllang=en_us` and `textwidth=80` from the
vimrc's filetype autocmd, so `gqap` reflows to 80 columns.

### vim-table-mode

```vim
let g:table_mode_map_prefix      = '<Leader>\|'
let g:table_mode_corner          = '|'
let g:table_mode_corner_corner   = '|'
let g:table_mode_header_fillchar = '-'
```

| Map | Action |
| --- | --- |
| `<Leader>\|` | Toggle table mode |
| `<Leader>\|m` | Toggle table mode (prefix form) |
| `<Leader>\|t` | Tableize existing text |
| `<Leader>\|r` | Realign the current table |
| `<Leader>\|dd` | Delete the current row |
| `<Leader>\|dc` | Delete the current column |

Both `<Leader>|` and the `<Leader>|…` sequences are live, so pressing `<Leader>`
then `|` pauses for `timeoutlen` waiting to see whether a third key arrives.
That delay is expected.

In table mode, typing `|` starts a table and the plugin reformats as you go.

## 8. UI — airline, signature, hemisu

### vim-airline

```vim
let g:airline_theme = 'powerlineish'
let g:airline_powerline_fonts = 0
let g:airline#extensions#whitespace#enabled = 0
```

Powerline glyphs are off, so it works in any font without patching. The
whitespace extension is off because `list` + `listchars` already shows trailing
space. `powerlineish` is the closest airline equivalent of lightline's
`powerline`; there is no theme literally named `powerline`.

The vimrc checks at load whether the theme file exists and warns if not:

```vim
if empty(globpath(&rtp, 'autoload/airline/themes/' . g:airline_theme . '.vim'))
  echomsg 'airline: no theme file for "' . g:airline_theme . '" — falling back to dark'
endif
```

The error section carries the LSP marker — see §5.

### vim-signature

Requires a sign column, which the vimrc sets globally (`signcolumn=yes`, or
`auto` under 100 columns).

| Map | Action |
| --- | --- |
| `ma` | Set mark `a` at the cursor |
| `mx` | Toggle a mark on the current line |
| `m,` | Place the next free mark |
| `m/` | List all marks |
| `m<Space>` | Purge marks in the current buffer |
| `]'` / `['` | Next / previous marked line |

Marks appear in the sign column automatically. No configuration beyond the
column itself.

### vim-hemisu

```vim
silent! colorscheme hemisu
if get(g:, 'colors_name', '') !=# 'hemisu'
  silent! colorscheme desert
endif
```

The fallback is silent and immediate. If colours look wrong, check
`:echo g:colors_name` — `desert` means Hemisu failed to load.

The plugin is not vendored because it is CC BY-NC 3.0 and the bootstrap repo is
GPL-3.0.

## 9. Git — fugitive + diffconflicts

### vim-fugitive

No configuration and no maps from the vimrc. Available as Ex commands:

```vim
:Git                 " status
:Git blame
:Git log
:Gdiffsplit          " side-by-side diff of the current file
```

### diffconflicts

`<Leader>dc` opens the three-way merge view for a conflicted file — local,
remote, and merged side by side. It expects a file with conflict markers, which
usually means a merge or rebase in progress.

## 10. LaTeX — vimtex

Declared with `{ 'for': 'tex' }`, so it loads only for `.tex` files. The vimrc
also sets `g:tex_flavor = 'latex'` **before** filetype detection — without it, a
`.tex` file with no `\documentclass` is detected as `plaintex` and vimtex never
activates.

vimtex keys hang off `<localleader>`, which is unset here and therefore defaults
to `\` — the same as the leader:

| Map | Action |
| --- | --- |
| `\ll` | Compile |
| `\lv` | View the PDF |
| `\lk` | Stop the compiler |
| `\lt` | Toggle the table of contents |
| `\le` | Show errors |

## 11. Undo tree — gundo

Registered only when `has('python3')`:

```vim
if has('python3')
  Plug 'sjl/gundo.vim'
endif
```

and mapped under the same guard:

```vim
let g:gundo_prefer_python3 = 1
if has('python3')
  nnoremap <silent> <Leader>g :GundoToggle<CR>
endif
```

`<Leader>g` simply does not exist without Python. `has()` is compile-time, so the
check is reliable at this point in the file — but `exists(':GundoToggle')` would
not be, because the plugin has not loaded yet.

In the tree: `j`/`k`/`h`/`l` navigate, `Enter` restores a state, and the diff
preview shows what changes. Fully local.

If the build lacks `+python3`, substitute `mbbill/undotree` — pure Vimscript,
same idea.
