# tabuada

Excel's math, done by you :)

## What?

`tabuada` is a spreadsheet engine in OCaml, using only the standard library.
It opens real `.xlsx` files, with its own ZIP reader, inflate and XML parser,
recalculates every formula, and saves the result back. It ships as a library,
a CLI (`tabuada recalc book.xlsx`) and a terminal spreadsheet for browsing
and editing.

It covers Excel's formula language: references across sheets, named ranges,
structured table references, dynamic arrays with spilling, `LET` and `LAMBDA`,
and several hundred built-in functions.

## Why?

Excel is the most widely used programming environment in the world, and its
semantics live only inside Excel. Every `.xlsx` file saved by Excel also
contains the value of each formula it computed, so Excel grades every cell
for free.

## Hardcore feature

An incremental recalculation engine with Excel's exact semantics:

- A dependency graph over a million cells that recalculates only what changed,
  including dynamic dependencies (`INDIRECT`, `OFFSET`) and spilled ranges
- Dynamic arrays: spill ranges, `#SPILL!` conflicts, and array broadcasting
- Iterative calculation for circular references, using the iteration limit
  and tolerance stored in the file
- Excel's numeric quirks: 15 significant digits, its rounding in display and
  comparisons, the 1900 date system with its leap-year bug, and its error
  propagation rules

## Verifiable

- On a corpus of real-world `.xlsx` files saved by Excel (the public Enron
  spreadsheet corpus plus financial models), `tabuada`'s recalculated values
  match the values Excel cached in the files, cell for cell. Volatile
  functions (`RAND`, `NOW`, `TODAY`) are fed the values saved in the file
  instead of being recalculated.
- Files written by `tabuada` open in Excel with no repair prompt, and Excel's
  recalculation of them gives the same values.
- Changing one input cell in a million-cell model recalculates in under
  100 ms, and only the dependent cells are touched.
- Property tests check that a full recalculation and an incremental one always
  agree.

## Scope

About 6 weeks: ZIP, inflate and XML; workbook model and formula parser;
dependency graph and incremental recalculation; built-in functions; dynamic
arrays and iteration; corpus grading and terminal UI.
