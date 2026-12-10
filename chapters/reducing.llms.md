# Reducing sequences

Code

Published

Last modified: 2026-12-10 02:43:15 (PST)

> **NOTE:**
>
> This page follows section 2.2.3, “Sequences as Conventional Interfaces”, of Abelson et al. ([1996](#ref-abelson1996structure)), and section “Reducing Sequences” of chapter 6, “Filter, Map, and Reduce”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from either book. The exercise uses `apply`, which hands a whole list to a function at once; a fold, such as Racket’s `foldl`, is still to come.

> **NOTE:**
>
> **Exercise 1 (Applying a function to a list)** `(apply f L)` applies the function `f` to the elements of the list `L` as its arguments, so `(apply + (list 2 7 6))` is the same as `(+ 2 7 6)`:
>
> ``` racket
> (apply + (list 2 7 6))
> ; 15
> (+ 2 7 6)
> ; 15
> ```
>
> 1.  Evaluate `(apply max (list 3 9 2))` by hand.
> 2.  Use `apply`, `max` and `min` to define `(spread L)`, which returns the largest element of a nonempty list of numbers minus its smallest element.
> 3.  Evaluate `(spread (list 4 -1 7 2))` by hand.

> **NOTE:**
>
> *Solution 1*.
>
> 1.  `(apply max (list 3 9 2))` is `(max 3 9 2)`, which returns 9.
>
> 2.  One answer:
>
>     ``` racket
>     (define (spread L)
>       (- (apply max L) (apply min L)))
>     ```
>
> 3.  The largest element is 7 and the smallest is $-1$, so `(spread (list 4 -1 7 2))` returns $7 - (-1) = 8$.
>
> `spread` needs no recursion: `max` and `min` already take any number of arguments, and `apply` hands each of them the whole list.
>
> Racket returns the same values:
>
> ``` racket
> (apply max (list 3 9 2))
> ; 9
> (spread (list 4 -1 7 2))
> ; 8
> ```

# References

Abelson, Harold, Gerald Jay Sussman, and Julie Sussman. 1996. *Structure and Interpretation of Computer Programs*. 2nd ed. MIT Press. <https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book.html>.

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
