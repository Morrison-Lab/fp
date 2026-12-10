# Functions with any number of arguments

Code

Published

Last modified: 2026-12-10 02:00:12 (PST)

> **NOTE:**
>
> This page will follow section “The”Gobble Up Everything Else” Parameter: “…”” of chapter 2, “Functions in R”, of Mailund ([2023](#ref-mailund2023functional)), with examples in Racket and R. It has no notes yet.

A function can take any number of arguments and collect the extra ones. Racket collects them in a list held by a [rest parameter](#def-rest-parameter); R passes them on with [`...`](https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Dot_002ddot_002ddot).

> **NOTE:**
>
> **Definition 1 (Rest parameter)** A **[rest](https://en.wiktionary.org/wiki/rest) parameter** of a function is a parameter that holds the rest of the arguments of a call: the arguments left over after the function’s other parameters have each taken one, collected in a list. In Racket it is written after a dot in the function’s header, as `rest` is in `(define (f x . rest) ...)`; the [Racket Guide](https://docs.racket-lang.org/guide/lambda.html#%28part._rest-args%29) calls it a rest argument. A function with a rest parameter can take any number of arguments, so it is a [variadic function](https://en.wikipedia.org/wiki/Variadic_function).

> **NOTE:**
>
> **Example 1 (A rest parameter)** `describe` takes one name and then any number of scores. Its rest parameter `scores` holds the scores as a list, which `length` and `apply` then use like any other list.
>
> ``` racket
> (define (describe name . scores)
>   (list name (length scores) (apply + scores)))
> (describe "Ada" 90 85 77)
> ; '("Ada" 3 252)
> (describe "Alan")
> ; '("Alan" 0 0)
> ```
>
> The first call gives `scores` the list `'(90 85 77)`; the second gives it the empty list, so the count and the sum are both 0.

# Definitions on this page

- [Definition 1 (Rest parameter)](#def-rest-parameter)

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
