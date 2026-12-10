# Introduction

Code

Functional programming in Racket and R

Published

Last modified: 2026-12-10 02:31:04 (PST)

> **NOTE:**
>
> Kameron Decker Harris’s Fall 2026 syllabus opens the course with an introduction to functional programming; these notes, their examples and their exercises are new. Modules 2 to 8 follow sections of chapters 1 to 3 of Abelson et al. ([1996](#ref-abelson1996structure)), which teaches functional programming in Scheme, the language Racket grew from. Module 9 follows the sections of Mailund ([2023](#ref-mailund2023functional)), which teaches functional programming in R, that have no counterpart in Abelson et al. ([1996](#ref-abelson1996structure)). The notes teach each idea in Racket first, and add R beside it.

# 1 How these notes are organized

Modules 2 to 8 follow, in order, sections of chapters 1 to 3 of [*Structure and Interpretation of Computer Programs*](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book.html) ([Abelson et al. 1996](#ref-abelson1996structure)), free online. Each module is one or two sections of that book, and each page is one of its subsections or part of one; a page’s **Source** note names the subsection. The [Racket labs](https://morrison-lab.github.io/csci201/chapters/labs.html) take these ideas in a similar order: expressions, functions and recursion on numbers first, then lists, sets and trees. Module 9 holds the sections of Mailund ([2023](#ref-mailund2023functional)), which teaches functional programming in R, that have no counterpart in the Scheme book. A page marked “Planned page” has no notes yet.

1.  Introduction (this page)
2.  The elements of programming (section 1.1): [writing functions](../chapters/writing-functions.llms.md), [writing pure functions](../chapters/pure-functions.llms.md), [nested functions](../chapters/nested-functions.llms.md)
3.  Procedures and the processes they generate (section 1.2): [the structure of a recursive function](../chapters/recursive-functions.llms.md), [tail recursion](../chapters/tail-recursion.llms.md), [tree recursion](../chapters/tree-recursion.llms.md), [runtime of recursion](../chapters/recursion-runtime.llms.md)
4.  Higher-order functions (section 1.3): [functions as values](../chapters/higher-order-functions.llms.md), [functions without names](../chapters/anonymous-functions.llms.md), [environments and functions](../chapters/environments.llms.md), [closures](../chapters/closures.llms.md), [currying](../chapters/currying.llms.md), [binding parameters](../chapters/parameter-binding.llms.md), [function composition](../chapters/function-composition.llms.md)
5.  Lists and sequences (section 2.2): [lists](../chapters/lists.llms.md), [mapping](../chapters/mapping.llms.md), [lists of lists](../chapters/hierarchical-data.llms.md), [filtering](../chapters/filtering.llms.md), [reducing](../chapters/reducing.llms.md), [all three together](../chapters/filter-map-reduce.llms.md)
6.  Symbolic data (section 2.3): [quotation and symbols](../chapters/quotation.llms.md), [sets as lists and trees](../chapters/representing-sets.llms.md)
7.  Local state and the environment model (sections 3.1 and 3.2): [local state](../chapters/local-state.llms.md), [environment chains](../chapters/environment-chains.llms.md), [lexical and dynamic scope](../chapters/lexical-dynamic-scope.llms.md)
8.  Streams and delayed evaluation (section 3.5): [lazy evaluation](../chapters/lazy-evaluation.llms.md), [thunks and trampolines](../chapters/thunks-trampolines.llms.md)
9.  More from functional programming in R: [named and default parameters](../chapters/named-default-parameters.llms.md), [any number of arguments](../chapters/rest-parameters.llms.md), [vectorized functions](../chapters/vectorized-functions.llms.md), [infix operators](../chapters/infix-operators.llms.md), [replacement functions](../chapters/replacement-functions.llms.md), [recursion as loops](../chapters/recursion-as-loops.llms.md), [scope, lazy evaluation and defaults](../chapters/scope-lazy-defaults.llms.md), [reaching outside the innermost scope](../chapters/outer-scope.llms.md), [continuation-passing style](../chapters/continuation-passing-style.llms.md), [the apply family](../chapters/apply-family.llms.md), [purrr](../chapters/purrr.llms.md), [pipelines](../chapters/pipelines.llms.md)
10. [Conclusions](../chapters/conclusions.llms.md)

# 2 Racket

> **NOTE:**
>
> *Remark 1* (Running Racket). This course writes its programs in [Racket](https://racket-lang.org/), a programming language that grew out of Scheme, a dialect of Lisp. Racket comes with DrRacket, the program you use to write and run Racket code, and Lab 1 walks through using it. Each Racket file in this course starts with the line `#lang racket`. The [Racket Guide](https://docs.racket-lang.org/guide/) is the reference for anything these notes do not cover.
>
> > **NOTE:**
> >
> > Matthew Flatt introduces Racket’s notation and DrRacket in [Racket notation and DrRacket](https://www.youtube.com/watch?v=nDnmfUr4vNQ) (8 min) ([Flatt 2014](#ref-flatt2014htdplight)).

> **NOTE:**
>
> *Remark 2* (Scheme and Racket). Stanford’s CS 107, *Programming Paradigms*, taught Scheme in its Spring 2008 offering, and its lectures are free to watch ([Cain 2008](#ref-cain2008cs107videos)). Racket grew out of Scheme, and most of the Scheme code in those lectures runs in Racket with few changes:
>
> - Scheme’s `car` and `cdr` return the first element of a list and the list of the other elements. Racket accepts them too, but this course uses their clearer names `first` and `rest`.
> - A Scheme file needs no first line. A Racket file starts with `#lang racket`.
> - Racket writes the cases of a `cond` in square brackets, `[test a]`, where Scheme uses parentheses. Racket accepts both.
> - CS 107 typed its code into an interpreter called Kawa. This course uses DrRacket.
>
> > **NOTE:**
> >
> > Jerry Cain introduces Scheme, its lists and its first recursive functions in [CS 107 Lecture 19](https://www.youtube.com/watch?v=_cV8NWQCxnE) ([Cain 2008](#ref-cain2008cs107videos)).

# References

Abelson, Harold, Gerald Jay Sussman, and Julie Sussman. 1996. *Structure and Interpretation of Computer Programs*. 2nd ed. MIT Press. <https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book.html>.

Cain, Jerry. 2008. *Programming Paradigms (Stanford CS107), Lectures 19–23*. Stanford Engineering Everywhere. <https://see.stanford.edu/Course/CS107>.

Flatt, Matthew. 2014. *How to Design Programs “Light” Videos*. University of Utah. <https://users.cs.utah.edu/~mflatt/htdp-lite/>.

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
