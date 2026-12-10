# Introduction

Code

Functional programming in Racket and R

Published

Last modified: 2026-12-09 17:34:27 (PST)

> **NOTE:**
>
> Kameron Decker Harris’s Fall 2026 syllabus opens the course with an introduction to functional programming; these notes, their examples and their exercises are new. The modules and their pages follow the chapters and sections of Mailund ([2023](#ref-mailund2023functional)), which teaches functional programming in R; these notes teach it in Racket first, and add R beside it.

# 1 How these notes are organized

Each module of these notes is one chapter of Mailund ([2023](#ref-mailund2023functional)), and each page of a module is one section of that chapter. A page marked “Planned page” has no notes yet.

1.  Introduction (this page)
2.  Functions: [writing functions](../chapters/writing-functions.llms.md), [named and default parameters](../chapters/named-default-parameters.llms.md), [any number of arguments](../chapters/rest-parameters.llms.md), [lazy evaluation](../chapters/lazy-evaluation.llms.md), [functions without names](../chapters/anonymous-functions.llms.md), [vectorized functions](../chapters/vectorized-functions.llms.md), [infix operators](../chapters/infix-operators.llms.md), [replacement functions](../chapters/replacement-functions.llms.md)
3.  Pure functional programming: [writing pure functions](../chapters/pure-functions.llms.md), [recursion as loops](../chapters/recursion-as-loops.llms.md), [the structure of a recursive function](../chapters/recursive-functions.llms.md), [tail recursion](../chapters/tail-recursion.llms.md), [runtime of recursion](../chapters/recursion-runtime.llms.md)
4.  Scope and closures: [environments and functions](../chapters/environments.llms.md), [environment chains](../chapters/environment-chains.llms.md), [scope, lazy evaluation and defaults](../chapters/scope-lazy-defaults.llms.md), [nested functions](../chapters/nested-functions.llms.md), [closures](../chapters/closures.llms.md), [reaching outside the innermost scope](../chapters/outer-scope.llms.md), [lexical and dynamic scope](../chapters/lexical-dynamic-scope.llms.md)
5.  Higher-order functions: [functions as values](../chapters/higher-order-functions.llms.md), [currying](../chapters/currying.llms.md), [binding parameters](../chapters/parameter-binding.llms.md), [continuation-passing style](../chapters/continuation-passing-style.llms.md), [thunks and trampolines](../chapters/thunks-trampolines.llms.md)
6.  Filter, map and reduce: [lists](../chapters/lists.llms.md), [filtering](../chapters/filtering.llms.md), [mapping](../chapters/mapping.llms.md), [reducing](../chapters/reducing.llms.md), [all three together](../chapters/filter-map-reduce.llms.md), [the apply family](../chapters/apply-family.llms.md), [purrr](../chapters/purrr.llms.md)
7.  Point-free programming: [function composition](../chapters/function-composition.llms.md), [pipelines](../chapters/pipelines.llms.md)
8.  [Conclusions](../chapters/conclusions.llms.md)

# 2 Racket

> **NOTE:**
>
> *Remark 1* (Running Racket). This course writes its programs in [Racket](https://racket-lang.org/), a programming language that grew out of Scheme, a dialect of Lisp. Racket comes with DrRacket, the program you use to write and run Racket code, and Lab 1 walks through using it. Each Racket file in this course starts with the line `#lang racket`. The [Racket Guide](https://docs.racket-lang.org/guide/) is the reference for anything these notes do not cover.

> **NOTE:**
>
> *Remark 2* (Scheme and Racket). Stanford’s CS 107, *Programming Paradigms*, taught Scheme in its Spring 2008 offering, and its lectures are free to watch ([Cain 2008](#ref-cain2008cs107videos)). Racket grew out of Scheme, and most of the Scheme code in those lectures runs in Racket with few changes:
>
> - Scheme’s `car` and `cdr` return the first element of a list and the list of the other elements. Racket accepts them too, but this course uses their clearer names `first` and `rest`.
> - A Scheme file needs no first line. A Racket file starts with `#lang racket`.
> - Racket writes the cases of a `cond` in square brackets, `[test a]`, where Scheme uses parentheses. Racket accepts both.
> - CS 107 typed its code into an interpreter called Kawa. This course uses DrRacket.
>
> Jerry Cain introduces Scheme, its lists and its first recursive functions in [CS 107 Lecture 19](https://www.youtube.com/watch?v=_cV8NWQCxnE) ([Cain 2008](#ref-cain2008cs107videos)).

# References

Cain, Jerry. 2008. *Programming Paradigms (Stanford CS107), Lectures 19–23*. Stanford Engineering Everywhere. <https://see.stanford.edu/Course/CS107>.

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
