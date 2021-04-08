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