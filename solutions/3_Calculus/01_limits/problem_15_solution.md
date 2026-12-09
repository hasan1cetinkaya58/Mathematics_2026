## Exercise 15: Observation Versus Proof

### Problem Statement

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

---

### Chosen Objects from the Set

* **Chosen Sequence (from Exercise 3):**
  $$a_n = \sqrt{n^2 + 5n} - n, \qquad \text{analytical limit as } n \to \infty: \; \frac{5}{2} = 2.5.$$
* **Chosen Function (from Exercise 8):**
  $$f(x) = \frac{\sqrt{x} - 2}{x - 4}, \qquad \text{analytical limit as } x \to 4: \; \frac{1}{4} = 0.25.$$

---

### 1. Sequence Observation: $a_n = \sqrt{n^2 + 5n} - n$

Using the algebraic identity $\sqrt{n^2 + 5n} - n = \frac{5n}{\sqrt{n^2 + 5n} + n}$ (or direct decimal evaluation) for increasing $n$:

| $n$ | $a_n = \sqrt{n^2 + 5n} - n$ | Decimal Approximation | Gap from $2.5$: $2.5 - a_n$ |
| :--- | :--- | :---: | :---: |
| $1$ | $\sqrt{6} - 1$ | $1.449490$ | $1.050510$ |
| $10$ | $\sqrt{150} - 10$ | $2.247449$ | $0.252551$ |
| $100$ | $\sqrt{10\,500} - 100$ | $2.469508$ | $0.030492$ |
| $1\,000$ | $\sqrt{1\,005\,000} - 1\,000$ | $2.496883$ | $0.003117$ |
| $10\,000$ | $\sqrt{100\,050\,000} - 10\,000$ | $2.499688$ | $0.000312$ |
| $100\,000$ | $\sqrt{10\,000\,500\,000} - 100\,000$ | $2.499969$ | $0.000031$ |

#### Sketch of Sequence Behavior ($a_n$ vs. $n$)

```text
  a_n
   ^
2.5| - - - - - - - - - - - - - - - - - - - - - - - - (Asymptote y = 2.5)
   |                                        . - ~ ~ ~
   |                                . - ~ ~ '
2.2|                        . - ~ ~ '
   |                . - ~ ~ '
1.5|        . - ~ ~ '
   +-------+--------+--------+--------+--------+---> n
           1       10      100     1,000   10,000
