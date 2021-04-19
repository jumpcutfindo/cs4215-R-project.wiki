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

In addition to our code/data representation, we also define a `PrimOp` type, a function signature which is the common interface all primitive and internal joRdan functions conform to. More details in [Initialize Primitives and Internals](https://github.com/jumpcutfindo/cs4215-R-project/wiki/04.-Execution-Flow#initialize-primitives-and-internals).

In addition to `main/types.ts` we have [`main/values.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/main/src/main/values.ts) which exposes constructors for these types, instantiates a few global values such as `RNull` (singleton NULL value), `R_MissingArg` and `R_UnboundValue`, the Base, Empty and Global environments (more details at [Global Values](#global-values)), and the global symbol table alluded to earlier which all symbols are installed to.