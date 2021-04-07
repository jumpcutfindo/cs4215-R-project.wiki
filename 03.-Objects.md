## 3.1. Basic types

### 3.1.1. Vectors

- Vectors can be thought of as variable length arrays that hold data. Vectors are 1-indexed.
    - Each atomic value in the array can be accessed using operations such as `x[5]` (more on this in indexing).
- joRdan has four basic ('atomic') vector types: *logical, integer, numeric, character.*
    - Variation from actual R — we have excluded *complex* and *raw* data types from our implementation as they are rarely used.
    - The atomic types follow a type hierarchy of character > numeric > integer > logical. i.e. the logical TRUE widens to 1L (integer), which can widen to 1 (numeric) which lastly widens to "1" (character).
- Single numbers (e.g. `4`) and simple strings (e.g. `Hello world!`) are still considered vectors of length 1. Vectors of length 0 are possible.
- Vectors are most commonly constructed via the "c" primitive function, which combines vectors of the same type (widening if needed so that all arguments have the same type). E.g. `c(1,2,3)` produces a numeric vector of length 3, containing 1, 2 and 3.
- String vectors are character vectors; a single element of a character vector is referred to as a *character string*.
- All atomic vector types can contain missing data, denoted as `NA`. E.g. `c(1, NA, 3)` is a numeric vector of length 3, with a missing 2nd value.

### 3.1.2. Lists

- Lists are another way to store data in joRdan.
- Lists have elements, each of which can contain any type of R object. Lists can be thought of as a generic vector holding arbitrary R objects instead of elements of the same type.
- List elements can be accessed using three different indexing operations (`[`, `[[`, `$`, further elaborated in indexing section).

### 3.1.3. Language & symbol objects

- Symbols are bindings to data in environments. E.g. if we do `x <- 4` then x is a symbol in the global environment bound to the numeric vector 4. Symbols evaluate to the value they are bound to and thus are not commonly seen when programming in joRdan, but can be exposed and manipulated via metaprogramming (see `quote`)
- joRdan's rules for valid symbols are:
    - consist of alphanumeric characters, the period `.` and underscore `_` and begins with either a letter or a period followed by not a number. E.g. `hello123` `.dot_dot` are valid, but `.12hello` and `hello world` is not.
    - Invalid names can also be used as names by wrapping them in backticks. Thus ``.12hello`` and ``hello world`` can be used as variables
- Language objects are function calls, that evaluate to the result of applying the given function to the supplied arguments. Also not commonly seen but can be expressed and manipulated via `quote` as well.

### 3.1.4. Expression objects

- Expression objects represent joRdan programs. They are the result of `parse` and are simply lists of joRdan values that can be evaluated in sequence via `eval`

### 3.1.5. Function objects and Promises

- All language constructs in joRdan are in fact implemented as functions - including assignment (`<-`), conditions (`if` statements), loops and even blocks `{`!
- JORDAN has 3 function types - specials, builtins and closures.
- Closures are functions defined in joRdan itself - base library and user-defined functions. Closures comprise of formals, the function body and its enclosing environment. Closures are first class values in joRdan , meaning they can be passed as arguments, returned from closures and even mutated dynamically.
- Closures are *lazy*, meaning that they do not evaluate their arguments unless necessary. This is achieved by wrapping each argument in a promise object (i.e. a thunk in R terminology) which is evaluated as necessary.
- Builtins are javascript functions that are not lazy - they evaluate all arguments before applying.
- Specials are javascript functions that also do not evaluate their arguments before application. They are used to implement most language constructs that have evaluation semantics that require not evaluating all arguments beforehand, such as conditions and loops.
- Builtins and Specials can be Primitive or Internal. Primitive functions can be called directly, making them more efficient, but Internal functions can only be called via the `.Internal()` primitive function. Internal function calls are usually wrapped up in regular closures, which allows default arguments to be supplied or type coercions to be performed before passing on to the internal function.

### 3.1.6. NULL

