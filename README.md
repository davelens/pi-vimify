<h1 align='center'>
  pi-vimify
</h1>

<p align='center'>
  <b>Unified Vim interface for Pi</b>
</p>

<p align='center'>
  <img src="assets/pi-vimify.svg" width=512 alt="pi-vimify">
</p>

<p align='center'>
  <a href="https://github.com/Bekaboo/pi-vimify/actions/workflows/test.yml"><img src="https://github.com/Bekaboo/pi-vimify/actions/workflows/test.yml/badge.svg" alt="test"></a>
  <a href="https://www.npmjs.com/package/pi-vimify"><img src="https://img.shields.io/npm/v/pi-vimify.svg" alt="npm"></a>
</p>

Never leave the home row in Pi. `pi-vimify` provides a unified Vim interface
for both the prompt editor and the transcript reader.

Keep Pi's readline-style keymaps in insert mode, and switch to your Vim muscle
memory for everything else:

- `gf`/`gx` opens the file or URL straight from Pi
- `/`/`?` for smart-case search
- `ctrl+o`/`ctrl+i` walks the jumplist
- `m` drops a mark
- `za`/`zo`/`zc` to toggle, fold, or unfold message blocks
- ... and more advanced usage, all customizable

## Highlights

### Everyday Vim Keymaps, Everywhere

The prompt editor and transcript reader share one Vim engine and keymaps.
Switching between them with `escape`, yanking and pasting text straight into
the prompt while in transcript zone with `p`/`P`.

![everyday-keymaps](assets/everyday-keymaps.gif)

### Smart-Case Search

Search across in prompt or transcript with `/`, `?`, `*`, and `#`, with native
Pi search box, live preview (`ctrl+g`/`ctrl+t`), and supports in-selection
search (`alt+/`). An uppercase character in the query makes the search
case-sensitive unless `vimify.opts.smartcase` is turned off.

![smart-case-search](assets/smart-case-search.gif)

### Persistent Marks and Jumplist

Walk history with `ctrl+o`/`ctrl+i`, drop marks with `m`, and jump via `` ` ``,
`'`, or `/marks`.

![marks-jumplist](assets/marks-jumplist.gif)

### Folds

Toggle, unfold, or fold tool output, custom message and thinking blocks with
`za`/`zo`/`zc`, or fold all blocks of that kind with `zR`/`zM`.

![folds](assets/folds.gif)

### URI Handling

Opens the file or URL straight from Pi with `gf`/`]f`; `gx` opens URLs, OSC 8
hyperlinks, or paths with your system handler.

![uri-handling](assets/uri-handling.gif)

### Customizability

