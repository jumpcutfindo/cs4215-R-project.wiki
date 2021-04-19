A variety of modules (dervied from GNU R) have been implemented in joRdan.
- These modules contain the respective Primitive `do_...` functions seen in the Primitives table.
- These modules also contain any relevant functions that can be used throughout the other modules in the system.
- These modules are all under the `src/main` directory of the project repo.

# Module Reference
| Module        | Description   |
|:--------------|:--------------|
| `arithmetic.ts` | Handles the arithmetic (unary & binary operators) and mathematical primitives (trigo, log etc.) of joRdan. Largely wrappers for underlying Typescript functions, but handles vectorization, recycling, NA handling, etc. Contains utility functions and the main exported primops (`export const do_...`)  |
| `array.ts` | In R, handles vector operations with multiple dimensions (arrays, matrices). Our implementation does not support most array and matrix operations thus this module only exports the `do_length` primop. |
| `attrib.ts` | Exports the accessor and replacement primops for retrieving/modifying attributes on joRdan objects. Handles special attributes that require special-cased access/modification, for example the `names` attribute requires special checks when being set, and the `class` attribute must generate implicit classes when accessed. |
| `bind.ts` | Handles concatenation of vectors in joRdan (mainly exposes the `do_c` primop) |
| `builtin.ts` | Handles various core language builtin functions for lists and functions. In joRdan we only implemented the `do_makelist` primop from this module, which is the `list` function at the joRdan-user level |
| `character.ts` | Exposes character vector manipulation internal functions - grep, substrings, replacement, etc. Wrapped in base library. |
| `coerce.ts` | Handles type checking and coercion functions. |
| `copy.ts` | Handles copying of objects automatically performed when a replacement occurs on a joRdan object. |
| `dotdotdot.ts` | Handles functionalities related to the `dotdotdot` type. |
| `envir.ts` | Handles environment related functionalities - retrieving variables, finding functions, creating or updating bindings and creating new environments. Does not expose any joRdan-accessible primops. |
| `error.ts` | Handles error/warning options, throwing errors from evaluation and collecting warnings for reporting. |
| `generics.ts` | Handles the S3 generic system of R. Key exported functions: `do_inherits` - primop allowing user to check if objects inherit from given classes. `do_usemethod` - primop turning a function generic - dispatching to an appropriate function for the classes of an object if found, else falling back to a `default` method (if defined). `do_nextmethod` - primop used within a method to call the same method on an "earlier" class of the object, thus creating a loose inheritance system. `NextMethod()` is roughly equivalent to `super` in other languages. |
| `globals.ts` | Imports all primops from all modules and registers them as primitives/internals in the global symbol table in the `initPrimitives` function. **All joRdan primops can be viewed here, with their function arities and visibility information.** Also defines the `do_internal` and `do_primitive` primops which allow users to access these primitives and internals. |
| `logic.ts` | Handles logical operators - and, or, and their vectorized versions. Handles recycling, type coercion and NA handling as well. |
| `match.ts` | Handles matching of formals to arguments when closures are called. |
| `print.ts` | Handles the printing functionalities. |
| `promise.ts` | Handles wrapping arguments in promises before closure body evaluation, and evaluating these promises and saving the evaluation results to prevent duplicate evaluation. |
| `relop.ts` | Handles relational operators (also vectorized). |
| `seq.ts` | Handles construction of sequences via the `do_colon` primitive, which is bound to the `:` operator in joRdan. |
| `subset.ts` | Handles subset extraction and subset replacement. |
| `summary.ts` | Handles the summary functions. |
| `types.ts` | Contains the different type definitions of the types in joRdan. |
| `util.ts` | Contains utilities used internally, for iterating through linked lists, doing some type conversions and recycling vectors. |
| `values.ts` | Defines global constants used in joRdan - the global symbol table, constants like `RNull` and default environments like the global environment. Also defines constructors for RValues. |
