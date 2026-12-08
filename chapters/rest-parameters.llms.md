# Functions with any number of arguments

Code

Published

Last modified: 2026-12-08 13:11:16 (PST)

> **NOTE:**
>
> This page will follow section “The”Gobble Up Everything Else” Parameter: “…”” of chapter 2, “Functions in R”, of Mailund ([2023](#ref-mailund2023functional)), with examples in Racket and R. It has no notes yet.

A function can take any number of arguments and collect the extra ones. Racket collects them in a list with a rest argument, written `(define (f x . rest) ...)`; R passes them on with `...`.

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
