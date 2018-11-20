[brainfuck](https://esolangs.org/wiki/Brainfuck) is a language created by Urban Müller in 1993. This details how it is implemented here.

# Memory

An array of memory cells (theorically) unbounded on the right side, each holding a byte (number between 0 and 255). On it is a pointer that starts at the left-most cell.

# Instructions

Instructions are single characters, and are executed from left to right.

## Memory

| Command | Effect |
| --- | --- |
| `<` | Move tape pointer 1 cell left |
| `>` | Move tape pointer 1 cell right |
| `+` | Increment currently pointed cell (wraps on overflow) |
| `-` | Decrement currently pointed cell (wraps on underflow) |

## Control flow

| Command | Effect |
| --- | --- |
| `[` | If currently pointed cell is 0, jump forwards right after matching `]` |
| `]` | If currently pointed cell is not 0, jump backwards right after matching `[` |

## Input/Output

| Command | Effect |
| --- | --- |
| `,` | Read a character from standard input and put its ASCII value in currently pointed cell (EOF is 0) |
| `.` | Print value of currently pointed cell as an ASCII character |