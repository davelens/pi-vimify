# Keymaps Reference

This file documents every action and text object `vimify.keys` accepts, one per
line, with the keys it starts on.

A name binds in both zones, the transcript reader and the prompt editor, unless
its group or its line says otherwise. Text objects bind in every mode but
INSERT.

## Mode Change and Zone Switching

| Action             | Keys                                                               | Description                                                          |
| ------------------ | ------------------------------------------------------------------ | -------------------------------------------------------------------- |
| `toTranscript`     | `escape` (prompt NORMAL)                                           | Enter the transcript reader; INSERT and a selection bind no key      |
| `close`            | none                                                               | Return to the prompt in NORMAL mode (reader only)                    |
| `closeInsert`      | `i`                                                                | Return to the prompt and enter INSERT (reader only)                  |
| `closeInsertAfter` | `a`                                                                | Return to the prompt and enter INSERT after the cursor (reader only) |
| `cancel`           | `escape`, `ctrl+[` (insert); `escape`, `ctrl+c` (visual)           | Leave insert or the selection for normal, or close the reader        |
| `interrupt`        | `ctrl+c` (NORMAL, prompt INSERT)                                   | Abort the running response; Pi's own key when no response runs       |

In the prompt's NORMAL mode `escape` is `toTranscript`, so `cancel` binds no
key there. In a selection `ctrl+c` is still `cancel`, leaving the selection
before it can interrupt. INSERT binds `cancel` to `escape` and `ctrl+[`, so
either leaves for NORMAL, as Vim's do.

## Moving and Scrolling

| Action             | Keys                 | Description                                              |
| ------------------ | -------------------- | -------------------------------------------------------- |
| `left`             | `h`, `left`          | Left                                                     |
| `right`            | `l`, `right`         | Right                                                    |
| `down`             | `down`               | Down, staying in the prompt                              |
| `up`               | `up`                 | Up, staying in the prompt                                |
| `downOrNextPrompt` | `j`                  | Down, or the next prompt at the last line                |
| `upOrPrevPrompt`   | `k`                  | Up, or the previous prompt at the first line             |
| `displayDown`      | `gj`, `g<down>`      | Down by screen row                                       |
| `displayUp`        | `gk`, `g<up>`        | Up by screen row                                         |
| `wordNext`         | `w`                  | Next word                                                |
| `wordPrev`         | `b`                  | Previous word                                            |
| `wordEnd`          | `e`                  | End of word                                              |
| `bigWordNext`      | `W`                  | Next WORD                                                |
| `bigWordPrev`      | `B`                  | Previous WORD                                            |
| `bigWordEnd`       | `E`                  | End of WORD                                              |
| `wordEndBack`      | `ge`                 | End of the previous word                                 |
| `bigWordEndBack`   | `gE`                 | End of the previous WORD                                 |
| `lineStart`        | `0`, `home`          | Line start                                               |
| `lineEnd`          | `$`, `end`           | Line end                                                 |
| `displayLineStart` | `g0`                 | Screen row start                                         |
| `displayLineEnd`   | `g$`                 | Screen row end                                           |
| `fileStart`        | `gg`                 | Buffer start                                             |
| `fileEnd`          | `G`                  | Buffer end                                               |
| `percentJump`      | none                 | `[count]` percent down the buffer (`%` with a count)     |
| `screenTop`        | `H`                  | Top of the viewport (`scrolloff`-aware)                  |
| `screenMiddle`     | `M`                  | Middle of the viewport (`scrolloff`-aware)               |
| `screenBottom`     | `L`                  | Bottom of the viewport (`scrolloff`-aware)               |
| `charNext`         | `f`                  | Character search forward on the line                     |
| `charPrev`         | `F`                  | Character search backward on the line                    |
| `tillNext`         | `t`                  | Character search forward, one character short of the hit |
| `tillPrev`         | `T`                  | Character search backward, one character past the hit    |
| `charNextRepeat`   | `;`                  | Repeat the character search                              |
| `charPrevRepeat`   | `,`                  | Repeat the character search backward                     |
| `matchBracket`     | `%`                  | Matching bracket                                         |
| `paragraphNext`    | `}`                  | Next paragraph                                           |
| `paragraphPrev`    | `{`                  | Previous paragraph                                       |
| `sentenceNext`     | `)`                  | Next sentence                                            |
| `sentencePrev`     | `(`                  | Previous sentence                                        |
| `sectionNext`      | `]]`                 | Start of the next conversation section (reader only)     |
| `sectionPrev`      | `[[`                 | Start of the previous conversation section (reader only) |
| `sectionEndNext`   | `][`                 | End of the next conversation section (reader only)       |
| `sectionEndPrev`   | `[]`                 | End of the previous conversation section (reader only)   |
| `halfPageDown`     | `ctrl+d`             | Half page down                                           |
| `halfPageUp`       | `ctrl+u`             | Half page up                                             |
| `pageDown`         | `ctrl+f`, `pageDown` | Full page down                                           |
| `pageUp`           | `ctrl+b`, `pageUp`   | Full page up                                             |
| `scrollDown`       | `ctrl+e`             | Scroll the viewport one row down                         |
| `scrollUp`         | `ctrl+y`             | Scroll the viewport one row up                           |
| `topLine`          | `zt`                 | Align the cursor row to the top of the viewport          |
| `centerLine`       | `zz`                 | Align the cursor row to the middle of the viewport       |
| `bottomLine`       | `zb`                 | Align the cursor row to the bottom of the viewport       |

