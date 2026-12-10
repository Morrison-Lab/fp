# Conclusions

Code

Published

Last modified: 2026-12-10 00:55:20 (PST)

> **NOTE:**
>
> This page follows chapter 8, “Conclusions”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book.

# 1 Further reading

> **NOTE:**
>
> *Remark 1* (Further reading).
>
> - Jerry Cain’s CS 107 handouts on Scheme, on the [course page](https://see.stanford.edu/Course/CS107), work many more examples, among them flattening nested lists and listing permutations; his lectures 19 to 23 ([Cain 2008](#ref-cain2008cs107videos)) cover the same ground.
> - Will Crichton’s CS 242 notes on [functional basics](https://stanford-cs242.github.io/f19/lectures/03-1-functional-basics) and [algebraic data types](https://stanford-cs242.github.io/f19/lectures/03-2-algebraic-data-types) build functional programs on types, in the language OCaml ([Crichton 2019](#ref-crichton2019cs242)).
> - Stanford’s [CS 99](https://web.stanford.edu/class/cs99/) teaches Lean 4, a functional programming language in which a computer checks proofs about the programs ([Aniva and Mohamed 2025](#ref-aniva2025cs99)).
> - David Thrane Christiansen’s [*Functional Programming in Lean*](https://lean-lang.org/functional_programming_in_lean/), free online, teaches functional programming in Lean 4 to readers who already program. It goes beyond this course, into type classes, monads and dependent types, and its interludes connect the programs to the proofs Lean checks.
> - The textbook [*How to Design Programs*](https://htdp.org/) teaches a step-by-step method for writing functional programs.
> - Racket’s tutorial [*Quick: An Introduction to Racket with Pictures*](https://docs.racket-lang.org/quick/) is a short first tour of the language, built on drawing pictures.
> - Harold Abelson and Gerald Jay Sussman’s [*Structure and Interpretation of Computer Programs*](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book.html), free online, teaches recursion, higher-order procedures, `lambda` and lists in Scheme, in its first two chapters.
> - Dorai Sitaram’s [*Teach Yourself Scheme in Fixnum Days*](https://ds26gte.github.io/tyscheme/), free online, is a short, practical introduction to [Scheme](https://www.scheme.org/), the language Racket grew from. Its Chapters 2 to 6 cover data types, procedures, conditionals, local variables and recursion, including mapping a procedure across a list; its later chapters go on to macros, continuations and other features this course does not use.
> - [*A Data-Centric Introduction to Computing*](https://dcic-world.org/), by Fisler, Krishnamurthi, Lerner and Politz, applies recursion and higher-order functions to tables of data, first in the language Pyret and then in Python.
> - [Bootstrap](https://bootstrapworld.org/curricula/), a free curriculum for grades 4 to 12 whose team includes the four authors of DCIC, teaches functions with contracts, examples and the design recipe of *How to Design Programs*. Its data science lessons, such as [defining functions on table rows](https://bootstrapworld.org/materials/fall2026/en-us/lessons/table-functions-dr/index.shtml?pathway=data-science), are a gentle warm-up in Pyret.
> - Charles Geyer’s [notes on functional programming in R](https://www.stat.umn.edu/geyer/8054/notes/functional.html#:~:text=A%20blog%20post,4.3.3%20Argument%20evaluation), for a statistics course at the University of Minnesota, cover functions as objects and argument evaluation.
> - The R Core Team’s manual *R Language Definition* describes [argument evaluation](https://rstudio.github.io/r-manuals/r-lang/Functions.html), the lazy evaluation of the arguments of an R function, in its section on functions.
> - Thomas Mailund’s [*Functional Programming in R 4*](https://link.springer.com/book/10.1007/978-1-4842-9487-1) (Apress) applies functional programming to statistical programming in R.
>
> Textbooks that teach discrete mathematics through a functional language:
>
> - Thomas VanDrunen’s [*Discrete Mathematics and Functional Programming*](https://cs.wheaton.edu/~tvandrun/dmfp/) (Franklin, Beedle and Associates, 2012) teaches sets, logic, proof, relations and functions together with programming in the language Standard ML. His paper [*The Case for Teaching Functional Programming in Discrete Math*](https://cs.wheaton.edu/~tvandrun/dmfp/case4dmfp.pdf) (2011) argues for pairing the two subjects, as CSCI 201 does.
> - John O’Donnell, Cordelia Hall and Rex Page’s *Discrete Mathematics Using a Computer* (Springer, 2nd edition, 2006) implements each topic as a program in the language [Haskell](https://www.haskell.org/), and assumes no experience with functional programming. Its [companion page](https://www.dcs.gla.ac.uk/~jtod/discrete-mathematics/) has the software and an instructor’s guide.
> - Kees Doets and Jan van Eijck’s *The Haskell Road to Logic, Maths and Programming* (College Publications, 2004), free as a PDF from [the CWI repository](https://ir.cwi.nl/pub/17769/), teaches logic, proof, sets, relations, functions and induction with programs in Haskell.
> - Prabhakar Ragde’s [*Logic and Computation Intertwined*](https://cs.uwaterloo.ca/~plragde/flaneries/LACI/), free online, has the reader build a small proof assistant in Racket and use it to check proofs in propositional and predicate logic. It goes beyond this course.

# References

Aniva, Leni, and Abdalrhman Mohamed. 2025. *CS 99: Functional Programming and Theorem Proving in Lean 4*. Stanford University. <https://web.stanford.edu/class/cs99/>.

Cain, Jerry. 2008. *Programming Paradigms (Stanford CS107), Lectures 19–23*. Stanford Engineering Everywhere. <https://see.stanford.edu/Course/CS107>.

Crichton, Will. 2019. *CS 242: Programming Languages, Fall 2019*. Stanford University. <https://stanford-cs242.github.io/f19/>.

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
