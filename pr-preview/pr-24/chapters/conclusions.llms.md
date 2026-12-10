# Conclusions

Code

Published

Last modified: 2026-12-10 02:31:04 (PST)

> **NOTE:**
>
> This page follows chapter 8, “Conclusions”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book. The section on the strengths and costs of functional programming draws on these papers:
>
> - Backus ([1978](#ref-backus1978liberated));
> - Hughes ([1989](#ref-hughes1989why));
> - Hudak ([1989](#ref-hudak1989conception));
> - Pippenger ([1997](#ref-pippenger1997pure)) and Bird et al. ([1997](#ref-bird1997haste)).

# 1 Why functional programming?

> **NOTE:**
>
> *Remark 1* (The ideas behind functional programming). Functional programming ([Definition: Functional programming](../chapters/pure-functions.llms.md#def-functional-programming)) rests on a few ideas:
>
> - A program is an expression to evaluate. Running a program computes the value of an expression ([Definition: Racket expression, prefix notation](../chapters/writing-functions.llms.md#def-racket-expression)), the way a calculation computes the value of a formula, rather than carrying out a list of commands one after another.
> - Functions are values. A function can be passed to another function, returned from one, or stored in a list, like a number can ([Definition: Higher-order function](../chapters/higher-order-functions.llms.md#def-higher-order)).
> - Values do not change. A program makes new values instead of changing old ones, as `map` and `filter` in [Example: `map` and `filter`](../chapters/mapping.llms.md#exm-map-filter) return new lists and leave their input alone. A function that also does no input or output returns the same value for the same arguments and has no side effects, so it is pure ([Definition: Pure function](../chapters/pure-functions.llms.md#def-pure-function)).
> - Programs are mathematics. A pure function is a mathematical function ([Definition 1 in Functions (Math for Computer Science)](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function)) of its arguments, so the reasoning of algebra and proof applies to programs ([Remark: Why this course uses functional programming](../chapters/pure-functions.llms.md#rem-replace-by-value)).
>
> These ideas are older than electronic computers. [Alonzo Church](https://en.wikipedia.org/wiki/Alonzo_Church)’s lambda calculus ([Remark: Where the name comes from](../chapters/anonymous-functions.llms.md#rem-lambda-calculus)) is a model of computation built from functions alone. In 1936 he proposed that a function can be calculated exactly when the lambda calculus can define it, a claim now called the [Church-Turing thesis](https://en.wikipedia.org/wiki/Church%E2%80%93Turing_thesis), and used it to show that some problems cannot be solved by calculation ([Church 1936](#ref-church1936unsolvable)). [John McCarthy](https://en.wikipedia.org/wiki/John_McCarthy_(computer_scientist))’s language [Lisp](https://en.wikipedia.org/wiki/Lisp_(programming_language)) ([McCarthy 1960](#ref-mccarthy1960recursive)), the ancestor of Scheme and Racket ([Remark: Scheme and Racket](../chapters/functional-programming.llms.md#rem-scheme-racket)), defined programs as recursive functions of symbolic expressions, the nested lists in which Racket code is still written.
>
> [John Backus](https://en.wikipedia.org/wiki/John_Backus), who led the team that designed [Fortran](https://en.wikipedia.org/wiki/Fortran), argued for the style in his 1977 [Turing Award](https://en.wikipedia.org/wiki/Turing_Award) lecture, whose title asks whether programming can be liberated from the von Neumann style ([Backus 1978](#ref-backus1978liberated)). Most languages, he said, follow the design of the computer they run on, the [von Neumann architecture](https://en.wikipedia.org/wiki/Von_Neumann_architecture): a program changes the memory one word at a time, and splits into a world of expressions and a world of statements. That design, he argued, makes programs hard to combine and gives them few mathematical properties to reason with. His alternative was a style built on what he called combining forms, higher-order functions ([Definition: Higher-order function](../chapters/higher-order-functions.llms.md#def-higher-order)) that build new programs from existing ones, with an algebra for transforming programs “in much the same way one transforms equations in high school algebra” ([Backus 1978](#ref-backus1978liberated)).
>
> > **NOTE:**
> >
> > The Functional Craft of Programming defines functional programming and contrasts it with step-by-step, machine-inspired programming, with examples in Racket, in [Functional Programming: Essentials](https://www.youtube.com/watch?v=D1MiMtoC7y0) ([from 0:49](https://www.youtube.com/watch?v=D1MiMtoC7y0&t=49s)) ([The Functional Craft of Programming 2025](#ref-functionalcraft2025racket)).

> **NOTE:**
>
> **Example 1 (Changing one element makes a new list)** To change the second element of a list, a functional program makes a new list and leaves the old one as it was.
>
> ## Racket
>
> Racket’s [`list-set`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Flist..rkt%29._list-set%29%29) returns a new list with one element replaced:
>
> ``` racket
> (define xs (list 5 7 9))
> (define ys (list-set xs 1 70))
> xs
> ; '(5 7 9)
> ys
> ; '(5 70 9)
> ```
>
> `list-set` makes new pairs only up to the change. The new list shares the part after the change with the old one. [`eq?`](https://docs.racket-lang.org/reference/Equality.html#%28def._%28%28quote._~23~25kernel%29._eq~3f%29%29) tests whether two values are the same object in memory, and `(rest (rest xs))` is the list holding only `9`:
>
> ``` racket
> (eq? (rest (rest xs)) (rest (rest ys)))
> ; #t
> ```
>
> ## R
>
> R’s [`replace()`](https://stat.ethz.ch/R-manual/R-devel/library/base/html/replace.html) returns a new vector with the elements at the given positions replaced:
>
> ``` downlit
> xs <- c(5, 7, 9)
> ys <- replace(xs, 2, 70)
> xs
> #> [1] 5 7 9
> ys
> #> [1]  5 70  9
> ```
>
> An R vector is one block of memory, so R copies all of `xs` to make `ys`, and the two share nothing. Even the assignment `ys[2] <- 70` leaves any other name for the old vector unchanged, because R copies a vector before it changes one that is shared, a rule Wickham ([2019](#ref-wickham2019advanced)) calls [copy-on-modify](https://adv-r.hadley.nz/names-values.html#copy-on-modify).

> **NOTE:**
>
> *Remark 2* (What functional programming does well).
>
> - Reasoning by substitution. An expression built from pure functions can be replaced by its value anywhere ([Remark: Why this course uses functional programming](../chapters/pure-functions.llms.md#rem-replace-by-value)), a property called [referential transparency](https://en.wikipedia.org/wiki/Referential_transparency). So a reader can work out what code does one piece at a time, as in evaluation by substitution ([Example: Replacing a parameter by its argument](../chapters/writing-functions.llms.md#exm-racket-substitution)).
> - Proofs about programs. A recursive function on lists follows the recursive definition of a list, so a proof by structural induction ([Definition 10 in Recursion (Math for Computer Science)](https://morrison-lab.github.io/mcs/chapters/recursion.html#def-structural-induction)) can show that it is correct, and the proof follows the code case by case. A loop that changes variables needs a loop invariant ([Definition 6 in Loop Invariants (Math for Computer Science)](https://morrison-lab.github.io/mcs/chapters/loop-invariants.html#def-loop-invariant)), a statement about the loop’s variables that must be found first and then proved by induction on the number of passes.
> - Testing. A pure function’s result depends only on its arguments, so a test calls it and checks the result, with no setup to build first and no state to reset after. A test that passes once passes every time. `next_id` in [Exercise: Same call, different answer](../chapters/pure-functions.llms.md#exr-next-id), which is not pure, returns a different answer on each call.
> - Reuse by composition. Small functions combine into larger ones, by composition ([Definition 20 in Functions (Math for Computer Science)](https://morrison-lab.github.io/mcs/chapters/functions.html#def-composition)) and by higher-order functions such as `map` and `filter` ([Example: `map` and `filter`](../chapters/mapping.llms.md#exm-map-filter)). Hughes ([1989](#ref-hughes1989why)) argued that this is the main strength of the style: higher-order functions and [lazy evaluation](../chapters/lazy-evaluation.llms.md) let a program be split into small, reusable parts, and “modularity is the key to successful programming”.
> - Safe parallel work. Calls to pure functions do not change any shared value, so they can run at the same time, on different [cores](https://en.wikipedia.org/wiki/Multi-core_processor) of a processor, and give the same answer in any order. R’s [`parallel::parLapply()`](https://stat.ethz.ch/R-manual/R-devel/library/parallel/html/clusterApply.html), for example, is a version of [`lapply()`](https://rdrr.io/r/base/lapply.html) that splits its calls across cores. Two [threads](https://en.wikipedia.org/wiki/Thread_(computing)) that change the same variable can interfere, so that the answer depends on which thread runs first, a bug called a [race condition](https://en.wikipedia.org/wiki/Race_condition).
> - Caching. A pure function returns the same value whenever it is called with the same arguments, so a program can store each result and look it up instead of computing it again. This technique is called [memoization](https://en.wikipedia.org/wiki/Memoization); the R package [memoise](https://memoise.r-lib.org/) does it for any R function. A function with side effects ([Definition: Side effect](../chapters/pure-functions.llms.md#def-side-effect)) cannot be cached that way, because skipping a call would skip its side effects.
> - Sharing data. Since a value never changes, two data structures can share their common parts safely. In [Example 1](#exm-list-update), the new list shares its last pair, the one holding 9, with the old list. Okasaki ([1998](#ref-okasaki1998purely)) designs efficient data structures on this idea.

> **NOTE:**
>
> *Remark 3* (What functional programming costs).
>
> - Time. Changing one element of an [array](https://en.wikipedia.org/wiki/Array_(data_structure)) in memory takes a fixed number of steps, however long the array. Without changing values, a program builds a new structure instead, and copies the part before the change, as `list-set` does in [Example 1](#exm-list-update). Pippenger ([1997](#ref-pippenger1997pure)) proved that some of this cost cannot be avoided. He gave a task that a Lisp program with changeable pairs does in $n$ steps, and showed that a pure Lisp program that evaluates eagerly needs $\Theta(n \log n)$ steps for it ([Definition 10 in Recurrence Relations and Growth Rates (Math for Computer Science)](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-theta)), when the program must answer each input before reading the next. Bird et al. ([1997](#ref-bird1997haste)) then solved the same task in $n$ steps with a pure program that uses [lazy evaluation](../chapters/lazy-evaluation.llms.md), and Okasaki ([1998](#ref-okasaki1998purely)) designs pure data structures that come close to their changeable counterparts.
>
> - Memory. Each new value takes new memory, so a pure program creates more short-lived values than one that changes values in place. A [garbage collector](https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)) must find and free the old values that nothing uses any more. Garbage collection takes time and can pause a program at moments it does not choose.
>
> - Input, output and state. A program is useful only if it does at least one of these:
>
>   - reads input;
>   - prints;
>   - saves files;
>   - talks to other programs.
>
>   Each of these is a side effect ([Definition: Side effect](../chapters/pure-functions.llms.md#def-side-effect)). A program that tracks something that changes, such as a bank balance or the board in a game, must pass the current state into each function and return the new state, which takes more code than changing a variable. Hudak ([1989](#ref-hudak1989conception)) lists input, output and state-oriented computation among the open research areas of functional languages.
>
> - Deep recursion. A loop written as recursion makes one nested call per step. A language that does not reuse memory for tail calls ([tail recursion](../chapters/tail-recursion.llms.md)) keeps every step’s call open until the steps after it finish, so a long input can use up the memory set aside for calls, the [call stack](https://en.wikipedia.org/wiki/Call_stack). R is one such language: it stops with an error once evaluation nests more than 5000 expressions deep (the default of its [`expressions` option](https://stat.ethz.ch/R-manual/R-devel/library/base/html/options.html)), tail calls included, unless the function uses the experimental [`Tailcall()`](https://stat.ethz.ch/R-manual/R-devel/library/base/html/Tailcall.html) of R 4.4 and later. Racket [reuses that memory for tail calls](https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html#%28part._tail-recursion%29). An error deep in a recursion also prints a long list of nested calls to read.
>
> - Learning. A programmer used to changing variables in loops can find these unfamiliar at first:
>
>   - recursion;
>   - higher-order functions;
>   - functions as values.
>
>   Some algorithms are also written most naturally as a sequence of changes, such as shuffling an array in place or updating a table of counts.

> **NOTE:**
>
> *Remark 4* (Most programs mix the two styles). Few languages force one style. Racket allows changing a variable with [`set!`](https://docs.racket-lang.org/reference/set_.html), which this course uses only to show what a pure function avoids ([Example: Two functions in a program that are not mathematical functions](../chapters/writing-functions.llms.md#exm-program-function)). Most mainstream languages, in turn, have borrowed the main tools of functional programming:
>
> - Python has [`lambda`, `map()`, `filter()` and `functools.reduce()`](https://docs.python.org/3/howto/functional.html).
> - JavaScript arrays have [`map()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), [`filter()`](https://rdrr.io/r/stats/filter.html) and `reduce()`.
> - Java added [lambda expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html) in Java 8.
> - In R, functions are values. Base R has [`Map()`, `Filter()` and `Reduce()`](https://stat.ethz.ch/R-manual/R-devel/library/base/html/funprog.html) and [`lapply()`](https://rdrr.io/r/base/lapply.html), and the package [purrr](https://purrr.tidyverse.org/) provides `map()` and its relatives.
>
> At the other end, [Haskell](https://www.haskell.org/) keeps every function pure, and marks in each function’s type whether it does input or output.
>
> A common way to mix the styles is to write the logic of a program as pure functions, which can be tested and reasoned about, and to keep the input, output and changing state in a thin outer layer that calls them. The strengths in [Remark 2](#rem-fp-strengths) then apply to most of the code, and only the outer layer has to deal with input, output and state.
>
> > **NOTE:**
> >
> > The Functional Craft of Programming discusses languages that mix functional and object-oriented programming, such as TypeScript, in [More on Functional Programming](https://www.youtube.com/watch?v=k8X2nGGiut4) ([from 10:40](https://www.youtube.com/watch?v=k8X2nGGiut4&t=640s)) ([The Functional Craft of Programming 2025](#ref-functionalcraft2025racket)).

> **NOTE:**
>
> **Exercise 1 (Can `overdue` be pure?)** A library program has a function `overdue`. It takes the list of books a member has borrowed, each with its due date, and today’s date. It returns the list of those books that are past their due date.
>
> Can `overdue` be written as a pure function ([Definition: Pure function](../chapters/pure-functions.llms.md#def-pure-function))?

> **NOTE:**
>
> *Solution 1*. Yes. Its result depends only on the list of books and the date it is given, and it needs to change nothing, print nothing and read nothing else.

> **NOTE:**
>
> **Exercise 2 (Testing `overdue`)** Suppose `overdue` from [Exercise 1](#exr-overdue-pure) is written as a pure function. Give one reason a test of it is easier to write than a test of a version that reads today’s date from the computer’s clock.

> **NOTE:**
>
> *Solution 2*. The test chooses the date. It passes in a list of books and a fixed date, and checks the list that comes back. That answer is the same on every run. A version that reads the clock returns different answers on different days, so its test would have to change the clock or change its expected answer every day.

> **NOTE:**
>
> **Exercise 3 (Is `check-out` pure?)** The library program from [Exercise 1](#exr-overdue-pure) also has a function `check-out`. It takes a member and a book, and changes the library’s stored record of what that member has borrowed. It returns nothing.
>
> Is `check-out` a pure function ([Definition: Pure function](../chapters/pure-functions.llms.md#def-pure-function))?

> **NOTE:**
>
> *Solution 3*. No. Changing the stored record is a side effect ([Definition: Side effect](../chapters/pure-functions.llms.md#def-side-effect)), and a pure function has none. A function that returns nothing is also useful only for its side effects.

> **NOTE:**
>
> **Exercise 4 (A pure `check-out`)** Describe a pure function that does the work of `check-out` from [Exercise 3](#exr-check-out-pure) without changing any variable. What does it take, and what does it return?

> **NOTE:**
>
> *Solution 4*. It takes the member’s current list of borrowed books and the new book, and returns a new list with the book added, leaving the old list unchanged, as `list-set` does in [Example 1](#exm-list-update). The outer layer of the program ([Remark 4](#rem-fp-mixed)) keeps the newest list and saves it to the library’s records.

# 2 Further reading

> **NOTE:**
>
> *Remark 5* (Further reading).
>
> - Jerry Cain’s CS 107 handouts on Scheme, on the [course page](https://see.stanford.edu/Course/CS107), work many more examples, among them flattening nested lists and listing permutations; his lectures 19 to 23 ([Cain 2008](#ref-cain2008cs107videos)) cover the same ground.
> - Will Crichton’s CS 242 notes on [functional basics](https://stanford-cs242.github.io/f19/lectures/03-1-functional-basics) and [algebraic data types](https://stanford-cs242.github.io/f19/lectures/03-2-algebraic-data-types) build functional programs on types, in the language OCaml ([Crichton 2019](#ref-crichton2019cs242)).
> - Stanford’s [CS 99](https://web.stanford.edu/class/cs99/) teaches Lean 4, a functional programming language in which a computer checks proofs about the programs ([Aniva and Mohamed 2025](#ref-aniva2025cs99)).
> - David Thrane Christiansen’s [*Functional Programming in Lean*](https://lean-lang.org/functional_programming_in_lean/), free online, teaches functional programming in Lean 4 to readers who already program. It goes beyond this course, into type classes, monads and dependent types, and its interludes connect the programs to the proofs Lean checks.
> - The textbook [*How to Design Programs*](https://htdp.org/) teaches a step-by-step method for writing functional programs.
> - Racket’s tutorial [*Quick: An Introduction to Racket with Pictures*](https://docs.racket-lang.org/quick/) is a short first tour of the language, built on drawing pictures.
> - Harold Abelson and Gerald Jay Sussman’s [*Structure and Interpretation of Computer Programs*](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book.html) ([Abelson et al. 1996](#ref-abelson1996structure)), free online, teaches recursion, higher-order procedures, `lambda` and lists in Scheme, in its first two chapters; the modules of these notes follow its chapters 1 to 3.
> - The Racket website’s [list of books](https://racket-lang.org/books.html) names textbooks that teach Racket, among them *How to Design Programs* and *Programming Languages: Application and Interpretation*.
> - Dorai Sitaram’s [*Teach Yourself Scheme in Fixnum Days*](https://ds26gte.github.io/tyscheme/), free online, is a short, practical introduction to [Scheme](https://www.scheme.org/), the language Racket grew from. Its Chapters 2 to 6 cover data types, procedures, conditionals, local variables and recursion, including mapping a procedure across a list; its later chapters go on to macros, continuations and other features this course does not use.
> - [*A Data-Centric Introduction to Computing*](https://dcic-world.org/), by Fisler, Krishnamurthi, Lerner and Politz, applies recursion and higher-order functions to tables of data, first in the language Pyret and then in Python.
> - [Bootstrap](https://bootstrapworld.org/curricula/), a free curriculum for grades 4 to 12 whose team includes the four authors of DCIC, teaches functions with contracts, examples and the design recipe of *How to Design Programs*. Its data science lessons, such as [defining functions on table rows](https://bootstrapworld.org/materials/fall2026/en-us/lessons/table-functions-dr/index.shtml?pathway=data-science), are a gentle warm-up in Pyret.
> - Charles Geyer’s [notes on functional programming in R](https://www.stat.umn.edu/geyer/8054/notes/functional.html#:~:text=A%20blog%20post,4.3.3%20Argument%20evaluation), for a statistics course at the University of Minnesota, cover functions as objects and argument evaluation.
> - The R Core Team’s manual *R Language Definition* describes [argument evaluation](https://rstudio.github.io/r-manuals/r-lang/Functions.html), the lazy evaluation of the arguments of an R function, in its section on functions.
> - John Hughes’s paper [*Why Functional Programming Matters*](https://doi.org/10.1093/comjnl/32.2.98) ([Hughes 1989](#ref-hughes1989why)) builds numerical methods and a game-playing program from small functions, to show how higher-order functions and lazy evaluation make programs modular.
> - Paul Hudak’s survey [*Conception, Evolution, and Application of Functional Programming Languages*](https://doi.org/10.1145/72551.72554) ([Hudak 1989](#ref-hudak1989conception)) traces functional languages from the lambda calculus through Lisp and ML to Haskell, and weighs the arguments for the style.
> - Thomas Mailund’s [*Functional Programming in R 4*](https://link.springer.com/book/10.1007/978-1-4842-9487-1) (Apress) applies functional programming to statistical programming in R.
>
> Textbooks that teach discrete mathematics through a functional language:
>
> - Thomas VanDrunen’s [*Discrete Mathematics and Functional Programming*](https://cs.wheaton.edu/~tvandrun/dmfp/) (Franklin, Beedle and Associates, 2012) teaches sets, logic, proof, relations and functions together with programming in the language Standard ML. His paper [*The Case for Teaching Functional Programming in Discrete Math*](https://cs.wheaton.edu/~tvandrun/dmfp/case4dmfp.pdf) (2011) argues for pairing the two subjects, as CSCI 201 does.
> - John O’Donnell, Cordelia Hall and Rex Page’s *Discrete Mathematics Using a Computer* (Springer, 2nd edition, 2006) implements each topic as a program in the language [Haskell](https://www.haskell.org/), and assumes no experience with functional programming. Its [companion page](https://www.dcs.gla.ac.uk/~jtod/discrete-mathematics/) has the software and an instructor’s guide.
> - Kees Doets and Jan van Eijck’s [*The Haskell Road to Logic, Maths and Programming*](https://www.collegepublications.co.uk/computing/?00004) (2nd edition, College Publications, 2012) teaches logic, proof, sets, relations, functions and induction with programs in Haskell.
> - Prabhakar Ragde’s [*Logic and Computation Intertwined*](https://cs.uwaterloo.ca/~plragde/flaneries/LACI/), free online, has the reader build a small proof assistant in Racket and use it to check proofs in propositional and predicate logic. It goes beyond this course.

# References

Abelson, Harold, Gerald Jay Sussman, and Julie Sussman. 1996. *Structure and Interpretation of Computer Programs*. 2nd ed. MIT Press. <https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book.html>.

Aniva, Leni, and Abdalrhman Mohamed. 2025. *CS 99: Functional Programming and Theorem Proving in Lean 4*. Stanford University. <https://web.stanford.edu/class/cs99/>.

Backus, John. 1978. “Can Programming Be Liberated from the von Neumann Style? A Functional Style and Its Algebra of Programs.” *Communications of the ACM* 21 (8): 613–41. <https://doi.org/10.1145/359576.359579>.

Bird, Richard, Geraint Jones, and Oege de Moor. 1997. “More Haste, Less Speed: Lazy Versus Eager Evaluation.” *Journal of Functional Programming* 7 (5): 541–47. <https://doi.org/10.1017/S0956796897002827>.

Cain, Jerry. 2008. *Programming Paradigms (Stanford CS107), Lectures 19–23*. Stanford Engineering Everywhere. <https://see.stanford.edu/Course/CS107>.

Church, Alonzo. 1936. “An Unsolvable Problem of Elementary Number Theory.” *American Journal of Mathematics* 58 (2): 345–63. <https://doi.org/10.2307/2371045>.

Crichton, Will. 2019. *CS 242: Programming Languages, Fall 2019*. Stanford University. <https://stanford-cs242.github.io/f19/>.

Hudak, Paul. 1989. “Conception, Evolution, and Application of Functional Programming Languages.” *ACM Computing Surveys* 21 (3): 359–411. <https://doi.org/10.1145/72551.72554>.

Hughes, John. 1989. “Why Functional Programming Matters.” *The Computer Journal* 32 (2): 98–107. <https://doi.org/10.1093/comjnl/32.2.98>.

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

McCarthy, John. 1960. “Recursive Functions of Symbolic Expressions and Their Computation by Machine, Part I.” *Communications of the ACM* 3 (4): 184–95. <https://doi.org/10.1145/367177.367199>.

Okasaki, Chris. 1998. *Purely Functional Data Structures*. Cambridge University Press. <https://doi.org/10.1017/CBO9780511530104>.

Pippenger, Nicholas. 1997. “Pure Versus Impure Lisp.” *ACM Transactions on Programming Languages and Systems* 19 (2): 223–38. <https://doi.org/10.1145/244795.244798>.

The Functional Craft of Programming. 2025. *Racket and Functional Programming Videos*. YouTube. <https://www.youtube.com/@stumblingtosomething>.

Wickham, Hadley. 2019. *Advanced R*. 2nd ed. Chapman; Hall/CRC. <https://doi.org/10.1201/9781351201315>.

Back to top
