VT100/ANSI escape codes interpreted by the `libvdu.asm` library:

in the following sequences, representations displayed as `n` represents potentially multi-character decimal values.

**Note** in the following table CSI represents the 0x9b 8 bit control character. The emulation will accept both CSI and the 7 bit, two character equivalent of `ESC [`.

|Sequence|Description|
|--|-----------------------------------------------------|
| <div style="min-width:400px">ESC 7</div> | Save current cursor position |
| ESC 8 | Restore cursor to saved position (default to Home if not save) |
| ESC M | Move the cursor up one line. If, prior to the move, the cursor is at the top of the scroll region then scroll the region down one line |
| ESC D | Move the cursor down one line. If, prior to the move, the cursor is at the bottom of the scroll region then scroll the region up one line |
| CSI `n` A | Move cursor up `n` lines. If `n` is missing then default to 1. Do *not* scroll off the top of the scrollable region (ESC M is an alternative that will scroll) |
| CSI `n` B | Move cursor down `n` lines. If cursor starts within scrollable region then scroll as necessary. If `n` is missing then default to 1. |
| CSI `n` C | Move cursor right `n` characters. If `n` is missing then default to 1. |
| CSI `n` D | Move cursor left `n` characters. If `n` is missing then default to 1. |
| CSI J | Erase from current cursor position to end of screen (including current position) |
| CSI 1 J | Erase from start of screen to current cusor position (incliding current position) |
| CSI 2 J | Erase entire screen and move cursor to home position. |
| CSI K | Erase from start of current line to cursor position, including current position |
| CSI 1 K | Erase from current cursor position to end of line, including current position |
| CSI 2 K | Erase entire line (don't change cursor position |
| <div style="min-width:400px">CSI&nbsp;`ln`;`col`H<div> | Move current cursor position to the line and column address specified. |
| <div style="white-space:nowrap">CSI&nbsp;`t`;`b`r</div> | Define the scrollable regions to be between of the `t` (top) and `b` (bottom) lines inclusive of both values. The minimum scrollable region is two lines so `b` must be at least one greater that `t`. |
|                                  |