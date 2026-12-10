# Thunks and trampolines

Code

Published

Last modified: 2026-12-10 02:00:12 (PST)

> **NOTE:**
>
> This page will follow section “Thunks and Trampolines” of chapter 5, “Higher-Order Functions”, of Mailund ([2023](#ref-mailund2023functional)), with examples in Racket and R. It has no notes yet.

A thunk is a function of no arguments that delays a computation. A trampoline calls thunks in a loop, so a deep recursion in a language without tail calls, such as R, does not exhaust the stack.

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
