# Lazy evaluation

Code

Published

Last modified: 2026-12-09 18:03:17 (PST)

> **NOTE:**
>
> This page will follow section “Lazy Evaluation” of chapter 2, “Functions in R”, of Mailund ([2023](#ref-mailund2023functional)), with examples in Racket and R. It has no notes yet.

R evaluates an argument only when the function first uses it, while Racket evaluates every argument before the call ([Remark: How Racket evaluates an application](../chapters/writing-functions.llms.md#rem-evaluation)). This page will compare the two orders and the cases where they give different results.

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