All options and keymaps can be configured and override in `settings.json`.
Check [Configuration](https://github.com/Bekaboo/pi-vimify#configuration) for
details.

## Installation

```bash
pi install npm:pi-vimify
```

To try it without adding it to your settings:

```bash
pi -e npm:pi-vimify
```

## Requirements

- Pi >= 1.5.0
- Node >= 22.19.0

## Slash Commands

| Command   | Description                                                 |
| --------- | ----------------------------------------------------------- |
| `/vimify` | Enter the transcript reader                                 |
| `/marks`  | Fuzzy-find a mark by its name and line content              |

## Keymaps

Counts are supported across motions, scrolls, and operators (for example `5j`,
`3gg`, `2ctrl+d`, `5yy`, `2aw`). Every binding below can be replaced per zone
and mode in `vimify.keys`.

For a full reference of every action and text object, see
[`docs/keymaps.md`](docs/keymaps.md).

### Mode Change and Zone Switching

| Keys                                           | Action                                             |
| ---------------------------------------------- | -------------------------------------------------- |
| `escape` (prompt/reader normal)                | Switch between prompt editor and transcript reader |
| `i` (reader normal)                            | Return to the prompt and enter insert mode         |
| `a` (reader normal)                            | Return to the prompt and insert after the cursor   |
| `escape`, `ctrl+[` (insert, replace)           | Leave insert for normal                            |
| `escape`, `ctrl+c` (visual)                    | Leave the selection for normal                     |
| `ctrl+c` (prompt normal, insert)               | Interrupt the running response; Pi's own when idle |

### Moving and Scrolling

Scrolling and cursor-alignment actions (`ctrl+t`/`ctrl+e`, `zt`/`zb` etc)
respect `vimify.opts.scrolloff` setting.

| Keys                                 | Action                                                               |
| ------------------------------------ | -------------------------------------------------------------------- |
| `h`/`j`/`k`/`l`, arrows              | Left/down/up/right (`j`/`k` cycle prompt history at edges in prompt) |
| `gj`/`gk`, `g<down>`/`g<up>`         | Down/up by screen row                                                |
| `w`/`b`/`e`, `W`/`B`/`E`, `ge`/`gE`  | Word and WORD motions                                                |
| `0`/`$`, `g0`/`g$`                   | Line start/end, screen row start/end                                 |
| `gg`/`G`, `[count]%`                 | Buffer start/end or line `[count]`, jump to percent                  |
| `H`/`M`/`L`                          | Top, middle, bottom of viewport (`scrolloff`-aware)                  |
| `f`/`F`/`t`/`T`, `;`/`,`             | Character search on line and repeat                                  |
| `%`                                  | Matching bracket                                                     |
| `{`/`}`, `(`/`)`                     | Previous/next paragraph or sentence                                  |
| `[[`/`]]`, `[]`/`][`                 | Start/end of previous/next conversation section (reader)             |
| `ctrl+d`/`ctrl+u`, `ctrl+f`/`ctrl+b` | Half-page and full-page scroll                                       |
| `ctrl+e`/`ctrl+y`                    | Scroll viewport by one row                                           |
| `zt`/`zz`/`zb`                       | Align cursor row to top, middle, or bottom                           |

### Prompt Editing

| Keys                           | Action                                                             |
| ------------------------------ | ------------------------------------------------------------------ |
| `i`/`a`/`I`/`A`, `gI`/`gi`     | Enter insert (before/after, line start/end, col 0, last insert)    |
| `o`/`O`, `R`                   | Open line below/above, enter replace mode                          |
| `d`/`c`, `dd`/`cc`, `D`/`C`    | Delete/change with motion or text object, whole line, to end       |
| `x`/`X`, `s`/`S`, `r<c>`       | Delete char, substitute char/line, replace char                    |
| `I`/`A`, `c`/`s` (in `ctrl+v`) | visual-block insert/append or change across all rows               |
| `>`/`<`, `>>`/`<<`             | Indent/outdent by `vimify.opts.shiftwidth` (takes motions/objects) |
| `gu`/`gU`, `~`, `J`            | Lowercase/uppercase operator, toggle case, join lines              |
| `gq`/`gw`                      | Reflow text to `vimify.opts.textwidth`                             |
| `u`/`ctrl+r`, `.`              | Undo, redo, repeat last change                                     |
| `g;`/`g,`                      | Walk change list older/newer                                       |

### Visual Selection, Text Objects, and Clipboard

| Keys                            | Action                                                                |
| ------------------------------- | --------------------------------------------------------------------- |
| `v`/`V`/`ctrl+v`, `gv`          | visual char, line, block mode; reselect last selection                |
| `o`/`O` (in visual)             | Swap selection ends (in block mode, `O` swaps horizontal sides)       |
| `y`/`yy`/`Y`                    | Yank selection/motion, whole line, or to end of line                  |
| `p`/`P`                         | Paste system clipboard (or last yank) into prompt after/before cursor |
| `v` after `d`/`c`/`y`           | Force character-wise inclusive motion                                 |
| `iw`/`aw`, `iW`/`aW`            | Inner/around word or WORD                                             |
| `ip`/`ap`, `is`/`as`            | Inner/around paragraph or sentence                                    |
| `i(`/`)`/`b`, `[`, `{`/`B`, `<` | Inner/around bracket pairs (`a...` includes delimiters)               |
| `i"`/`i'`/`` i` ``              | Inner/around quoted strings (`a...` includes quotes)                  |
| `it`/`at`                       | Inner/around tag block (count steps out to enclosing tags)            |
| `if`/`af`                       | Whole buffer                                                          |
| `i.`/`a.`                       | Chat block under cursor (count steps out to whole message)            |

### Search

Search is literal and smart-case by default: lowercase queries ignore case,
while any uppercase character enables case-sensitive matching. Set
`vimify.opts.smartcase` to `false` to ignore case whatever the query spells.

| Keys                  | Action                                                        |
|-----------------------|---------------------------------------------------------------|
| `/`, `?`              | Search forward/backward (both transcript and prompt)          |
| `alt+/`, `alt+?`      | Search forward/backward within current visual selection       |
| `ctrl+g`, `ctrl+t`    | Step live search preview to next/previous match               |
| `n`, `N`              | Repeat search in same/opposite direction                      |
| `*`, `#`              | Search forward/backward for word or selection under cursor    |
| `g*`, `g#`            | Search forward/backward for partial matches                   |
| `ctrl+l`              | Clear search highlights while keeping the pattern for `n`/`N` |

### Marks, Jumps, and Folds

Both marks and the jumplist persist per session branch and across reloads.

| Keys               | Action                                                       |
| ------------------ | ------------------------------------------------------------ |
| `ctrl+o`, `ctrl+i` | Walk jumplist backward/forward                               |
| `m<char>`          | Set mark `<char>`                                            |
| `` ` `` / `'`      | Jump to mark exact position / start of its line              |
| `` g` `` / `g'`    | Jump to mark without modifying the jumplist                  |
| `za`, `zo`, `zc`   | Toggle, open, or close the fold of the block at the cursor   |
| `zR`, `zM`         | Open or close all folds of the cursor block's kind           |

### Links and Files

| Keys       | Action                                                                 |
| ---------- | ---------------------------------------------------------------------- |
| `gx`       | Open URI, OSC 8 hyperlink target, or file path with the system handler |
| `gf`, `]f` | Open file (with optional `:line`) in `$VISUAL`/`$EDITOR`               |

### Leaving Pi

| Keys | Action                                                                          |
| ---- | ------------------------------------------------------------------------------- |
| `ZZ` | Quit Pi (refuses while streaming, with queued messages, or non-empty prompt)    |
| `ZQ` | Quit Pi immediately, aborting any active response                               |
| `ZR` | Reload Pi (`[count]ZR` starts a fresh session; `9ZR` forces it while streaming) |

## Configuration

`pi-vimify` Can be configured in Pi's default settings file
`~/.pi/agent/settings.json` under the `vimify` key. There are two settings:
`opts` for simple scalar settings like in vim, and `keys` to bind keymaps to
actions or textobjects.

The following is an example demonstrating the configure strucutre, note that
it is **not** the default setting:

```json
{
  "vimify": {
    "opts": {
      "scrolloff": 3,
      "shiftwidth": 2,
      "textwidth": 79,
      "autowrap": true,
      "smartcase": true,
      "insertBorder": {
        "top": "thinkingMedium",
        "bottom": "#6185cc"
      },
      "normalBorder": {
        "top": "thinkingLow",
        "bottom": "thinkingLow"
      }
    },
    "keys": {
      "transcript": {
        "n": {
          "q": "close",
          "ctrl+d": "halfPageDown"
        },
        "x": {
          "y": "yank",
          "p": "putAfter"
        }
      },
      "prompt": {
        "i": {
          "ctrl+q": "toTranscript"
        },
        "n": {
          "escape": "toTranscript",
          "iw": "innerWord"
        },
        "x": {
          "p": "putAfter"
        }
      }
    }
  }
}
```

### Configure Keymaps

`vimify.keys` has two fields: `transcript` (the read-only reader) and `prompt`
(the modal editor). Each zone has modes:

| Zone         | Modes | Meaning                                                     |
| ------------ | ----- | ----------------------------------------------------------- |
| transcript   | `n`   | NORMAL reading                                              |
|              | `x`   | any Visual selection: character, line or block              |
| prompt       | `i`   | INSERT and REPLACE; mapped keys run, the rest type          |
|              | `n`   | NORMAL editing                                              |
|              | `x`   | any Visual selection: character, line or block              |

Each mode maps a key to the name it runs. A key is written the form of `j`,
`G`, `ctrl+d`, `g<down>`, `<esc>`, and the name is either an action
e.g. `close`, `halfPageDown`, `insertBefore` or a text object like `innerWord`,
`outerBlock`. One action may sit on several keys, and every mode starts from
its own defaults, so a table only names what changes.

To unbind a key, use `null`:

```json
{
  "vimify": {
    "keys": {
      "transcript": {
        "n": {
          "ctrl+f": null
        }
      }
    }
  }
}
```

This leaves `ctrl+f` (`pageDown`) unbound in the transcript's NORMAL mode; the
other zones and modes keep it.

Text objects e.g. `iw`, `aw`, `i.` are entries of the same mode table as the
actions: after an operator or inside a selection, the reader resolves them as
objects, everywhere else the actions are what a key runs.

For a full reference of every action and text object, see
[`docs/keymaps.md`](docs/keymaps.md).

### Configure Options

| Option                     | Default                                                   | Description                                                                                          |
| -------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `scrolloff`                | `0`                                                       | Rows kept above and below the cursor when scrolling                                                  |
| `shiftwidth`               | `2`                                                       | Columns (>= 1) shifted by `>` and `<`                                                                |
| `textwidth`                | `79`                                                      | Columns (>= 1) `gq` and `gw` wrap Markdown prose to                                                  |
| `autowrap`                 | `false`                                                   | Wrap INSERT text at `textwidth` as it types                                                          |
| `smartcase`                | `true`                                                    | Make the search case-sensitive when the query has an uppercase character                             |
| `insertBorder`             | `{ "top": "thinkingMedium", "bottom": "thinkingMedium" }` | Prompt bar border colors in insert mode: Pi theme token or CSS color (`#rrggbb`, `oklch(...)`, etc.) |
| `normalBorder`             | `{ "top": "thinkingLow", "bottom": "thinkingLow" }`       | Prompt bar border colors in normal, visual and search mode, same format as `insertBorder`            |

`pi-vimify` also follows Pi's own `hideThinkingBlock` setting (for initial
thinking fold state), `outputPad` setting (for transcript column alignment),
and Pi's editor keybindings inside the search input.

