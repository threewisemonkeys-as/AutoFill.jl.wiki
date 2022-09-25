This project was part of the Google Summer of Code 2022 with its aim being to implement 
the FlashFill Programming by Examples alogrithm in Julia and integrate it with DataFrames.jl.
FlashFill is a program synthesis framework for generating string-processing programs from
input-output examples. Given examples of some desired string transformation, FlashFill
infers this transformation as a program which can applied to additional inputs for which
the corresponding outputs are not available.  Such a package would be a valuable tool for Julia
users handling tabular data, providing an easy way for data-cleaning and data-wrangling. It
would also lay the foundations for implementations of further open-source program synthesis
frameworks in Julia.

They key goals for the project were -
1. Completing the implementation of the core algorithm (Gulwani 2011) inside a FlashFill.jl package.
2. Developing a mature interface for DataFrames.jl users to leverage capabilities of
FlashFill
3. Implementing extensions such as noise-handling, improved performance

This page describes the progress of GSoC project and my experience with development of the package.
