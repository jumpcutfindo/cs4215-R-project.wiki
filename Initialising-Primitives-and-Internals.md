# Setting up the tables
When `setupR()` is called, it calls `initPrimitives()` from [main/globals.ts](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts). This loads all primitive symbols, with their associated functions from this primitive table and internal symbols with associated functions from this internal table into `R_SymbolTable`, together with some additional metadata, such as the arity of these functions as well as whether they cause their evaluation results to be printed out at the REPL.

# Evaluation
After parsing, the expressions will be passed to the evaluator. The evaluator will attempt to find the specified Primitive / Internal symbol (using [`install()`](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/values.ts#L67) in [main/values.ts](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/values.ts)) under `R_SymbolTable`, and the arguments will be passed to the specified TypeScript function for further evaluation.

# Structure of Primitives and Internals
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
