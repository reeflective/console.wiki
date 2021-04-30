
------
# Vim Input Mode

The shell understands the following Vim editing modes:
- `INSERT`
- `NORMAL`
- `REPLACE` (once)
- `REPLACE` (many)
- `DELETE`

----
### Available key strokes & patterns 

**In the `INSERT` mode, several shortcuts are available:**

- `CtrlW`  - Delete back until the beginning of word under the cursor 
- `CtrlY`  - Paste back the last yanked/cut buffer
- `CtrlU`  - Delete everything back until the line beginning.
- `CtrlA`  - Go back at the beginning of the line.
- `Ctrl + arrow` - Move backward/forward one word at a time.


**In the `NORMAL` mode, the following keys are supported:**

Keys:
- `h`  - move one character backward
- `l`  - move one character forward 
- `a`  - pass in Insert mode after next character.
- `A`  - pass in Insert mode at end of line.
- `d`  - pass in Delete mode
- `D`  - delete to end of line (can do the same with `dd`)
- `i`  - pass in Insert mode at cursor position
- `I`  - pass in Insert mode at beginning of line
- `y`  - copy the entire line (needs)
- `Y`  - same as `y` 
- `p`  - paste after cursor
- `P`  - paste before cursor
- `r`  - pass into Replace Once mode (replace a single character)
- `R`  - pass into Replace Many mode (replace all following characters until exiting this mode) 
- `u`  - Undo last action
- `v`  - Open the current line buffer with `$EDITOR`

Other movement key strokes/shortcuts include:
- `[`          - Move cursor to the first previous **brace** encountered
- `]`          - Move cursor to the first next **brace** encountered
- `%`          - Move cursor to the first next **bracket** encountered
- `j`          - Walk the command history (next item)
- `k`          - Walk the command history (previous item)
- `0` to `9`   - Number of Vim iterations to apply on the next keystroke
- `Ctrl + arrow` - Move backward/forward one word at a time


Keys applying in both the `NORMAL` and `DELETE` modes.
- `w`  - (move/apply action) to the beginning of next word (but up to the first non-letter character encountered)
- `W`  - (move/apply action) to the beginning of next word (but up to the next space character encountered)
- `b`  - (move/apply action) to beginning of current word (but up to the first non-letter character encountered)
- `B`  - (move to beginning) of current word (but up to the next space character encountered)
- `e`  - (move/apply action) to the end of current word (but up to the first non-letter character encountered)
- `E`  - (move/apply action) to the end of current word (but up to the next space character encountered)
- `x`  - Delete the character under cursor, or the number of characters as defined by the current number of Vim iterations.
- `$`  - (apply) to everything until the end of line.

Some of the keys and patterns above may be combined with (or override) the [implemented Vim registers](https://github.com/maxlandon/gonsole/wiki/Vim-Keys-&-Shortcuts#vim-registers)


------
# Vim Registers 


**Available Registers**

Registers are implemented in this library. The following registers are usable:

* The default `""` register, which is used for many shortCuts and sequences (ex: `CtrlW`, `CtrlY`)
* 10 numbered registers, to which bufffers are automatically added (`"0`, or `"5`, etc)
* 26 lettered registers (lowercase), to which you can append with `"D` (D being the uppercase of the `"d` register)
* Triggered in Insert Mode with `Alt"` (buggy sometimes: goes back to Normal mode selecting a register, will have to fix this)

**Example Usage**

Yank/paste operations of any sort can occur and be assigned to registers. An example sequence that should be familiar to Vim users:

* To copy to the `d` register the next 4 words: `"d y4w`
* To append to this `d` register the cuttend end of line: `"D d$`
* In this example, the `d` register buffer is also the buffer in the default register `""`
* You could either:
    - Paste 3 times this buffer while in Normal mode: `3p`
    - Paste the buffer once in Insert mode: `CtrlY`


You can also show and cycle through your current registers (as completions) with `Alt"`.

![vim-registers-demo-gif](https://github.com/maxlandon/gonsole/blob/assets/vim-registers-demo.gif)


------
# Emacs Input Mode

**Available shortcuts:**
- `CtrlW`  - Delete back until the beginning of word under the cursor 
- `CtrlY`  - Paste back the last yanked/cut buffer
- `CtrlU`  - Delete everything back until the line beginning.
- `CtrlA`  - Go back at the beginning of the line.
- `Ctrl + arrow` - Move backward/forward one word at a time.
