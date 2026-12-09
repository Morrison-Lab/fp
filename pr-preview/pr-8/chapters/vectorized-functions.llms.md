# Vectorized functions

Code

Published

Last modified: 2026-12-08 17:39:55 (PST)

> **NOTE:**
>
> This page follows section “Vectorized Functions” of chapter 2, “Functions in R”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book.

> **NOTE:**
>
> **Definition 1 (Elementwise application of a function to a vector)** Let $f : A \to B$ be a function ([definition](../chapters/writing-functions.llms.md#def-function)), and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {\mathopen{}\left(x_1, x_2, \ldots, x_n\right)\mathclose{}}^{\top}$ be a vector whose entries all lie in $A$. The **elementwise application** of $f$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, written $f^{\odot}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})$, is the vector of the values of $f$ at the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $$f^{\odot}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = {\mathopen{}\left(f(x_1), f(x_2), \ldots, f(x_n)\right)\mathclose{}}^{\top}.$$
>
> It is a function $f^{\odot} : A^n \to B^n$, where $A^n$ is the $n$-fold Cartesian product of $A$ with itself ([definition](https://morrison-lab.github.io/mcs/chapters/sets.html#def-cartesian-product)).

> **NOTE:**
>
> **Example 1 (The exponential and logistic functions applied to a vector)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {\mathopen{}\left(-1, 0, 2\right)\mathclose{}}^{\top}$. With $\operatorname{exp}(t) = e^t$ and the logistic function $\operatorname{expit}(t) = \frac{1}{1 + e^{-t}}$,
>
> $$\begin{aligned}
> \operatorname{exp}^{\odot}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= {\mathopen{}\left(e^{-1}, e^{0}, e^{2}\right)\mathclose{}}^{\top}, \\
> \operatorname{expit}^{\odot}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= {\mathopen{}\left(\operatorname{expit}(-1), \operatorname{expit}(0), \operatorname{expit}(2)\right)\mathclose{}}^{\top}.
> \end{aligned}$$
>
> The code evaluates both, using R’s [`exp()`](https://rdrr.io/r/base/Log.html) and [`plogis()`](https://rdrr.io/r/stats/Logistic.html), which apply to a vector entry by entry.
>
> ``` downlit
> x <- c(-1, 0, 2)
> exp_x <- exp(x)
> expit_x <- plogis(x)
> exp_x
> #> [1] 0.3678794 1.0000000 7.3890561
> expit_x
> #> [1] 0.2689414 0.5000000 0.8807971
> ```
>
> So $\operatorname{exp}^{\odot}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \approx$ (0.3679, 1, 7.3891) and $\operatorname{expit}^{\odot}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \approx$ (0.2689, 0.5, 0.8808). Each entry of the output depends only on the entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ in the same position.

> **NOTE:**
>
> *Remark 1* (Notation and software for elementwise application).
>
> - The superscript $\odot$ keeps $f^{\odot}$ apart from $f$ itself. Where a function $f$ takes a whole vector as its argument, as in the multivariable calculus of [vector calculus](https://morrison-lab.github.io/mds/vector-calculus.html), $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})$ means $f$ evaluated at the vector, which is generally not the vector of its values at the entries.
> - If $f$ has parameters, as in $f_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}}$, the same parameters are used at every entry.
> - Software usually applies a scalar function to a vector this way, without a special symbol: R and NumPy evaluate `exp(x)` entry by entry. The matrix exponential of a square matrix is a different function from $\operatorname{exp}^{\odot}$.

# Definitions on this page

- [Definition 1 (Elementwise application of a function to a vector)](#def-elementwise-function)

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