## Prompt Editing

| Action                | Keys      | Description                                                                    |
| --------------------- | --------- | ------------------------------------------------------------------------------ |
| `insertBefore`        | `i`       | Enter INSERT before the cursor                                                 |
| `insertAfter`         | `a`       | Enter INSERT after the cursor                                                  |
| `insertLineStart`     | `I`       | Enter INSERT at the first non-blank; in visual-block, at every row's left edge |
| `insertLineBeginning` | `gI`      | Enter INSERT at column 0                                                       |
| `insertLast`          | `gi`      | Enter INSERT where the last INSERT ended                                       |
| `insertLineEnd`       | `A`       | Enter INSERT at the line end; in visual-block, past every row's right edge     |
| `openBelow`           | `o`       | Open a line below; in a selection, swap the selection ends                     |
| `openAbove`           | `O`       | Open a line above; in visual-block, swap the selection sides                   |
| `replaceMode`         | `R`       | Enter REPLACE                                                                  |
| `delete`              | `d`, `dd` | Operator: delete a motion or text object; `dd` deletes the line                |
| `change`              | `c`, `cc` | Operator: change a motion or text object; `cc` changes the line                |
| `deleteChar`          | `x`       | Delete the character under the cursor                                          |
| `deleteCharBackward`  | `X`       | Delete the character before the cursor                                         |
| `substitute`          | `s`       | Delete the character and enter INSERT; in a selection, change it               |
| `substituteLine`      | `S`       | Change the whole line                                                          |
| `changeToEnd`         | `C`       | Change to the line end                                                         |
| `deleteToEnd`         | `D`       | Delete to the line end                                                         |
| `replaceChar`         | `r`       | Replace one character                                                          |
| `toggleCase`          | `~`       | Toggle the case of the character or selection                                  |
| `join`                | `J`       | Join the line below, or the selection's lines                                  |
| `indentLine`          | `>`, `>>` | Indent by `vimify.opts.shiftwidth`, as an operator or for the line             |
| `outdentLine`         | `<`, `<<` | Outdent by `vimify.opts.shiftwidth`, as an operator or for the line            |
| `lowerCase`           | `gu`      | Lowercase a motion or text object                                              |
| `upperCase`           | `gU`      | Uppercase a motion or text object                                              |
| `reflow`              | `gq`      | Reflow a motion, text object, or selection to `vimify.opts.textwidth`          |
| `reflowKeep`          | `gw`      | Same as `reflow`, vim's `gw`                                                   |
| `undo`                | `u`       | Undo                                                                           |
| `redo`                | `ctrl+r`  | Redo                                                                           |
| `repeatChange`        | `.`       | Repeat the last change                                                         |
| `changeOlder`         | `g;`      | Walk the change list older                                                     |
| `changeNewer`         | `g,`      | Walk the change list newer                                                     |

