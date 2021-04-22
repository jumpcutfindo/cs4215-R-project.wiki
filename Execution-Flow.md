## Overview
When the user loads the webpage the following setup happens:

<img src="https://user-images.githubusercontent.com/28252911/114131360-15068f80-9935-11eb-8d9c-c93761a8b844.png" width="800">

### Global Values

setupR() is a function exposed by [`index.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/index.ts). When our joRdan modules are imported, the global values are initialized, which are singleton constants shared throughout the interpreter. This includes the following:

* RNull - the only Nil value
* R_MissingArg - a special `Name` used to indicate missing arguments in functions or unmatched formal arguments.
* R_UnboundValue - another special `Name` used to indicate the lack of a variable binding for some symbol.
* R_EmptyEnv, R_BaseEnv, R_GlobalEnv - special environments loaded before the user can execute programs in the global environment. More details in [Environments](https://github.com/jumpcutfindo/cs4215-R-project/wiki/Environments).
* R_LastValueSymbol - a special symbol `.Last.value` available to users to retrieve the last evaluated value.
* R_SymbolTable - the global store of symbols. Ensures the interpreter always retrieves the same original `Name` in any context instead of constructing a new `Name`. This enables us, for example, to guarantee that the `if` symbol is always the original `if` defined in [Initialize Primitives and Internals](#initialize-primitives-and-internals) with the correct reference to the primitive function.

## Initialize Primitives and Internals

When `setupR()` is called, it calls `initPrimitives()` from [main/globals.ts](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts). This loads all primitive symbols, with their associated functions from this primitive table and internal symbols with associated functions from this internal table into `R_SymbolTable`, together with some additional metadata, such as the arity of these functions as well as whether they cause their evaluation results to be printed out at the REPL. More details of how these primitive functions can be accessed and called from joRdan will be given in the next section on the [Read Eval Print Loop](#read-eval-print-loop).

### Structure of Primitives and Internals
Each primitive is created via the [`primitiveSymbol()`](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts#L221) function in [main/globals.ts](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts). Each Internal is created via the [`internalSymbol()`](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts#L196) function in main/globals.ts. These functions takes in the following parameters:

`primitiveSymbol(name, value, type, settings)`
`internalSymbol(name, value, type, settings)`
- `name` - the name of the function in joRdan that corresponds to this Primitive
- `value` - the function that corresponds to this Primitive
  - The name of the functions follow the convention of the functions as implemented in R: `do_...`
- `type` - either "builtin" or "special". This determines whether the arguments supplied are to evaluated immediately or given as expressions to the `do_...` function.
  - builtin - the arguments will be evaluated before being passed to the `do_...` function
  - special - the arguments are not evaluated and passed as expression objects to their `do_...` functions
- `settings` - a variety of parameters that are supplied to the primitive function
  - `visibility` - indicates whether the result of the evaluation should be printed or not.
    - `Vis.On` - print output
    - `Vis.Off` - do not print output
    - `Vis.OnMut` - print output (but allow subsequent functions called to modify the visibility)
  - `arity` - indicates the arity of the function. The `do_...` function can check the arity by using [`checkArity()`](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/util.ts#L278). -1 indicates variable arity.
  - `variant` - indicates the variant of the function to be used. This uses an enum as defined in the relevant module where the `do_...` function has been implemented. This is used mainly where multiple primitives are very similar, thus sharing the same `do_...` function, and the function then has slightly different behavior/output based on the `variant` called. Not all primitives have variants.


### Load Base R library

In addition to the primitive and internal functions written in C, R has an extensive base library that is loaded before any other R code and before the user session starts. This base library contains wrapper functions for internal functions as well as many utilities written in R itself. In R, to speed up the loading process, these base libraries are already evaluated and compressed into a binary format which can be quickly loaded at startup. 

In joRdan we can emulate this base library via a Typescript file, `library/base.R.ts`, which exports a single string containing our base R library code. This library code is then evaluated at startup in the [base environment](https://github.com/jumpcutfindo/cs4215-R-project/wiki/Environments) so these functions are available to the user.

The current joRdan base library is extremely minimal, being more of a proof of concept that this method of loading base libraries at startup works. Building on the base library is as simple as adding more function definitions to `library/base.R.ts`.


## Read-Eval-Print Loop

<img src="https://user-images.githubusercontent.com/28252911/114131382-1d5eca80-9935-11eb-8e5d-2a3b6d7cdd4b.png" width=700>

When users enter a line into the REPL, their input (a string) is passed to the `interpret` function in [`index.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/index.ts). This function then parses the input program into an `Expression` RValue (which is a list of joRdan expressions to be evaluated), then sequentially evaluates each expression, and collects the evaluation output, errors and warnings, and finally outputs these to the browser interface.

### Parsing

joRdan's grammar is defined in [`grammar/R.g4`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/grammar/R.g4). Notably it is whitespace insensitive (including newlines). However unlike R's grammar which has optional semicolons as expression separators (newlines also work), joRdan requires semicolons.

Another thing to note is joRdan's AST is not a separate data structure, but is a regular RValue (an `Expression` type, equivalent to a `List` of RValues to be evaluated).

### Evaluation

All joRdan expressions are evaluated in the context of the Global Environment. The implementation of evaluation is in the [`Reval`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/eval.ts#L19) function.

#### Evaluation Context

Since `Reval` may be called multiple times during evaluation of a single expression, we make use of a global [`EvalContext`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/EvalContext.ts) to keep track of certain evaluation state. EvalContext contains the following:

* R_Visible - determines whether the evaluation result should be printed out or returned invisibly. By default all values are visible (will be printed), however in function evaluation joRdan primitives and internals can set R_Visible on and off, or even defer the visibility to subexpressions evaluated. Changing visibility is possible from joRdan itself via wrapping the evaluation result in the `invisible` primitive.
* R_PendingPromises - a stack of promises being evaluated. Promises are thunks in joRdan consisting of an unevaluated expression and the environment to evaluate the promise in. In evaluating promises, it may require more promises to be evaluated first. A global stack is thus used to detect if a cycle exists (thus recurring endlessly as evaluating one promise requires first evaluating itself).
* CallStack - A simple runtime stack frame keeping track of the current stack of `Language` objects (function calls) being evaluated. Used to maintain information about parent contexts, used for 2 purposes:
  * In warning reporting from internal functions such as type coercions, the [`warn`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/error.ts#L25) function obtains the information of the currently evaluating function to give detailed reports.
  * In implementing generic functions via the `UseMethod` primitive, implemented in [`main/generics.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/generics.ts#L69), the method dispatched to needs to replace the original closure that was called (the generic function), with same arguments and in the same environment. Thus the CallStack is searched for the parent closure at the time when `UseMethod` is called.