- JORDAN consists of a special type `NULL`.
- It can used to represent the absence of an object; however, do not confuse it with a vector of length 0.
- The `NULL` object has no type and no modifiable properties.
- JORDAN only has one `NULL` object, to which all instances refer.
- Attributes cannot be set on `NULL`.

### 3.1.7. Dotdotdot

- JORDAN has a special object, '...' that appears in parameter lists of function definitions and within the function body. If the function's formals includes the dotdotdot, when the function is called, all supplied arguments that do not match the function formals precisely (positionally or by exact naming) will be collected into the dotdotdot object, which is like a list, and can be passed to other functions called within the function body. This allows, for example, a function `f` to call another function `g` that has a lot of configuration parameters, while allowing the user to specify these parameters and simply pass them along without cluttering the interface of `f`.
- If a dotdotdot object exists in scope (e.g. in the body of a function with it as a formal), then `..1`, `..2`, etc. are special symbols that refer to the corresponding values within the dotdotdot object positionally.

### 3.1.8. Environments

- Environments contain bindings of symbols to R objects. Unlike other R objects, environments do not have copy on modify semantics (more in section 4). This means environments are mutated in place when assignments occur.
- All environments have a parent environment, thus forming a tree structure called the search path
- In the default JORDAN shell or in script execution, the execution environment is the global environment. Any attached library's namespace will become the parent of the global environment and the child of whatever preceding library was attached, finally ending at the base environment where core language objects are defined (such as control flow and operators), and the parent of the base environment is the empty environment, whose parent is NULL.

### 3.1.9. Pairlist objects

- Pairlists are similar to linked lists: they have a `next` pointer that points to the next item in the list.
- Used extensively in the internals of JORDAN (e.g. passing arguments) but rarely seen at language level as they are much less efficient than Lists.
- Elements can be accessed using the same `[[]]` or `$` syntax

## 3.2. Attributes

- All objects except `NULL` can have arbitrary metadata attached to them
- Attributes are stored as a pairlist, where all elements are named and should be thought of as key: value pairs
- A listing of the attributes of an object can be obtained using `atttributes(x)`, and can be set using `attributes(x)<-`.
- Individual attributes can be accessed using `attr` and `attr<-`.
- Some attributes have special accessor functions that should be used whenever available (e.g. the `names` and `names<-` functions to get and set names on vectors and lists)
- Some attributes are specially considered (e.g. `dim`), and R will intercept calls that are relevant to these special attributes to enforce certain checks.
- Attributes are used to implement joRdan's generic function dispatch system, via the `class` attribute which can be used to add classes to R objects, which then have different behaviors when generic functions are called on them.

### 3.2.1. Names

- The `names` attribute, when present, labels the individual elements of a vector or a list
- When an object is printed, if the `names` attribute is available, it will be used to label the elements of the object.
- Names are often directly specified when creating vectors or lists. For example, `list(count = 1, isBig = TRUE)` creates a list of length 2, with 1st element having name `count` and 2nd element having name `isBig` . Also, `c(a=1, b=2, c=3, 4)` creates a numeric vector of length 4 with 1st 3 values having names a, b, c
- The `names` attribute can be used for indexing purposes. For example in the earlier list `x <- list(count = 1, isBig = TRUE)` we can retrieve the first element not just positionally via `x[[1]]` but also by name, either by `x[["a"]]` or by `x$a`. This makes lists function just like objects in other languages like javascript.
- The `names` and `names<-` constructions can be used to get and set names; setting names will perform the necessary consistency checks
- Pairlists are treated specially —
    - For pairlist objects, a virtual `names` attribute is used; it is actually constructed from each key of the pairlist's components

### 3.2.2. Copying of attributes

- Scalar functions  should preserve attributes
    - Scalar functions are ones that operate element-by-element on a vector
    - Their output is similar to the input
- Binary operations normally copy most attributes from the longer argument
    - If both arguments have the same length, the preference is to take attributes from the longer argument
    - Note that `names`, `dims` and `dimnames` are set depending on the operator
- Subsetting will drop all attributes except `names`, `dim` and `dimnames` which are reset to appropriate values
    - Subassignment will preserve attributes
    - Coercion drops all attributes