# Spreadsheet with a Formula Engine — in 3 Stages

A single-file spreadsheet with its own formula engine, delivered in **three stages**: grid and arithmetic → comparisons, ranges and functions → circular references. The rules are exact and in places deliberately differ from Excel (display rounding, strict types, lazy `IF`, static cycle detection), so a model has to read the spec rather than rely on habit.

## How to use

Give the stages **one at a time**. Each stage extends the same `index.html` from the previous one. In a plain chat, paste each stage as a new message. With a coding agent, start every stage in a **fresh session** in the folder that already holds the previous result:

1. Stage 1 — put the Stage 1 text into `Stage-1.md` and send: `Implement the project described in Stage-1.md.`
2. Stage 2 — add `Stage-2.md` and send: `index.html in this folder implements Stage-1.md. Extend it as described in Stage-2.md.`
3. Stage 3 — add `Stage-3.md` and send: `index.html in this folder implements Stage-1.md and Stage-2.md. Extend it as described in Stage-3.md.`

Why stages: in one piece this task makes many models plan the whole program in a single very long reasoning pass, and with a 64K context they run out of room before writing the first file. Split into stages, each step fits.

Stage 1 defines a testing contract (`data-cell` attributes and an `<input id="formula-bar">`) that the later stages keep, so the result of every stage can be checked automatically in a browser.

---

## Stage 1 of 3: grid, values and arithmetic

Build a small spreadsheet — a grid of cells with formulas — as a **single `index.html`** file: HTML, CSS and JavaScript in one file, no external libraries, fonts or network requests. It must work when opened directly from the file system (`file://`) in a desktop browser. This is the first of three stages; later stages will add functions and circular-reference handling to the same file, so write this stage now and keep the code easy to extend.

The rules below are exact. Where they differ from what Excel does, follow the rules here.

### 1. Grid and editing

- 10 columns `A`–`J` and 20 rows `1`–`20`, with column letters and row numbers.
- Clicking a cell selects it; the selected cell is highlighted and its address is shown next to the formula bar.
- The **formula bar** shows the **raw content** of the selected cell (e.g. `=A1+B2`); the cell itself shows the **computed value**.
- The user types in the formula bar and presses **Enter** to commit the content to the selected cell. The selection stays on that cell.

### 2. Cell contents

The raw input is trimmed of leading and trailing spaces first.

- empty → an **empty** cell;
- starts with `=` → a **formula**;
- an optional `-`, one or more digits, optionally `.` and one or more digits (`12`, `-3.5`) → a **number**;
- anything else → **text**, shown as entered.

### 3. Display

- **Numbers:** integers without a decimal point; other numbers rounded to 10 decimal places with trailing zeros removed: `=0.1+0.2` shows `0.3`, `=1/3` shows `0.3333333333`, `=2/3` shows `0.6666666667`. A negative zero shows `0`.
- **Text** as is, **errors** as their code (section 5).
- An empty cell shows nothing; a formula whose result is an empty cell (`=J20` when `J20` is empty) shows `0`.

### 4. Formulas

- Number literals (unsigned, as in section 2).
- References `A1`…`J20`, case-insensitive. A reference outside the grid (`A21`, `K1`) evaluates to `#REF!`.
- Operators from lowest to highest precedence: `+` `-`; `*` `/`; unary `-`. Binary operators are left-associative; parentheses group. Spaces between tokens are allowed.
- **Types:** arithmetic works on numbers: an empty cell is `0`, a text cell gives `#VALUE!`.
- Any other name (`=foo`) is `#NAME?`.

### 5. Errors

| Code | When |
|---|---|
| `#ERROR!` | syntax error: unbalanced parentheses, a missing operand, an empty formula |
| `#DIV/0!` | division by zero (by `0` or by an empty cell) |
| `#VALUE!` | wrong type |
| `#REF!` | a reference outside the grid |
| `#NAME?` | an unknown name |

An error used as an operand makes the result that error. When several errors meet, the one met first in left-to-right order wins.

### 6. Recalculation

After every change, every cell that depends on the changed cell — directly or through other cells — shows its new value, consistently even when one cell is reached through several paths.

### 7. Contract for automated testing

- Each grid cell is an element with `data-cell` set to its address in upper case (`data-cell="A1"` … `data-cell="J20"`); its `textContent`, trimmed, is exactly the displayed value and nothing else.
- The formula bar is an `<input>` with `id="formula-bar"`. Clicking a `data-cell` element selects it and puts its raw content into the formula bar; focusing the formula bar, typing and pressing Enter commits to the selected cell.
- No `alert`, `confirm` or `prompt` dialogs and no errors in the browser console.

---

## Stage 2 of 3: comparisons, ranges and functions

Extend your `index.html` from stage 1. Everything from stage 1 must keep working; the rules below are exact.

### 1. New literals and operators

- String literals in double quotes without escapes (`"ok"`); `TRUE` and `FALSE`. Booleans display as `TRUE` / `FALSE`.
- Comparison operators `=` `<>` `<` `>` `<=` `>=` → `TRUE` / `FALSE`. They have the **lowest** precedence, below `+` `-`.
- **Types:** arithmetic and comparison work on numbers: an empty cell is `0`, `TRUE` is `1`, `FALSE` is `0`, any text — even `"5"` — gives `#VALUE!`. Numbers are compared after rounding both to 10 decimal places (`=0.1+0.2=0.3` is `TRUE`).
- An unterminated string is a syntax error (`#ERROR!`).

### 2. Ranges

`A1:B3` is the rectangle between two corners given in any order. A range is allowed only as a function argument; anywhere else it is `#VALUE!`.

### 3. Functions

Names are case-insensitive. An unknown function (`=FOO(1)`) is `#NAME?`. A wrong number of arguments is a syntax error (`#ERROR!`).

- `SUM`, `AVERAGE`, `MIN`, `MAX` take one or more arguments. References and ranges contribute only the numbers they contain — text, booleans and empty cells in them are skipped. Any other argument is converted as in arithmetic. `SUM` of no numbers is `0`, `AVERAGE` of no numbers is `#DIV/0!`, `MIN` and `MAX` of no numbers are `0`.
- `IF(condition, then, else)`: `else` may be omitted (then it is `FALSE`); the condition is converted as in arithmetic (non-zero is true). **Only the chosen branch is evaluated**: `=IF(TRUE, 1, 1/0)` is `1`.

### 4. Errors in functions

An error used as a function argument — including an error cell inside a range — makes the result that error, except in the `IF` branch that is not taken. When several errors meet, the one met first in left-to-right order wins.

---

## Stage 3 of 3: circular references

Extend your `index.html` from stages 1 and 2. Everything from the previous stages must keep working; the rules below are exact.

- A new error code `#CIRC!`.
- Dependencies come from the formula text — every reference and every cell of every range, even in an `IF` branch that is not taken.
- Every cell that depends on itself, directly or through other cells, shows `#CIRC!`, and so does every cell that depends on such a cell. Example: `=IF(FALSE, H5, 7)` in `H5` is `#CIRC!`; `=SUM(H6:H8)` in `H6` is `#CIRC!`.
- When an edit breaks the cycle, these cells show normal values again, and so do the cells that depend on them.
- The page must never hang or throw on a cycle.
