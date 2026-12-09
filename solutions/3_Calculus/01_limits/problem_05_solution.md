## Exercise 5: The Classical Limit Leading to the Number $e$

### Problem Statement

Compute

$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n.$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

---

### Step 1: Value of the Limit

By the classical definition of Euler's number $e$, this limit is:

$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828\dots$$

*(Why this is non-trivial: as $n \to \infty$, the base $1 + \frac{1}{n} \to 1$ while the exponent $n \to +\infty$, creating the indeterminate form $1^\infty$. Neither factor wins completely—their competing effects balance at the irrational constant $e$.)*

---

### Step 2: Numerical Values for Increasing $n$

Let $a_n = \left(1 + \frac{1}{n}\right)^n$. Computing the terms for progressively larger values of $n$ gives:

| $n$ | Expression $\left(1 + \frac{1}{n}\right)^n$ | Decimal Approximation | Difference $e - a_n$ |
| :--- | :--- | :--- | :--- |
| $1$ | $\left(1 + 1\right)^1 = 2^1$ | $2.000000$ | $\approx 0.718282$ |
| $2$ | $\left(1 + \frac{1}{2}\right)^2 = \left(\frac{3}{2}\right)^2$ | $2.250000$ | $\approx 0.468282$ |
| $5$ | $\left(1 + \frac{1}{5}\right)^5 = (1.2)^5$ | $2.488320$ | $\approx 0.229962$ |
| $10$ | $\left(1 + \frac{1}{10}\right)^{10} = (1.1)^{10}$ | $2.593742$ | $\approx 0.124539$ |
| $100$ | $\left(1 + \frac{1}{100}\right)^{100} = (1.01)^{100}$ | $2.704814$ | $\approx 0.013468$ |
| $1\,000$ | $\left(1 + \frac{1}{1000}\right)^{1000} = (1.001)^{1000}$ | $2.716924$ | $\approx 0.001358$ |
| $10\,000$ | $\left(1 + \frac{1}{10000}\right)^{10000} = (1.0001)^{10000}$ | $2.718146$ | $\approx 0.000136$ |

---

### Step 3: Comparison Between Observed Behavior and the Limit

1. **Monotonic Increase from Below:** Every computed term is strictly less than $e$ ($a_n < e$), and each increase in $n$ produces a strictly larger value ($a_1 < a_2 < a_5 < a_{10} < \dots$).
2. **Slow Convergence Rate:** The error $e - a_n$ shrinks relatively slowly—roughly proportionally to $\frac{e}{2n}$. Multiplying $n$ by $10$ yields approximately one additional accurate decimal digit (for example, $n = 100$ gives $2.70$, $n = 1\,000$ gives $2.716$, and $n = 10\,000$ gives $2.7181$).

---

### Step 4: Why a Few Values Do Not Constitute a Proof

Checking finitely many terms—even up to $n = 10\,000$ or $n = 10^9$—provides strong numerical intuition, **not** a mathematical proof, for three fundamental reasons:

1. **Limits Depend Only on the Infinite Tail:** The definition of $\lim_{n \to \infty} a_n = L$ requires that $|a_n - L| < \varepsilon$ for **all** sufficiently large $n$ ($n > N$). Any finite list of terms covers only an initial segment $\{1, 2, \dots, N_0\}$ and says nothing with certainty about the infinitely many indices $n > N_0$.
2. **Apparent Stabilization Can Be Misleading:** A sequence can appear to level off over millions of terms before eventually diverging or shifting. For instance, the sequence
   $$b_n = \left(1 + \frac{1}{n}\right)^n + \frac{n}{10^{100}}$$
   matches $a_n$ to over $90$ decimal places for every $n \le 10\,000$, yet $\lim_{n \to \infty} b_n = +\infty$.
3. **Numerical Calculations Cannot Identify Exact Values:** Finite decimal approximations can never distinguish $e$ from a nearby rational or algebraic number (such as $2.718281828459$) without an analytical argument—such as proving via the **Binomial Theorem** and the **Monotone Convergence Theorem** that $a_n$ is strictly increasing and bounded above by $3$.
