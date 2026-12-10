# Functions without names

Code

Published

Last modified: 2026-12-10 02:36:03 (PST)

> **NOTE:**
>
> This page follows section “Functions Don’t Have Names” of chapter 2, “Functions in R”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book. Local names with [`let`](https://docs.racket-lang.org/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%29%29 "let in the Racket documentation"), which the course used to teach beside [`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation"), are now on [Environments and functions](../chapters/environments.llms.md).

# 1 Anonymous functions

> **NOTE:**
>
> **Exercise 1 (A function with no name)** The function `pair-with` takes a list `L` and a value `y`:
>
> ``` racket
> (define (pair-with L y)
>   (map (lambda (x) (list x y)) L))
> ```
>
> Predict what each expression returns:
>
> 1.  `((lambda (x) (* x x)) 7)`
> 2.  [`(map (lambda (x) (* 2 x)) (list 1 2 3))`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Fmap..rkt%29._map%29%29 "map in the Racket documentation")
> 3.  `(pair-with (list 1 2 3) "a")`

> **NOTE:**
>
> *Solution 1*. [`(lambda (x) (* x x))`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation") is the function that squares its argument, written in place without a name.
>
> 1.  Applying it to 7 returns 49.
> 2.  [`map`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Fmap..rkt%29._map%29%29 "map in the Racket documentation") ([Example: `map` and `filter`](../chapters/mapping.llms.md#exm-map-filter)) applies the doubling function to each element, and returns `'(2 4 6)`.
> 3.  In the body of `pair-with`, `y` is `"a"`, so [`map`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Fmap..rkt%29._map%29%29 "map in the Racket documentation") applies the function $x \mapsto (x, \text{"a"})$ to each element, and returns `'((1 "a") (2 "a") (3 "a"))`.
>
> Racket returns the same values:
>
> ``` racket
> ((lambda (x) (* x x)) 7)
> ; 49
> (map (lambda (x) (* 2 x)) (list 1 2 3))
> ; '(2 4 6)
> (pair-with (list 1 2 3) "a")
> ; '((1 "a") (2 "a") (3 "a"))
> ```

> **NOTE:**
>
> **Definition 1 ([`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation"))** The Racket expression
>
> ``` racket
> (lambda (x1 ... xn)
>   body)
> ```
>
> is a **[`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation") expression**. Its value is the function with parameters `x1`, …, `xn` whose value at its arguments is the value of `body`, found as in [Definition: Defining a function in Racket](../chapters/writing-functions.llms.md#def-racket-define). The function has no name. The body may use any name defined where the [`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation") expression appears, as the body of the [`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation") in `pair-with` ([Exercise 1](#exr-pair-with)) uses `y`.
>
> The definition [`(define (f x) body)`](https://docs.racket-lang.org/reference/define.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._define%29%29 "define in the Racket documentation") is shorthand for [`(define f (lambda (x) body))`](https://docs.racket-lang.org/reference/define.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._define%29%29 "define in the Racket documentation"): it gives the name `f` to the function the [`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation") expression makes.
>
> Jerry Cain uses [`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation") with [`map`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Fmap..rkt%29._map%29%29 "map in the Racket documentation") in Scheme, the language Racket grew out of, in [Stanford CS 107 Lecture 22](https://www.youtube.com/watch?v=3LeCydausnk) ([Cain 2008](#ref-cain2008cs107videos)).

> **NOTE:**
>
> *Remark 1* (Where the name comes from). The word [`lambda`](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29 "lambda in the Racket documentation") comes from the lambda calculus, a model of computation in which a function is written $\lambda x.\, e$, the function that takes $x$ to the value of the expression $e$. The lambda calculus has only three features: functions, applying a function to an argument, and variables. It has no numbers, strings or loops ([Crichton 2019](#ref-crichton2019cs242)). Applying $\lambda x.\, e$ to an argument replaces each $x$ in $e$ by that argument, as in evaluation by substitution ([Example: Replacing a parameter by its argument](../chapters/writing-functions.llms.md#exm-racket-substitution)). The function in [Exercise 1](#exr-pair-with) that squares its argument is $\lambda x.\, x \cdot x$.
>
> *Media:* Will Crichton’s [notes on the lambda calculus](https://stanford-cs242.github.io/f19/lectures/02-1-lambda-calculus), from Stanford’s CS 242, *Programming Languages*, go further ([Crichton 2019](#ref-crichton2019cs242)).

# Definitions on this page

- [Definition 1 (`lambda`)](#def-lambda)

# References

Cain, Jerry. 2008. *Programming Paradigms (Stanford CS107), Lectures 19–23*. Stanford Engineering Everywhere. <https://see.stanford.edu/Course/CS107>.

Crichton, Will. 2019. *CS 242: Programming Languages, Fall 2019*. Stanford University. <https://stanford-cs242.github.io/f19/>.

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Back to top
