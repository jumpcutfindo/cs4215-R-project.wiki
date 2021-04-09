# Introduction to the Project
This is an implementation of the programming langauge R in TypeScript by **Hoe Chan Wei Daniel** and **Chin Synn Khee, Joash**.

R is an expression based, vector-oriented, functional language, well suited for scientific programming. It's primitive types are all 1-indexed vectors, making it easy to work with large amounts of data without having to write loops.

R is also a homoiconic language where function calls and entire programs are R objects which can be manipulated. This gives rise to powerful metaprogramming capabilities which allow library authors to write powerful Domain Specific Languages making working with data very convenient. Examples of such DSLs include the entire Tidyverse suite of libraries authored by Hadley Wickham, including the dplyr library for working with data frames and ggplot2 for creating plots.

# joRdan
This repository's wiki will describe the implementation details of our R implementation, known as **joRdan**. Note that while this implementation attempts to be as faithful as possible to the original implementation, we have taken some liberties as to our implementation due to time constraints on the project.

During the course of the project, we have implemented the following features of R:
### Evaluation semantics
- **joRdan** parses user input into expression objects that are evaluated to produce output
### Vectorised objects and operations
- **joRdan** boasts the same capabilities as R's vectorised functions, with most vectorised primitives for logical, numeric, integer and character data implemented
### R's Primitives and Internals system
- Similar to R, joRdan holds a Primitives and Internals table that maps different function names to their corresponding JavaScript functions in their respective modules
- The table is also able to specify the different properties of the functions
### Warning, errors and printing
- **joRdan** is able to print output in the same way as R:
  - Warnings are collected and printed at the end of evaluation
  - Errors will stop evaluation if they are thrown
  - Output is formatted in a way similar to R
### Extendable base libraries
- **joRdan** has enough features implemented at this point to be able to add in more of R's base libraries as required


# Differences from R
Here are some notable differences from R that **joRdan** has:
### Lack of statistical functionalities
- joRdan does not have random numbers, probability distributions or statistical aggregate functionalities.
### Lack of advanced types
- joRdan does not have an implementation for factors, data frames, matrices and arrays.
### No copy-on-modify semantics
- Instead of following R's convention of copying objects, which allows multiple references to a particular object until it has been modified, we copy the object every time it is modified.
### No generational garbage collection and reference counting
- We leave it up to JavaScript's garbage collector to handle any unused objects remaining in memory.


# Developer Guide

The following is meant to be a guide to the joRdan codebase structure and architecture. This hopefully will be useful for contributors to quickly understand how the interpreter works and where key functionalities are implemented.

## Repo Structure

joRdan's project structure is closely modelled after that of the GNU R repository found [here](https://svn.r-project.org/R/trunk/src/). The main source code is found in [src](https://github.com/jumpcutfindo/cs4215-R-project/tree/main/src), which has the following structure:

```
src
│   index.ts
│   main.ts
|   parser.ts    
│
└───grammar
│   │   ASTVisitor.ts
│   │   RParser.ts
|   │   ...
|
└───library
│   │   base.R.ts
│   
└───main
│   │   arithmetic.ts
│   │   array.ts
│   │   ...
│
└───tests
    │   ...
```

* index.ts is the main module of the interpreter, it defines how the interpreter environment is setup and exposes various interpret functions used in tests and in the frontend
* main.ts is the front end, handling user interaction and is the main entry point of our interpreter
* parser.ts provides a wrapper for the parsers in grammar/ 
* grammar/ contains the antlr4 grammar R.g4 and functionality to generate our joRdan AST from source code. 
* library/ contains R code that is loaded into the base environment in our interpreter at startup
* main/ contains the main typescript modules for representing R data and evaluating R code
* tests are self-explanatory

This largely is copied from the R trunk repository with a few minor differences:
* our entry points are directly under src/ for no real reason, but it is closer to index.html (our frontend) which is in the toplevel
* tests are in a separate directory (same level as src) in R, but we have them here since we run our tests in Typescript and co-locating them is once again more convenient
* R's parser and grammar are in main/ itself whereas we separate ours as it is generated and many generated files are unimportant for our interpreter

## Core Data Representation

