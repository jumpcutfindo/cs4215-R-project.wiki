Environments are the context within which joRdan expressions are evaluated. The definition of the `Env` type can be found in [`main/types.ts`](https://github.com/jumpcutfindo/cs4215-R-project/blob/3753b27867d53281dd38a8c6d1ed4054a7490316/src/main/types.ts#L64). Each environment consists of a Map from `Name`s to `RValue`s as well as a parent environment. 

joRdan has 3 core environments - the Empty Environment, Base Environment and Global Environment.

### Empty Environment

The empty environment is a placeholder environment, functioning as a parent for environments which do not want an enclosing parent scope. The empty environment cannot contain any variable bindings and it's own parent is `RNull`.

### Base Environment

The base environment is the toplevel environment in any running R session. It contains core language construct definitions such as control flow (`if`, `for`, `while`, etc.), assignments (`<-` and `<<-`), function definition and more. The parent of the base environment is the empty environment.

The base environment is special in that variables in the base environment can be bound to values in 2 ways - within the frame as a `Name => RValue` mapping, or directly bound to the `Name` itself (implemented as a field within the `Name` object). Direct bindings to `Name` objects are used for primitive bindings so the original definition is always retrievable (via the `.Primitive` primitive) and not overwritten in some assignment, e.g. if one assigns to `if` in the base environment like 

```R
# Changing `if` to always evaluate to the consequent
`if` <<- function(condition, iftrue, iffalse) iftrue;
```

The global symbol table ensures `Name` objects always refer to the same object, i.e. the `if` symbol always refers to the same unique `Name` defined at the program startup, thus the primitive functions are always accessible.

### Global Environment

The user's workspace which is initially empty. User programs are evaluated in the Global Environment, thus regular assignments, e.g. `x <- 1` will create bindings in the Global Environment. The parent of the global environment is the base environment, allowing user programs to access functions and variables defined in base.

## Search path

When a symbol (`Name`) is evaluated, it searches the current environment for a binding. If not found, it successively searches the chain of parent environments until the Base Environment, where if it is still not found the `Name` is checked whether it contains a primitive definition. If no definition is found it returns `R_UnboundValue`. This sequence of environments is known as the search path. Note that the search path need not begin from the global environment - for example closure execution involves creating a new local environment whose parent is the environment in which the closure was defined - usually the Global Environment.

For example this session results in the following environment search path structure:

```R
# Assigning 1 to x in the global environment
x <- 1;
```

<img src="https://user-images.githubusercontent.com/28252911/114140695-366e7800-9943-11eb-9f12-9df10d5c72c9.png">

## Features in R missing from joRdan

The following features are not fully implemented in joRdan yet.

### First Class Environments

In R environments are regular values that can be passed to functions and assigned to. They behave similar to named lists whereby one can directly assign values to them, e.g.

```R
> .GlobalEnv$x <- "hello"
> x
[1] "hello"
```
and one can create new environments, modify environments of functions and more.
In joRdan we are capable of exposing our internal `Env` type to users, however we lack joRdan-level functions to allow users to manipulate them due to the small scope of primitives we have implemented.

### Attaching environments to Search path

In R, one imports packages via the `library` function. This function loads the environment containing the package definitions and then calls `attach`, an internal function which modifies the search path as follows:

1. Gets the current parent of the Global Environment and set the parent of the new package to be this environment
2. Sets the parent of Global Environment to this package environment

In effect, `attach` inserts a new environment in the search path directly above the Global Environment. Thus following the earlier session, if one were to invoke the following, it would result in this search path:

```R
library(a)
```
<img src="https://user-images.githubusercontent.com/28252911/114144367-d75f3200-9947-11eb-82ff-f502f78b3f68.png">