## FAQ

### How Do I Interrupt a Running Response?

Pi binds `escape` to `app.interrupt` by default, but `pi-vimify` uses `escape`
to leave INSERT and thus shadows the original action.

As an alternative, `ctrl+c` is bound to `interrupt` in the prompt's NORMAL
and INSERT modes. While no response runs, `ctrl+c` goes to Pi as usual: it
clears the prompt, and twice quits Pi.

## How It Compares

The following shows how `pi-vimify` compares with other similar extensions in
turns of features:

| Feature            | [pi-vimify](https://github.com/Bekaboo/pi-vimify)  | [pi-vim](https://github.com/lajarre/pi-vim)                      | [pi-vim-editor](https://github.com/mavam/pi-vim-editor)                                        | [pi-vimmode](https://github.com/pekochan069/pi-vimmode)                                        | [pi-vim-navigation](https://github.com/Raaghav-Arya/pi-vim-navigation) | [pi-pim](https://github.com/AndresArreguy/pi-pim) |
| ------------------ | -------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------- |
| Transcript support | 🟩                                                 | 🟥                                                               | 🟥                                                                                             | 🟥                                                                                             | 🟨 scroll and `INPUT`/`NAV` toggle only                                | 🟨 chat scroll only                               |
| Prompt support     | 🟩                                                 | 🟩                                                               | 🟩                                                                                             | 🟩                                                                                             | 🟥                                                                     | 🟨 `h`/`l`, `0`/`$`, `x`, `i`/`a` only            |
| Basic Vim motion   | 🟩                                                 | 🟩                                                               | 🟩                                                                                             | 🟩                                                                                             | 🟨 `j`/`k`/`gg`/`G` scroll the transcript                              | 🟨 `h`/`l`, `0`/`$` in the prompt                 |
| Visual mode        | 🟩                                                 | 🟨 `v`/`V` only, no `ctrl+v` visual-block and visual `p`/`r`/`J` | 🟩 `v`/`V`/`ctrl+v`                                                                            | 🟨 `v`/`V`/`V-BLOCK`, block unbind by default, charwise visual `p` missing                     | 🟥                                                                     | 🟥                                                |
| Counts             | 🟩                                                 | 🟨 motions, operators, `x`, `r`, `p`/`P`, no `[count]%`          | 🟩                                                                                             | 🟩                                                                                             | 🟥                                                                     | 🟥                                                |
| Dot repeat         | 🟩                                                 | 🟩                                                               | 🟩                                                                                             | 🟩                                                                                             | 🟥                                                                     | 🟥                                                |
| Search             | 🟩                                                 | 🟥                                                               | 🟨 literal `/` `?` `n`/`N` with counts; no `*`/`#`, regex, or live preview                     | 🟩                                                                                             | 🟥                                                                     | 🟥                                                |
| Marks              | 🟩                                                 | 🟥                                                               | 🟥                                                                                             | 🟩                                                                                             | 🟥                                                                     | 🟥                                                |
| Jumplist           | 🟩                                                 | 🟥                                                               | 🟥                                                                                             | 🟥                                                                                             | 🟥                                                                     | 🟥                                                |
| Folding            | 🟩                                                 | 🟥                                                               | 🟥                                                                                             | 🟥                                                                                             | 🟥                                                                     | 🟥                                                |
| File & URL opening | 🟩                                                 | 🟥                                                               | 🟥                                                                                             | 🟥                                                                                             | 🟥                                                                     | 🟥                                                |
| Macro              | 🟥                                                 | 🟥                                                               | 🟥                                                                                             | 🟩                                                                                             | 🟥                                                                     | 🟥                                                |
| Named register     | 🟥                                                 | 🟥                                                               | 🟥                                                                                             | 🟩                                                                                             | 🟥                                                                     | 🟥                                                |
| Ex commands        | 🟥                                                 | 🟨 quit, `:!cmd`, `:{pi-command}`                                | 🟨 quit forms (`:q`, `:qa`, `:q!`, `:qa!`) only                                                | 🟨 `:s`, `:d`, `:y`, `:pu`, `:t`, `:m`, `:j`, `:q`, prompt transforms; no shell or pi commands | 🟥                                                                     | 🟥                                                |
| Mode indicator     | 🟩 mode label and mode-colored prompt border      | 🟩 cursor shape, footer label, mode-colored border and label     | 🟩 mode label in an editor border corner (`vimEditor.indicator`), opt-in cursor shape per mode | 🟩 mode label, pending state, and cursor shape on the prompt border                            | 🟩 `INPUT`/`NAV` label on the editor border                            | 🟩 `INSERT`/`NORMAL` label on the editor border   |
| Customizability    | 🟩 custom options and keys                         | 🟨 custom options and mode-change shell hooks; no key remap      | 🟨 custom options (text width, clipboard, indicator position, cursor shape); no key remap      | 🟩 settings, keymaps, JS config                                                                | 🟥                                                                     | 🟥                                                |
