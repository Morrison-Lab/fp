# Function composition

Code

Published

Last modified: 2026-12-08 17:30:40 (PST)

> **NOTE:**
>
> This page follows section “Function Composition” of chapter 7, “Point-Free Programming”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book. Racket writes the composition of `f` and `g` as `(compose f g)`; examples in Racket and R are still to come.

> **NOTE:**
>
> **Definition 1 (Composition)** Let $g : A \to B$ and $f : B \to C$ be [functions](../chapters/writing-functions.llms.md#def-function). The **composition** ([Wikipedia contributors 2026](#ref-wikipedia_function_composition)) of $f$ and $g$ is the function $f \circ g : A \to C$ defined by
>
> $$(f \circ g)(a) \stackrel{\text{def}}{=}f(g(a)) \quad \text{for each } a \in A.$$

> **NOTE:**
>
> **Definition 2 (Inner function)** In a composition $f \circ g$ ([Definition 1](#def-composition)), $g$ is the **inner function**, applied first.

> **NOTE:**
>
> **Definition 3 (Outer function)** In a composition $f \circ g$ ([Definition 1](#def-composition)), $f$ is the **outer function**, applied to the result.

# Definitions on this page

- [Definition 1 (Composition)](#def-composition)
- [Definition 2 (Inner function)](#def-inner-function)
- [Definition 3 (Outer function)](#def-outer-function)

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Wikipedia contributors. 2026. *Function Composition — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/Function_composition>.

Back to top