All types used in joRdan are declared in [`main/types.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/types.ts). joRdan has a unified data representation for both code and data (being "homoiconic") thus joRdan has only a single union type, `RValue`, which encompasses all types including typical user-level `Int` and `Logical`, and language constructs like `Name` (symbols) and `Language` (function applications). 

A brief summary of the types:

* `Nil` - The NULL value, denoting the empty value as well as empty list. Exists as a single global value
* `PairList` - A list made of cons cells holding key-RValue pairs. Used extensively as a data structure in joRdan internals such as for formal arguments of a function or to represent arguments of a function call (`Language` objects - see below)
* `Name` - symbols in the language which are variable bindings. Each unique symbol is shared globally via a global Symbol table. `Name` objects representing language primitives, such as `if` or assignment (`<-`) also contain references to these primitive functions.
* `List` - A more efficient list of RValues, containing an array of RValues mainly used at the R level
* `Logical`, `Int`, `Real`, `Character` - Vector primitives. Note that in R, all these types can contain missing data represented as NA, which we express using `null` in joRdan. Furthermore joRdan being written in Typescript we only have a single number type which is used for both `Int` and `Real`. The inclusion of null forces us to use boxed arrays instead of the more efficient TypeArrays.
* `Env` - The type of Environments, which are `Name`-`RValue` mappings in which we evaluate joRdan programs.
* `Builtin`, `Special`, `Closure` - Function types (more details [TODO]())
* `Prom` - Promise objects used to implement lazy function argument evaluation (more details [TODO]())
* `DotDotDot` - A special type also related to function evaluation. Uses the same Linked list implementation as `PairList`s
* `Language` - Function calls, represented as `PairList`s with the first element being the function and the subsequent being arguments.
* `Expression` - A joRdan AST. `Expression` objects are a `List` of RValues being the result of parsing joRdan programs, mostly consisting of either literal values (e.g. `Name`, `Int`, etc.) or function calls (`Language` objects)

In addition to our code/data representation, we also define a `PrimOp` type, a function signature which is the common interface all primitive and internal joRdan functions conform to. More details in [Initialize Primitives and Internals](#initialize-primitives-and-internals).

In addition to `main/types.ts` we have [`main/values.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/values.ts) which exposes constructors for these types, instantiates a few global values such as `RNull` (singleton NULL value), `R_MissingArg` and `R_UnboundValue`, the Base, Empty and Global environments (more details at [Global Values](#global-values)), and the global symbol table alluded to earlier which all symbols are installed to.

## Execution flow

When the user loads the webpage the following setup happens:

<img src="https://user-images.githubusercontent.com/28252911/114131360-15068f80-9935-11eb-8d9c-c93761a8b844.png" width="800">

### Global Values

setupR() is a function exposed by [`index.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/index.ts). When our joRdan modules are imported, the global values are initialized, which are singleton constants shared throughout the interpreter. This includes the following:

* RNull - the only Nil value
* R_MissingArg - a special `Name` used to indicate missing arguments in functions or unmatched formal arguments
* R_UnboundValue - another special `Name` used to indicate the lack of a variable binding for some symbol
* R_EmptyEnv, R_BaseEnv, R_GlobalEnv - special environments loaded before the user can execute programs in the global environment. More details in [Environments](https://github.com/jumpcutfindo/cs4215-R-project/wiki/Environments)
* R_LastValueSymbol - a special symbol `.Last.value` available to users to retrieve the last evaluated value.
* R_SymbolTable - the global store of symbols. Ensures the interpreter always retrieves the same original `Name` in any context instead of constructing a new `Name`. This enables us, for example, to guarantee that the `if` symbol is always the original `if` defined in [Initialize Primitives and Internals](#initialize-primitives-and-internals) with the correct reference to the primitive function.

### Initialize Primitives and Internals

When setupR() is called, it calls initPrimitives() from [`main/globals.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/globals.ts). This loads all primitive symbols, with their associated functions from [this primitive table](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts#L24) and internal symbols with associated functions from [this internal table](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/globals.ts#L174) into R_SymbolTable, together with some additional metadata, such as the arity of these functions as well as whether they cause their evaluation results to be printed out at the REPL.

...

### Load Base R library

In addition to the primitive and internal functions written in C, R has an extensive base library that is loaded before any other R code and before the user session starts. This base library contains wrapper functions for internal functions as well as many utilities written in R itself. In R, to speed up the loading process, these base libraries are already evaluated and compressed into a binary format which can be quickly loaded at startup. 

In joRdan we can emulate this base library via a Typescript file, `library/base.R.ts`, which exports a single string containing our base R library code. This library code is then evaluated at startup in the [base environment](https://github.com/jumpcutfindo/cs4215-R-project/wiki/Environments) so these functions are available to the user.

The current joRdan base library is extremely minimal, being more of a proof of concept that this method of loading base libraries at startup works. Building on the base library is as simple as adding more function definitions to `library/base.R.ts`.


## Read-Eval-Print Loop

<img src="https://user-images.githubusercontent.com/28252911/114131382-1d5eca80-9935-11eb-8e5d-2a3b6d7cdd4b.png" width=700>