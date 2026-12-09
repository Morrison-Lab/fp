# Higher-order functions

Code

Published

Last modified: 2026-12-08 17:39:55 (PST)

> **NOTE:**
>
> This page follows chapter 5, “Higher-Order Functions”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book. It takes the place of the chapter’s opening, before its first section.

# 1 Functions as values

> **NOTE:**
>
> **Exercise 1 (A function as an argument)** The function `twice` takes a function `f` and a value `x`:
>
> ``` racket
> (define (twice f x)
>   (f (f x)))
>
> (define (add-three x)
>   (+ x 3))
> ```
>
> Guess what `(twice add-three 10)` returns.

> **NOTE:**
>
> *Solution 1*. As [Definition: Defining a function in Racket](../chapters/writing-functions.llms.md#def-racket-define) says, replacing `f` and `x` in the body `(f (f x))` turns `(twice add-three 10)` into `(add-three (add-three 10))`, which is `(add-three 13)`, which returns 16.
>
> Racket returns the same value:
>
> ``` racket
> (twice add-three 10)
> ; 16
> ```

> **NOTE:**
>
> **Exercise 2 (Applying a function twice)** Continuing from [Exercise 1](#exr-twice), guess what `(twice h 4)` returns, with `h` from [Exercise: Reading a definition](../chapters/writing-functions.llms.md#exr-formula-from-code).

> **NOTE:**
>
> *Solution 2*. Replacing `f` with `h` and `x` with 4 in the body `(f (f x))` gives `(h (h 4))`. The [function](../chapters/writing-functions.llms.md#def-function) `h` from [Exercise: Reading a definition](../chapters/writing-functions.llms.md#exr-formula-from-code) is $h(x) = x^2 - 2x$, so $h(4) = 16 - 8 = 8$ and $h(8) = 64 - 16 = 48$. So `(twice h 4)` returns 48.
>
> Racket returns the same value:
>
> ``` racket
> (twice h 4)
> ; 48
> ```

> **NOTE:**
>
> **Exercise 3 (A call to `twice` as an argument)** Continuing from [Exercise 1](#exr-twice), guess what `(twice add-three (twice add-three 0))` returns.

> **NOTE:**
>
> *Solution 3*. In `(twice add-three (twice add-three 0))`, the inner call `(twice add-three 0)` returns 6, so the whole [expression](../chapters/writing-functions.llms.md#def-racket-expression) is `(twice add-three 6)`, which returns 12.
>
> Racket returns the same value:
>
> ``` racket
> (twice add-three (twice add-three 0))
> ; 12
> ```

> **NOTE:**
>
> **Definition 1 (Higher-order function)** A **higher-order function** ([Wikipedia contributors 2026b](#ref-wikipedia_higher_order_function)) is a function that takes a function as an argument, or returns a function as its value. `twice` in [Exercise 1](#exr-twice) is a higher-order function.

> **NOTE:**
>
> **Definition 2 (Operator)** An **operator** ([Wikipedia contributors 2026c](#ref-wikipedia_operator_mathematics)) is a [function](../chapters/writing-functions.llms.md#def-function) whose [arguments](../chapters/writing-functions.llms.md#def-argument) and [values](../chapters/writing-functions.llms.md#def-value) are both functions or both vectors.

> **NOTE:**
>
> **Example 1 (The derivative as an operator)** Let $D$ send each differentiable function $f : \mathbb{R}\to \mathbb{R}$ to its derivative function $D f = f'$. Then $D$ is an operator, because its arguments and its values are functions. For example, $D$ sends $f(x) = x^2$ to the function $(D f)(x) = 2x$.

> **NOTE:**
>
> *Remark 1* (Other uses of “operator”). Some authors call every function an operator, and others reserve the word for functions whose domain and codomain are the same set, as in the [linear operator](https://morrison-lab.github.io/mds/linear-algebra-linear-maps.html#def-linear-operator).

> **NOTE:**
>
> **Definition 3 (Functional)** A **functional** ([Wikipedia contributors 2026a](#ref-wikipedia_functional_mathematics)) is a [function](../chapters/writing-functions.llms.md#def-function) whose [arguments](../chapters/writing-functions.llms.md#def-argument) are functions or vectors and whose [values](../chapters/writing-functions.llms.md#def-value) are real numbers.

> **NOTE:**
>
> **Example 2 (Evaluation, integration and expectation as functionals)**  
>
> - Evaluation at $0$ sends each function $f : \mathbb{R}\to \mathbb{R}$ to the number $f(0)$.
> - The definite integral sends each continuous function $f : [0, 1] \to \mathbb{R}$ to the number $\int_0^1 f(x)\,dx$. For $f(x) = x^2$, the value is $\frac{1}{3}$.
> - The [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) sends each random variable, which is a function, to a real number, its population mean.
> - Summing the entries sends each vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^n$ to the number $\sum_{i=1}^n x_i$.
>
> Each takes a function or a vector as its argument and returns a number, so each is a functional. The derivative operator in [Example 1](#exm-operator) is not a functional, because its values are functions, not numbers.

# Definitions on this page

- [Definition 1 (Higher-order function)](#def-higher-order)
- [Definition 2 (Operator)](#def-operator)
- [Definition 3 (Functional)](#def-functional)

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Wikipedia contributors. 2026a. *Functional (Mathematics) — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/Functional_(mathematics)>.

Wikipedia contributors. 2026b. *Higher-Order Function — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/Higher-order_function>.

Wikipedia contributors. 2026c. *Operator (Mathematics) — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/Operator_(mathematics)>.

Back to top