## Visual Selection, Text Objects, and Clipboard

### Selection and Clipboard

| Action        | Keys     | Description                                                                                     |
| ------------- | -------- | ----------------------------------------------------------------------------------------------- |
| `select`      | `v`      | Enter visual char mode; after `d`, `c` or `y`, force the motion character-wise and inclusive    |
| `selectLine`  | `V`      | Enter visual line mode                                                                          |
| `selectBlock` | `ctrl+v` | Enter visual block mode                                                                         |
| `reselect`    | `gv`     | Reselect the last selection                                                                     |
| `swapEnds`    | `o`      | Swap the selection ends (reader only; the prompt's `o` swaps them too)                          |
| `swapSides`   | `O`      | Swap the selection's horizontal sides in block mode (reader only; the prompt's `O` does it too) |
| `yank`        | `y`      | Yank the selection or motion                                                                    |
| `yankLine`    | `yy`     | Yank the line                                                                                   |
| `yankToEnd`   | `Y`      | Yank to the line end                                                                            |
| `putAfter`    | `p`      | Paste after the cursor, from the system clipboard or the last yank                              |
| `putBefore`   | `P`      | Paste before the cursor, from the system clipboard or the last yank                             |

### Text Objects

| Textobject         | Keys             | Description                                                                      |
| ------------------ | ---------------- | -------------------------------------------------------------------------------- |
| `innerWord`        | `iw`             | Word, without the blanks around it                                               |
| `outerWord`        | `aw`             | Word, with the blanks around it                                                  |
| `innerBigWord`     | `iW`             | WORD, without the blanks around it                                               |
| `outerBigWord`     | `aW`             | WORD, with the blanks around it                                                  |
| `innerParagraph`   | `ip`             | Paragraph, without the blank rows around it                                      |
| `outerParagraph`   | `ap`             | Paragraph, with the blank rows around it                                         |
| `innerSentence`    | `is`             | Sentence, without the blanks around it                                           |
| `outerSentence`    | `as`             | Sentence, with the blanks around it                                              |
| `innerParen`       | `i(`, `i)`, `ib` | Inside the parentheses                                                           |
| `outerParen`       | `a(`, `a)`, `ab` | The parentheses and what they hold                                               |
| `innerSquare`      | `i[`, `i]`       | Inside the brackets                                                              |
| `outerSquare`      | `a[`, `a]`       | The brackets and what they hold                                                  |
| `innerBrace`       | `i{`, `i}`, `iB` | Inside the braces                                                                |
| `outerBrace`       | `a{`, `a}`, `aB` | The braces and what they hold                                                    |
| `innerAngle`       | `i<`, `i>`       | Inside the angle brackets                                                        |
| `outerAngle`       | `a<`, `a>`       | The angle brackets and what they hold                                            |
| `innerDoubleQuote` | `i"`             | Inside the double quotes                                                         |
| `outerDoubleQuote` | `a"`             | The double quotes and what they hold                                             |
| `innerSingleQuote` | `i'`             | Inside the single quotes                                                         |
| `outerSingleQuote` | `a'`             | The single quotes and what they hold                                             |
| `innerBacktick`    | `` i` ``         | Inside the backticks                                                             |
| `outerBacktick`    | `` a` ``         | The backticks and what they hold                                                 |
| `innerTag`         | `it`             | Inside a tag block (count steps out to enclosing tags)                           |
| `outerTag`         | `at`             | A tag block with its tags (count steps out to enclosing tags)                    |
| `innerFile`        | `if`             | The whole buffer                                                                 |
| `outerFile`        | `af`             | The whole buffer                                                                 |
| `innerBlock`       | `i.`             | Chat block under the cursor, blank rows trimmed (count steps out to the message) |
| `outerBlock`       | `a.`             | Chat block under the cursor with the blank rows around it (count steps out)      |

