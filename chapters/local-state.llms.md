# Local state

Code

Published

Last modified: 2026-12-10 02:43:15 (PST)

> **NOTE:**
>
> This page will follow section 3.1.1, “Local State Variables”, of Abelson et al. ([1996](#ref-abelson1996structure)), with examples in Racket and R. It has no notes yet.

A [closure](../chapters/closures.llms.md) that changes a variable it captured, with Racket’s `set!` or R’s `<<-`, remembers values between calls, as an object does; the function is then no longer [pure](../chapters/pure-functions.llms.md).

# References

Abelson, Harold, Gerald Jay Sussman, and Julie Sussman. 1996. *Structure and Interpretation of Computer Programs*. 2nd ed. MIT Press. <https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book.html>.

Back to top
