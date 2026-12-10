# Mapping over sequences

Code

Published

Last modified: 2026-12-10 02:36:03 (PST)

> **NOTE:**
>
> This page follows section “Mapping over Sequences” of chapter 6, “Filter, Map, and Reduce”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book.

> **NOTE:**
>
> **Example 1 ([`map`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Fmap..rkt%29._map%29%29 "map in the Racket documentation") and [`filter`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Flist..rkt%29._filter%29%29 "filter in the Racket documentation"))** Racket’s [`(list 5 7 9)`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._list%29%29 "list in the Racket documentation") makes the list of 5, 7 and 9, which Racket prints with a quote mark in front:
>
> ``` racket
> (list 5 7 9)
> ; '(5 7 9)
> ```
>
> Two built-in higher-order functions ([Definition: Higher-order function](../chapters/higher-order-functions.llms.md#def-higher-order)) work on lists:
>
> - [`(map f L)`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Fmap..rkt%29._map%29%29 "map in the Racket documentation") applies `f` to each element of the list `L`, and returns the list of results.
> - [`(filter p L)`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Flist..rkt%29._filter%29%29 "filter in the Racket documentation") returns the list of the elements `x` of `L` for which `(p x)` is true.
>
> Applied to `add-three` from [Exercise: A function as an argument](../chapters/higher-order-functions.llms.md#exr-twice) and to Racket’s test [`even?`](https://docs.racket-lang.org/reference/number-types.html#%28def._%28%28quote._~23~25kernel%29._even~3f%29%29 "even? in the Racket documentation"), they return:
>
> ``` racket
> (map add-three (list 5 7 9))
> ; '(8 10 12)
> (filter even? (list 5 6 7 8))
> ; '(6 8)
> ```
>
> Neither one changes `L`; each returns a new list.

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
