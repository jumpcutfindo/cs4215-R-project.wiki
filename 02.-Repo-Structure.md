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

* **index.ts** is the main module of the interpreter, it defines how the interpreter environment is setup and exposes various interpret functions used in tests and in the frontend
* **main.ts** is the front end, handling user interaction and is the main entry point of our interpreter
* **parser.ts** provides a wrapper for the parsers in grammar/ 
* grammar/ contains the antlr4 grammar R.g4 and functionality to generate our joRdan AST from source code. 
* library/ contains R code that is loaded into the base environment in our interpreter at startup
* main/ contains the main typescript modules for representing R data and evaluating R code
* tests are self-explanatory

This largely is copied from the R trunk repository with a few minor differences:
* our entry points are directly under src/ for no real reason, but it is closer to index.html (our frontend) which is in the toplevel
* tests are in a separate directory (same level as src) in R, but we have them here since we run our tests in Typescript and co-locating them is once again more convenient
* R's parser and grammar are in main/ itself whereas we separate ours as it is generated and many generated files are unimportant for our interpreter

A reference of the available modules in joRdan can be found [here](https://github.com/jumpcutfindo/cs4215-R-project/wiki/Modules/).