A variety of modules (dervied from GNU R) have been implemented in joRdan.
- These modules contain the respective Primitive `do_...` functions seen in the Primitives table.
- These modules also contain any relevant functions that can be used throughout the other modules in the system.
- These modules are all under the `src/main` directory of the project repo.

# Modules
| Module        | Description   |
|:--------------|:--------------|
| `arithmetic.ts` | Handles the arithmetic (unary & binary operators) and mathematical functions (trigo, log etc.) of joRdan. |
| `array.ts` | Handles the array related functionalities. |
| `attrib.ts` | Handles the attribute related functionalities. |
| `bind.ts` | Handles binding in joRdan (specifically the `c` function) |
| `builtin.ts` | Handles various core language builtin functions for lists and functions. |
| `character.ts` | Handles the string manipulation base library. |
| `coerce.ts` | Handles type checking and coercion functions. |
| `copy.ts` | Handles copying. |
| `dotdotdot.ts` | Handles functionalities related to the `dotdotdot` type. |
| `envir.ts` | Handles environment related functionalities. |
| `error.ts` | Handles errors and warnings. |
| `generics.ts` | Handles the S3 generic system of R. |
| `globals.ts` | Handles the Primitive and Internal functionalities (the table, functions related to it). |
| `logic.ts` | Handles the logic related functionalities. |
| `match.ts` | Handles matching of formals to arguments. |
| `print.ts` | Handles the printing functionalities. |
| `promise.ts` | Handles promises. |
| `relop.ts` | Handles relational operations. |
| `seq.ts` | Handles sequences (specifically the `:` function). |
| `subset.ts` | Handles subset extraction and subset assignment. |
| `summary.ts` | Handles the summary functions. |
| `types.ts` | Contains the different type definitions of the types in joRdan. |
| `util.ts` | Contains utilities for the various modules to utilise. |
| `values.ts` | Contains the base values for joRdan. |
