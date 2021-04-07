# Introduction to the Project
This is an implementation of the programming langauge R in TypeScript by **Hoe Chan Wei Daniel** and **Chin Synn Khee, Joash**.

R is an expression based, vector-oriented, functional language, well suited for scientific programming. It's primitive types are all 1-indexed vectors, making it easy to work with large amounts of data without having to write loops.

R is also a homoiconic language where function calls and entire programs are R objects which can be manipulated. This gives rise to powerful metaprogramming capabilities which allow library authors to write powerful Domain Specific Languages making working with data very convenient. Examples of such DSLs include the entire Tidyverse suite of libraries authored by Hadley Wickham, including the dplyr library for working with data frames and ggplot2 for creating plots.

# joRdan
This repository's wiki will describe the implementation details of our R implementation, known as **joRdan**. Note that while this implementation attempts to be as faithful as possible to the original implementation, we have taken some liberties as to our implementation due to time constraints on the project.

During the course of the project, we have implemented the following features of R:
- Evaluation semantics
  - **joRdan** parses user input into expression objects that are evaluated to produce output
- Vectorised objects and operations
  - **joRdan** boasts the same capabilities as R's vectorised functions, with most vectorised primitives for logical, numeric, integer and character data implemented
- R's Primitives and Internals system
  - Similar to R, joRdan holds a Primitives and Internals table that maps different function names to their corresponding JavaScript functions in their respective modules
  - The table is also able to specify the different properties of the functions
- Warning, errors and printing
  - **joRdan** is able to print output in the same way as R:
    - Warnings are collected and printed at the end of evaluation
    - Errors will stop evaluation if they are thrown
    - Output is formatted in a way similar to R
- Extendable base libraries
  - **joRdan** has enough features implemented at this point to be able to add in more of R's base libraries as required


# Differences from R
Here are some notable differences from R that **joRdan** has:
- Lack of statistical functionalities
  - joRdan does not have random numbers, probability distributions or statistical aggregate functionalities.
- Lack of advanced types
  - joRdan does not have an implementation for factors, data frames, matrices and arrays.
- No copy-on-modify semantics
  - Instead of following R's convention of copying objects, which allows multiple references to a particular object until it has been modified, we copy the object every time it is modified.
- No generational garbage collection and reference counting
  - We leave it up to JavaScript's garbage collector to handle any unused objects remaining in memory. 