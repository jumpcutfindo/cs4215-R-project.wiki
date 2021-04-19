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

When `setupR()` is called, it calls `initPrimitives()` from [main/globals.ts](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts). This loads all primitive symbols, with their associated functions from this primitive table and internal symbols with associated functions from this internal table into `R_SymbolTable`, together with some additional metadata, such as the arity of these functions as well as whether they cause their evaluation results to be printed out at the REPL.

### Evaluation
After parsing, the expressions will be passed to the evaluator. The evaluator will attempt to find the specified Primitive / Internal symbol (using [`install()`](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/values.ts#L67) in [main/values.ts](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/values.ts)) under `R_SymbolTable`, and the arguments will be passed to the specified TypeScript function for further evaluation.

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
    - `Vis.OnMut` - print output (but allow joRdan to adjust this)
  - `arity` - indicates the arity of the function. The `do_...` function can check the arity by using [`checkArity()`](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/util.ts#L278).
  - `variant` - indicates the variant of the function to be used. This uses an enum as defined in the relevant module where the `do_...` function has been implemented.


### Load Base R library

In addition to the primitive and internal functions written in C, R has an extensive base library that is loaded before any other R code and before the user session starts. This base library contains wrapper functions for internal functions as well as many utilities written in R itself. In R, to speed up the loading process, these base libraries are already evaluated and compressed into a binary format which can be quickly loaded at startup. 

In joRdan we can emulate this base library via a Typescript file, `library/base.R.ts`, which exports a single string containing our base R library code. This library code is then evaluated at startup in the [base environment](https://github.com/jumpcutfindo/cs4215-R-project/wiki/Environments) so these functions are available to the user.

The current joRdan base library is extremely minimal, being more of a proof of concept that this method of loading base libraries at startup works. Building on the base library is as simple as adding more function definitions to `library/base.R.ts`.


## Read-Eval-Print Loop

<img src="https://user-images.githubusercontent.com/28252911/114131382-1d5eca80-9935-11eb-8e5d-2a3b6d7cdd4b.png" width=700>