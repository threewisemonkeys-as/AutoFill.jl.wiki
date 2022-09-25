This project was part of the Google Summer of Code 2022, the aim being to implement 
the FlashFill Programming by Examples alogrithm in Julia and integrate it with DataFrames.jl.

FlashFill is a program synthesis framework for generating string-processing programs from
input-output examples. Given examples of some desired string transformation, FlashFill
infers this transformation as a program which can applied to additional inputs for which
the corresponding outputs are not available.  Such a package would be a valuable tool for Julia
users handling tabular data, providing an easy way for data-cleaning and data-wrangling. It
would also lay the foundations for implementations of further open-source program synthesis
frameworks in Julia.

This page describes the progress of GSoC project and my experience with development of the package.
The package code can be found at [https://github.com/threewisemonkeys-as/AutoFill.jl](https://github.com/threewisemonkeys-as/AutoFill.jl)

## Plan

The details plan can be found in the [project proposal](https://summerofcode.withgoogle.com/media/user/0d9d2b040129/proposal/gAAAAABjMILZzHSr9g4iIkE1r9uTgoi2fsOPTgWzAalq2gNw3DGERqnEr3on0HKMcIvTpQgza-6d3SfvZn6l2BBW8Dbzr8THHiUw4JZ8kHF4jkQ03p8dgF0=.pdf). 

In brief, the plan was to do the following -
1. Completing the implementation of the core algorithm (Gulwani 2011) inside a FlashFill.jl package.
2. Developing a mature interface for Julia users to leverage capabilities of FlashFill for data-manipulation
3. Implementing extensions such as noise-handling, improved performance etc...


## Challenges 

The key challanges I encoutered over the course of the project were -

- The intial naive implementation of the algorithm as described in the paper was extermely slow (taking 10s of minutes for simple examples). This required implementing optimisations such as chaching, hashing, pre-computing equivalence patitiions to improve performance.

- Figuring out a streamlined and efficient testing, evaluation and debugging flow. 

## Progress 

At the time of submission, the core FlashFill algorithm has been completed along with a partial interaface for integration with `DataFrames.jl`.


## TODO

Immediate prossibilities for improvement (Also present in the project README) - 

- [ ] Better user-facing interfaces: Currently `AutoFill.autofill(::DataFrame, ::Int)`, is the only user interface for the package. 
    - [ ] `Tables.jl` interface
    - [ ] More granular functionalitiy such as providing examples directly, accessing intermediate stages of the synthesis algorithm (e.g. DAGs) etc...
    - [ ] Support for distributed application of discovered transforms for larger scale data
- [ ] Performance optimisations: The current implementation of the core algorithm can take signiificant amounts of time to discover transformations for longer examples. Various points where it it can be optimised are -
    - [ ] Pre-computing hashes of programs before unification
    - [ ] Adding handcrafted rules to limit applicability of certain regex token, hence reducing search size
    - [ ] Improving parts of the underlying algorithm
- [ ] Support for richer underlying expressions: 
    - [ ] Learning `Loops` containing `Concatenate` expressions. This is currently disabled as its inclusion in the framework drastically affects performance
    - [ ] Noise handling
    - [ ] Unsupervised transform learning (as described in [BlinkFill](https://www.microsoft.com/en-us/research/publication/blinkfill-semi-supervised-programming-by-example-for-syntactic-string-transformations/))

Aside from the above, on a higher level - 

- Implementation of a general purpose program synthesis engine (such as [PROSE](https://www.microsoft.com/en-us/research/project/prose-framework/)) in Julia.
- Creating a holistic toolkit for automated data-manipulation and data-extraction.