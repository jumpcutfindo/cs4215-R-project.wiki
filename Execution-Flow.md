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

At the beginning of an evaluation, `R_Visible` is set to `On`, the default. Most value types (integers, doubles, characters, logicals, environments, expressions, lists, pairlists, function types, NULL) evaluate to themselves and simply return as such, hence the value is printed out. The remaining object types, `Name`, `Language` and `Promise` have different evaluation schemes.

#### Evaluating `Promise` objects

`Promises` contain the environment they are supposed to be evaluated in, as well as the expression they are supposed to evaluate from. The [`forcePromise`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/promise.ts) function simply updates the pending promises information in the global `EvalContext` (erroring if a cycle has been detected) and then evaluates the promise in the promise environment.

#### Evaluating `Name` objects

`Name`s are simply bindings to values which could be in the current environment, or any parent environments until the base environment. Evaluating a name simply involves searching each environment, then its parent, in [`findVar`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/envir.ts#L53) until the empty environment is reached, which errors if `findVar` returns `R_UnboundValue`, a sentinel value indicating no binding to this symbol. The bound RValue could be a promise, thus a `forcePromise` is called on the bound value before returning.

An exception to this mechanism are the special names of the form `..n` where n is an integer. These are special variables not assigned to, but can be used within functions with `...` (dotdotdot) parameters, to refer to the nth value within this `...` list of arguments.

#### Evaluating function calls

In a function call the function itself must first be evaluated. Primitive Operations (builtin or specials) have underlying functions with the common signature `(call, op, args, env) => RValue`. Builtins first evaluate all their arguments before calling this function while Special functions do not, and both types of functions set the visibility according to the property of the function (refer to `main/globals.ts` for the reference to all the primitive functions and their visibilities). Most of the remaining modules in the repository are dedicated to implementing various language features exposed in joRdan as these primitive operations.

On the other hand joRdan-defined closures are evaluated differently:
1. The arguments are wrapped into promises (capturing the current evaluation environment)
2. The arguments are matched with the closure formals (the algorithm is found in [`main/match.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/match.ts#L23)
3. A new environment is created for function execution with these arguments and additional supplied variables (for generic functions, more explained later at [Evaluating Generics](#evaluating-generics)
4. The function body is evaluated in the new environment

The following are a few special types of functions that are handled in a special way

#### Evaluating Internals/Primitives

Internals and Primitives are Typescript functions with type `PrimOp` (defined [here](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/types.ts#L150)) named following the GNU R C implementation's `do_...` convention. For example the `if` expression is implemented in the function [`do_if`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/eval.ts#L170).

Internals and Primitives are implemented as the largely similar `Builtin` and `Special` types, which only differ by how they evaluate their arguments. `Builtin` objects evaluate their arguments first, while `Special` objects do not evaluate their arguments.

Primitives are directly bound to variables in joRdan's base environment, and are thus accessible and called directly. For example, given a program 

```R
x <- "a string";
```

1. The program is parsed as `"<-"(x, "a string")`, a call to the `"<-"` function with arguments `x` and `"a string"`
2. The function definition of `"<-"` is looked up, eventually finding the `Special` object (the primitive) `"<-"` is bound to in the base environment. The `Special` object has a reference to the Typescript function [`do_set`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/eval.ts#L423) which implements assignment, stored in the field `jsFunc`
3. `do_set` is directly applied to the arguments in [this line](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/eval.ts#L72) in `Reval`

On the other hand, Internal functions are stored on the `internal` field in the `Name` objects which is not directly accessible from joRdan. The function call must be wrapped in a call to the special primitive `.Internal`, e.g. to access the internal `tolower` function one must call it like 

```R
.Internal(tolower(x));
```
Instead of 
```R
tolower(x); # attempts to find a tolower function defined in joRdan or a primitive in the base environment instead
```
The internal primitive then accesses the `internal` field of the `tolower` `Name` object, which contains the `do_tolower` Typescript function and then calls this function here in the [`.Internal`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/globals.ts#L276) implementation, `do_internal`.

Something notable here as well is how both toupper and tolower internal functions actually call the same primitive `do_tolower` (reference [here](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/globals.ts#L183-L184)). They are distinguished by the `variant` specified (`CHAR_OPTYPE.UPPER` vs `CHAR_OPTYPE.LOWER`), which is checked in the implementation of `do_tolower` [here](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/character.ts#L43).

To get more examples of how `.Internal` is used to access internal functions, look at the base library which largely consists of wrappers for internal functions.

#### Evaluating Return/Break/Next

Return, break and next are implemented in R using `longjmp`. If we were to copy the semantics of such nonlocal jumps in Typescript, we would have to use exceptions which is unintuitive. Instead we implement these using special return values [here](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/eval.ts#L222-L273) which can be checked using the predicates `isReturn`, `isBreak` and `isNext`. These are checked after each evaluation in a brace expression `{...}` ([ref](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/eval.ts#L373)), within loops and at the end of function evaluations, the return value is unwrapped.

#### Evaluating Replacement functions

Replacement functions are functions with names ending with `<-`, such as `names<-`. Many primitives are replacement functions, such as `[<-`, `names<-`, `$<-`, but users can easily define them by naming their functions to end with `<-` like this:

```R
`addvalue<-` <- function(x, value) {
  x + value;
};
```
The idea of replacement functions is they "modify" (hence the name "replacement") their first argument, by returning an object largely similar to it, with some part of it changed. For example, `names<-` returns a copy of its first argument, with it's `names` attribute set to the 2nd argument.  
While replacement functions can be called normally using their actual names, e.g.

```R
x <- c(1,2,3);
x <- `addvalue<-`(x, 2);
x; # x is now c(3,4,5)
```

R allows users to express this pattern in a more intuitive way:

```R
x <- c(1,2,3);
addvalue(x) <- 2;
x; # x is now c(3,4,5)!
```

How this works is when the left hand side of an assignment is a function call (such as in `addvalue(x) <- 2;` - the left hand side is a function call `addvalue(x)`), R searches for a replacement function with that name (by appending `<-`) and then translating the call somewhat like this (somewhat because as with all things, the actual implementation in GNU R is much more complex):

```R
addvalue(x) <- 2;
# becomes
x <- `addvalue<-`(x, 2);
```

This is immensely useful for achieving an imperative-like syntax in a functional language where everything is a function. For example assignment within a vector uses the replacement function `[<-` which is translated like this:

```R
arr[4] <- 2;
# becomes
arr <- `[<-`(arr, 4, 2);
```

Thus allowing many things to be expressed succinctly with only functions. Furthermore, this transformation process is recursively applied, thus multiple replacement functions can be combined to express complex replacements easily. For example, to change the 2nd `name` of some vector `x` to "second", one can combine the `names<-` replacement function and the `[<-` replacement function like this:

```R
names(x)[2] <- "second";
# becomes
x <- `names<-`(x, `[<-`(names(x), 2, "second"));
```
which produces the correct effect of changing the 2nd element of the `names` attribute of `x`!

joRdan allows similar function transformation, largely following R's implementation (with some simplifications). The functionality is implemented by the [`applydefine`](https://github.com/jumpcutfindo/cs4215-R-project/blob/7043a280474a31647e6de58b05dd9edad1df411e/src/main/eval.ts#L448) function.

#### Evaluating Generics

Generic functions are simply closures that call the `UseMethod` primitive. For example look at the `print` generic implemented in the base library:

```R
print <- function(x)
{
    UseMethod("print");
};
```
The implementation of `UseMethod` (`do_usemethod`) is in [`main/generics.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/generics.ts). 

Methods for specific classes are implemented for this generic function simply by defining functions with the name of the generic followed by the name of the class. E.g. `print.foo` is a method for `print` implemented for objects with class `"foo"`. Generic functions can have a default implementation which is called if no method is found for any of the object's classes, e.g. `print.default`

`UseMethod` dispatches on the first argument. UseMethod finds the first class in the classes of an object that has a method for this generic function, and evaluates this method in place of the original closure. This means it uses the same arguments and is evaluated in the same environment. This is achieved using the `CallStack` found in the global `EvalContext`. If no appropriate method is found it falls back to the default method, and if no default method exists an error is thrown.

When calling the method, `UseMethod` also injects a few additional local variables pertaining to the current execution context - `.Generic`, `.Method` and `.Class`. These variables are all `character` objects containing information about what is the current generic function being evaluated, the method dispatched to and the classes of the dispatching object respectively.

`NextMethod` is used to "inherit" behavior from other classes. Using the `.Class` variable injected by `UseMethod`, a method can call `NextMethod` to invoke the method implementation of the next class of the object with a method for this given generic function.