## Search

| Action                          | Keys     | Description                                                |
| ------------------------------- | -------- | ---------------------------------------------------------- |
| `searchForward`                 | `/`      | Search forward: literal, smart-case                        |
| `searchBackward`                | `?`      | Search backward: literal, smart-case                       |
| `searchForwardWithinSelection`  | `alt+/`  | Search forward within the current visual selection         |
| `searchBackwardWithinSelection` | `alt+?`  | Search backward within the current visual selection        |
| `searchPreviewNext`             | `ctrl+g` | Step the live search preview to the next match             |
| `searchPreviewPrev`             | `ctrl+t` | Step the live search preview to the previous match         |
| `searchNext`                    | `n`      | Repeat the search in the same direction                    |
| `searchPrev`                    | `N`      | Repeat the search in the opposite direction                |
| `searchWordForward`             | `*`      | Search forward for the word or selection under the cursor  |
| `searchWordBackward`            | `#`      | Search backward for the word or selection under the cursor |
| `searchPartialWordForward`      | `g*`     | Search forward for the word or selection, partial matches  |
| `searchPartialWordBackward`     | `g#`     | Search backward for the word or selection, partial matches |
| `clearSearch`                   | `ctrl+l` | Clear the highlights, keeping the pattern for `n`/`N`      |

Search is literal: `vimify.opts.smartcase`, on by default, makes a query with
an uppercase character case-sensitive; off, it ignores case whatever the query
spells.

## Marks, Jumps, and Folds

| Action                  | Keys            | Description                                                 |
| ----------------------- | --------------- | ----------------------------------------------------------- |
| `jumpBackward`          | `ctrl+o`        | Walk the jumplist backward                                  |
| `jumpForward`           | `ctrl+i`, `tab` | Walk the jumplist forward                                   |
| `setMark`               | `m`             | Set the mark `<char>`                                       |
| `jumpMark`              | `` ` ``         | Jump to the mark's exact position                           |
| `jumpMarkLine`          | `'`             | Jump to the start of the mark's line                        |
| `jumpMarkKeepJumps`     | `` g` ``        | Jump to the mark's position without adding a jumplist entry |
| `jumpMarkLineKeepJumps` | `g'`            | Jump to the mark's line without adding a jumplist entry     |
| `toggleFold`            | `za`            | Toggle the fold at the cursor                               |
| `openFold`              | `zo`            | Open the fold at the cursor                                 |
| `closeFold`             | `zc`            | Close the fold at the cursor                                |
| `openAllFolds`          | `zR`            | Open every fold of the cursor block's kind                  |
| `closeAllFolds`         | `zM`            | Close every fold of the cursor block's kind                 |

## Links and Files

| Action     | Keys       | Description                                                              |
| ---------- | ---------- | ------------------------------------------------------------------------ |
| `openUri`  | `gx`       | Open the URI, OSC 8 hyperlink target, or file path under the cursor      |
| `openFile` | `gf`, `]f` | Open the file under the cursor (optional `:line`) in `$VISUAL`/`$EDITOR` |

## Leaving Pi

| Action      | Keys | Description                                                                    |
| ----------- | ---- | ------------------------------------------------------------------------------ |
| `quit`      | `ZZ` | Quit Pi (refuses while streaming, with queued messages, or non-empty prompt)   |
| `quitForce` | `ZQ` | Quit Pi at once, aborting the active response                                  |
| `restart`   | `ZR` | Reload Pi; `[count]ZR` starts a fresh session, `9ZR` forces it while streaming |
