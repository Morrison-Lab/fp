# Writing functions

Code

Expressions, definitions and cases in Racket

Published

Last modified: 2026-12-08 15:14:42 (PST)

> **NOTE:**
>
> This page follows section “Writing Functions in R” of chapter 2, “Functions in R”, of Mailund ([2023](#ref-mailund2023functional)). Its examples and exercises were written for this course, not taken from the book. The book has no section on cases; `if` and `cond` are here because a function definition needs them early.

# 1 Expressions

> **NOTE:**
>
> **Exercise 1 (Operation first)** Racket writes $7 - 2$ as `(- 7 2)`, with the operation first and the parentheses around the whole expression. Guess what each Racket expression returns:
>
> 1.  `(* (+ 1 2) (- 10 4))`
> 2.  `(- 20 (* 3 (+ 1 1)))`
> 3.  `(+ 1 2 3 4)`
>
> Then write $(2 + 3) \cdot 4 - 1$ in Racket.

> **NOTE:**
>
> *Solution 1*. Work from the innermost parentheses outward.
>
> 1.  `(+ 1 2)` is 3 and `(- 10 4)` is 6, so the expression is `(* 3 6)`, which returns 18.
> 2.  `(+ 1 1)` is 2, so `(* 3 (+ 1 1))` is 6, and `(- 20 6)` returns 14.
> 3.  `+` can take any number of operands, and adds them all, so the expression returns 10.
>
> The expression $(2 + 3) \cdot 4 - 1$ subtracts 1 from the product of $2 + 3$ and 4, so in Racket it is `(- (* (+ 2 3) 4) 1)`, which returns 19.
>
> Racket returns the same values:
>
> ``` racket
> (* (+ 1 2) (- 10 4))
> ; 18
> (- 20 (* 3 (+ 1 1)))
> ; 14
> (+ 1 2 3 4)
> ; 10
> (- (* (+ 2 3) 4) 1)
> ; 19
> ```

> **NOTE:**
>
> **Definition 1 (Function, map, mapping, transformation)** A **function** $f$ from a set $A$ to a set $B$, ([Wikipedia contributors 2026c](#ref-wikipedia_function_mathematics)) written $f : A \to B$, assigns to each element $a \in A$ exactly one element $f(a) \in B$.
>
> A function is also called a **map** (or **mapping**) or a **transformation**; on this site the three words mean the same thing, although some authors reserve “transformation” for a function from a set to itself.

> **NOTE:**
>
> **Example 1 (Doubling a die roll)** The rule $f(a) = 2a$ defines a function $f : {\mathopen{}\left\{1, 2, 3, 4, 5, 6\right\}\mathclose{}} \to \mathbb{R}$, because it assigns exactly one real number to each possible roll; for example, $f(3) = 6$. A rule that assigned both $2$ and $-2$ to the roll $1$ would not be a function, because a function assigns exactly one value to each element.

> **NOTE:**
>
> **Definition 2 (Argument, input)** An **argument** (or **input**) of a [function](#def-function) $f : A \to B$ is an element $a \in A$ that $f$ is applied to.

> **NOTE:**
>
> **Example 2 (Arguments of doubling a die roll)** For the function $f(a) = 2a$ in [Example 1](#exm-function), the roll $3$ is an argument of $f$, because $f$ can be applied to it. The number $7$ is not an argument of $f$, because it is not an element of ${\mathopen{}\left\{1, 2, 3, 4, 5, 6\right\}\mathclose{}}$.

> **NOTE:**
>
> **Definition 3 (Value, output)** The **value** (or **output**) of a [function](#def-function) $f : A \to B$ at an [argument](#def-argument) $a \in A$ is the element $f(a) \in B$ that $f$ assigns to $a$.

> **NOTE:**
>
> **Example 3 (Values of doubling a die roll)** For the function $f(a) = 2a$ in [Example 1](#exm-function), the value of $f$ at the argument $3$ is $f(3) = 6$, and the value at the argument $5$ is $f(5) = 10$.

> **NOTE:**
>
> **Definition 4 (Expression)** An **expression** ([Wikipedia contributors 2026b](#ref-wikipedia_expression_mathematics)) is a string of symbols, built from constants, variables, operations and function names according to the rules of the notation.

> **NOTE:**
>
> **Definition 5 (Denotes)** An [expression](#def-expression) **denotes** a [function](#def-function) when evaluating the expression at each [input](#def-argument) of the function, with the expression’s variables taking that input, gives the function’s [value](#def-value) at that input.

> **NOTE:**
>
> **Example 4 (Two expressions for one function)** The [expressions](#def-expression) $a x^2 + b x + c$ and $(a x + b)\,x + c$ [denote](#def-denotes) the same [function](#def-function) of $x$ for any fixed $a$, $b$ and $c$, because they give the same value at every $x$.
>
> Precedence parses $a x^2 + b x + c$ as a sum of three terms: the power $x^2$ is applied first, then $a$ multiplies $x^2$ and $b$ multiplies $x$, and the three products are added. The parentheses in $(a x + b)\,x + c$ force a different tree: $a$ multiplies $x$, $b$ is added, the sum multiplies $x$, and $c$ is added.

> **NOTE:**
>
> **Definition 6 (Racket expression, prefix notation)** A **Racket expression** ([Definition 4](#def-expression)) is one of:
>
> - a constant, such as the number `7`;
> - a name, such as `x` or `+`;
> - an application `(f e1 ... en)`: an expression `f` for an operation or function, followed by its operands `e1`, …, `en`, which are expressions too, all inside one pair of parentheses.
>
> Writing the operation before its operands is called prefix notation. Racket needs no precedence rules, because the nesting of the parentheses says which operation comes first: `(* (+ 2 3) 4)` adds first, and `(+ 2 (* 3 4))` multiplies first.

> **NOTE:**
>
> *Remark 1* (How Racket evaluates an application). To **evaluate** an application `(f e1 ... en)` ([Definition 6](#def-racket-expression)), Racket evaluates each operand `e1`, …, `en` to a value, then applies `f` to those values. In part 1 of [Exercise 1](#exr-evaluate-nested):
>
> ``` text
> (* (+ 1 2) (- 10 4))
> = (* 3 (- 10 4))
> = (* 3 6)
> = 18
> ```
>
> Each `=` replaces one application by its value, and the evaluation ends with a value, which cannot be simplified further.

# 2 Functions

> **NOTE:**
>
> **Exercise 2 (Reading a definition)** This Racket code defines a function named `h`:
>
> ``` racket
> (define (h x)
>   (- (* x x) (* 2 x)))
> ```
>
> 1.  Write $h(x)$ as a formula in ordinary mathematical notation.
> 2.  What does `(h 5)` return?
> 3.  What does `(h (h 3))` return?

> **NOTE:**
>
> *Solution 2*.
>
> 1.  $h(x) = x^2 - 2x$, since `(* x x)` is $x^2$ and `(* 2 x)` is $2x$.
> 2.  $h(5) = 25 - 10 = 15$, so `(h 5)` returns 15.
> 3.  Racket first evaluates the argument `(h 3)`, which is $9 - 6 = 3$, and then applies `h` to it, so `(h (h 3))` is `(h 3)` again and returns 3.
>
> Racket returns the same values:
>
> ``` racket
> (h 5)
> ; 15
> (h (h 3))
> ; 3
> ```

> **NOTE:**
>
> **Definition 7 (Defining a function in Racket)** The Racket definition
>
> ``` racket
> (define (f x1 ... xn)
>   body)
> ```
>
> defines a function named `f` with **parameters** `x1`, …, `xn`: names that stand for its arguments ([Definition 2](#def-argument)). To evaluate an application `(f a1 ... an)`, Racket evaluates the arguments `a1`, …, `an`, replaces each parameter in `body` by the value of its argument, and evaluates the result. The value of the application is the value ([Definition 3](#def-value)) of `f` at those arguments.

> **NOTE:**
>
> **Example 5 (Replacing a parameter by its argument)** With `h` from [Exercise 2](#exr-formula-from-code), [Definition 7](#def-racket-define) evaluates `(h 5)` in four steps:
>
> ``` text
> (h 5)
> = (- (* 5 5) (* 2 5))
> = (- 25 (* 2 5))
> = (- 25 10)
> = 15
> ```
>
> The first step replaces `x` by 5 in the body of `h`, just as computing $h(5)$ replaces $x$ by 5 in $x^2 - 2x$. Each later step replaces one application by its value ([Remark 1](#rem-evaluation)).

> **NOTE:**
>
> **Definition 8 (Algorithm)** An **algorithm** ([Wikipedia contributors 2026a](#ref-wikipedia_algorithm)) is a finite list of unambiguous steps that, applied to any valid input, halts and returns an output.

> **NOTE:**
>
> **Definition 9 (Computes)** An [algorithm](#def-algorithm) **computes** a [function](#def-function) when, for each [input](#def-argument), it returns the function’s [value](#def-value) at that input.

> **NOTE:**
>
> **Example 6 (Two algorithms for one function)** Take the [function](#def-function) that [Example 4](#exm-expression) writes two ways. Evaluating the tree of $a x^2 + b x + c$, with $x^2$ computed as $x \cdot x$, takes three multiplications and two additions. Evaluating the tree of Horner’s form $(a x + b)\,x + c$ takes two multiplications and two additions. We evaluate both forms at $a = 2$, $b = -3$, $c = 5$ and $x = 1.5$, in R and in Python, and give each intermediate quantity a name. (The code calls $c$ `c0`, because `c` is a built-in function in R.) The two [algorithms](#def-algorithm) [compute](#def-computes) the same function, so the two [values](#def-value) must agree.
>
> ## R
>
> ``` downlit
> a <- 2
> b <- -3
> c0 <- 5
> x <- 1.5
> # Expanded form: 3 multiplications, 2 additions
> square_term <- a * x * x
> linear_term <- b * x
> expanded <- square_term + linear_term + c0
> # Horner's form: 2 multiplications, 2 additions
> inner <- a * x + b
> horner <- inner * x + c0
> c(square_term, linear_term, expanded)
> #> [1]  4.5 -4.5  5.0
> c(inner, horner)
> #> [1] 0 5
> ```
>
> ## Python
>
> ``` python
> a = 2
> b = -3
> c0 = 5
> x = 1.5
> # Expanded form: 3 multiplications, 2 additions
> square_term = a * x * x
> linear_term = b * x
> expanded = square_term + linear_term + c0
> # Horner's form: 2 multiplications, 2 additions
> inner = a * x + b
> horner = inner * x + c0
> print(square_term, linear_term, expanded)
> #> 4.5 -4.5 5.0
> print(inner, horner)
> #> 0.0 5.0
> ```
>
> The expanded form adds 4.5, -4.5 and 5 to reach 5. Horner’s form multiplies 0 by 1.5 and adds 5 to reach 5. Different steps give the same [value](#def-value).

> **NOTE:**
>
> *Remark 2* (Procedures that are not algorithms here). By the definition of an [algorithm](#def-algorithm), every algorithm [computes](#def-computes) some [function](#def-function). That holds because an algorithm has unambiguous steps and halts on every valid [input](#def-argument). A procedure that makes random choices can return different [values](#def-value) for the same input. A procedure that never halts returns no [value](#def-value) for some inputs. Neither computes a function, and neither is an algorithm in this sense, although some texts call them [algorithms](#def-algorithm).

> **NOTE:**
>
> *Remark 3* (How functions, expressions and algorithms relate). The three ideas fit together this way:
>
> - A [function](#def-function) is the input-output relationship.
> - An [expression](#def-expression) [denotes](#def-denotes) a function, and many expressions denote the same one.
> - An [algorithm](#def-algorithm) [computes](#def-computes) a function, and many algorithms compute the same one.
>
> An expression is not an algorithm, because it does not say what to do, or in what order. Given values for its variables, evaluating its parse tree from the leaves up is one algorithm for the function it denotes, and a different expression for the same function gives a different tree and a different algorithm.

> **NOTE:**
>
> *Remark 4* (Values with no known algorithm). Some functions have no known finite algorithm for their exact values, and [expressions](#def-expression) that [denote](#def-denotes) them, such as a limit, a supremum, an integral with no closed form, or an $\arg \min$ over a set with no formula for the minimizer, cannot be evaluated by following their tree. Such a value can still be well defined and approximated by an algorithm.

> **NOTE:**
>
> **Example 7 (A minimizer with no known formula)** The minimizer $\arg \min_{x \in \mathbb{R}} \mathopen{}\left(x - \cos x\right)\mathclose{}^2$ is well defined, because $x - \cos x$ is strictly increasing and equals zero at one point, yet that point has no known closed-form expression, so no known finite list of arithmetic steps returns it exactly. An algorithm such as bisection approximates it as closely as we like.

> **NOTE:**
>
> **Exercise 3 (Is an expression an algorithm?)** How do a [function](#def-function), an [expression](#def-expression) and an [algorithm](#def-algorithm) differ?

> **NOTE:**
>
> *Solution 3*. A [function](#def-function) is the input-output relationship. An [expression](#def-expression) is a string of symbols that [denotes](#def-denotes) a function, and many [expressions](#def-expression) denote the same one. An [algorithm](#def-algorithm) is a [finite](https://morrison-lab.github.io/mcs/chapters/induction.html#def-finite-sequence) list of steps that [computes](#def-computes) a function, and many [algorithms](#def-algorithm) compute the same one.

> **NOTE:**
>
> **Exercise 4 (Is an expression an algorithm? (part 2))** Use the setup of [Exercise 3](#exr-expression-or-algorithm).
>
> Which of the three does $a x^2 + b x + c$ name: a [function](#def-function), an [expression](#def-expression) or an [algorithm](#def-algorithm)?

> **NOTE:**
>
> *Solution 4*. It is an [expression](#def-expression): it names a [function](#def-function), and it is not an [algorithm](#def-algorithm).

> **NOTE:**
>
> **Exercise 5 (Is an expression an algorithm? (part 3))** Use the setup of [Exercise 3](#exr-expression-or-algorithm).
>
> Does the [expression](#def-expression) $a x^2 + b x + c$ tell you which arithmetic steps to carry out?

> **NOTE:**
>
> *Solution 5*. Not by itself. The [expression](#def-expression) says *what* to compute, not *how* to compute it. Once $a$, $b$, $c$ and $x$ are known, evaluating its [parse tree](https://morrison-lab.github.io/mcs/chapters/trees.html#def-parse-tree) from the leaves up is an [algorithm](#def-algorithm).

> **NOTE:**
>
> **Exercise 6 (Is an expression an algorithm? (part 4))** Use the setup of [Exercise 3](#exr-expression-or-algorithm).
>
> What do the rules of precedence (PEMDAS) contribute to the [expression](#def-expression) $a x^2 + b x + c$?

> **NOTE:**
>
> *Solution 6*. Precedence resolves how the symbols group: $a x^2 + b x + c$ groups into three parts added together, with $x^2$ evaluated before the multiplication by $a$, and that grouping is a [tree](https://morrison-lab.github.io/mcs/chapters/trees.html#def-parse-tree). Precedence is a rule for reading the [expression](#def-expression), not a step in an [algorithm](#def-algorithm) that evaluates it.

> **NOTE:**
>
> **Exercise 7 (Is an expression an algorithm? (part 5))** Use the setup of [Exercise 3](#exr-expression-or-algorithm).
>
> Write a second [expression](#def-expression) that [denotes](#def-denotes) the same [function](#def-function) as $a x^2 + b x + c$ and needs fewer multiplications.

> **NOTE:**
>
> *Solution 7*. $(a x + b)\,x + c$, Horner’s form. It uses two multiplications and two additions, where the first form, with $x^2$ computed as $x \cdot x$, uses three multiplications and two additions. The two [expressions](#def-expression) denote the same [function](#def-function) and describe different [algorithms](#def-algorithm).

# 3 Cases

> **NOTE:**
>
> **Exercise 8 (Choosing a case)** A museum sets its ticket price, in dollars, by age:
>
> ``` racket
> (define (ticket-price age)
>   (cond [(< age 5) 0]
>         [(< age 18) 8]
>         [else 12]))
> ```
>
> Each line in square brackets pairs a test with a value. Guess what `(ticket-price 4)`, `(ticket-price 5)`, `(ticket-price 17)`, and `(ticket-price 70)` return.

> **NOTE:**
>
> *Solution 8*. Racket tries the tests in order and returns the value beside the first true one:
>
> - `(ticket-price 4)` returns 0, since $4 < 5$.
> - `(ticket-price 5)` returns 8, since $5 < 5$ is false but $5 < 18$ is true.
> - `(ticket-price 17)` returns 8, since $17 < 18$.
> - `(ticket-price 70)` returns 12, since neither test is true, so the `else` line applies.
>
> Racket returns the same values:
>
> ``` racket
> (ticket-price 4)
> ; 0
> (ticket-price 5)
> ; 8
> (ticket-price 17)
> ; 8
> (ticket-price 70)
> ; 12
> ```

> **NOTE:**
>
> **Exercise 9 (The ticket price by cases)** Continuing from [Exercise 8](#exr-ticket-price), write `ticket-price` as a mathematical [function](#def-function) $p$ defined by cases, for a whole number of years $a \ge 0$.

> **NOTE:**
>
> *Solution 9*. In `ticket-price`, Racket reaches the second test only when the first test is false, so the condition for the second case is $5 \le a < 18$ rather than $a < 18$:
>
> $$p(a) =
> \begin{cases}
> 0 & \text{if } a < 5, \\
> 8 & \text{if } 5 \le a < 18, \\
> 12 & \text{if } a \ge 18.
> \end{cases}$$
>
> The [function](#def-function) $p$ gives the values that Racket returns in [Solution 8](#sol-ticket-price): $p(4) = 0$, $p(5) = 8$, $p(17) = 8$, and $p(70) = 12$.

> **NOTE:**
>
> **Definition 10 (True and false in Racket)** Racket writes the two truth values as `#t` (true) and `#f` (false). A comparison such as `(< 4 5)` or `(= 3 7)` returns one of them, and `and`, `or` and `not` combine them: `(and (< 1 2) (< 3 2))` returns `#f`.

> **NOTE:**
>
> **Definition 11 (`if` and `cond`)** The expression `(if test a b)` evaluates `test`, and returns the value of `a` if `test` is true and the value of `b` if it is false.
>
> The expression
>
> ``` racket
> (cond [test1 a1]
>       [test2 a2]
>       ...
>       [else an])
> ```
>
> evaluates the tests in order and returns the value of the expression beside the first true one, or the value of `an` if none is true. Like a function defined by cases in mathematics, each case of a `cond` applies only when every case before it fails.
>
> `if` and `cond` look like applications ([Definition 6](#def-racket-expression)), but they are not: an application evaluates all of its operands ([Remark 1](#rem-evaluation)), while `if` and `cond` evaluate only the tests they need and the one branch they return. `and`, `or` and `define` are not applications either.

> **NOTE:**
>
> **Example 8 (Absolute value with `if`)** The absolute value $$\mathopen{}\left|x\right|\mathclose{} =
> \begin{cases}
> -x & \text{if } x < 0, \\
> x & \text{otherwise}
> \end{cases}$$ has two cases, so one `if` ([Definition 11](#def-if-cond)) is enough:
>
> ``` racket
> (define (absolute x)
>   (if (< x 0)
>       (- x)
>       x))
> ```
>
> Applied to $-7$ and to $2$, it returns their absolute values:
>
> ``` racket
> (absolute -7)
> ; 7
> (absolute 2)
> ; 2
> ```
>
> Racket already has this function, under the name `abs`.

# Definitions on this page

- [Definition 1 (Function, map, mapping, transformation)](#def-function)
- [Definition 2 (Argument, input)](#def-argument)
- [Definition 3 (Value, output)](#def-value)
- [Definition 4 (Expression)](#def-expression)
- [Definition 5 (Denotes)](#def-denotes)
- [Definition 6 (Racket expression, prefix notation)](#def-racket-expression)
- [Definition 7 (Defining a function in Racket)](#def-racket-define)
- [Definition 8 (Algorithm)](#def-algorithm)
- [Definition 9 (Computes)](#def-computes)
- [Definition 10 (True and false in Racket)](#def-booleans)
- [Definition 11 (`if` and `cond`)](#def-if-cond)

# References

Mailund, Thomas. 2023. *Functional Programming in R 4: Advanced Statistical Programming for Data Science, Analysis, and Finance*. 2nd ed. Apress. <https://doi.org/10.1007/978-1-4842-9487-1>.

Wikipedia contributors. 2026a. *Algorithm — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/Algorithm>.

Wikipedia contributors. 2026b. *Expression (Mathematics) — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/Expression_(mathematics)>.

Wikipedia contributors. 2026c. *Function (Mathematics) — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/Function_(mathematics)>.

Back to top
