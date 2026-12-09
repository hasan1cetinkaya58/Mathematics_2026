## Exercise 2: Different Growth Rates

### Problem Statement

Compute

$$\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}, \qquad \lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}.$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

---

### 1. First Limit: $\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}$

Identify the highest power of $n$ in the entire fraction, which is $n^2$ in the denominator. Factor $n^2$ out of both the numerator and the denominator:

$$\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} = \lim_{n \to \infty} \frac{n^2\left(\frac{3}{n} + \frac{1}{n^2}\right)}{n^2\left(1 + \frac{4}{n^2}\right)}$$

Cancel the common factor $n^2$ for $n \ge 1$:

$$\lim_{n \to \infty} \frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}$$

Since $\frac{3}{n} \to 0$, $\frac{1}{n^2} \to 0$, and $\frac{4}{n^2} \to 0$ as $n \to \infty$:

$$\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} = \frac{0 + 0}{1 + 0} = \frac{0}{1} = 0$$

---

### 2. Second Limit: $\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}$

Factor the highest power of the denominator ($n^2$) from both the numerator and the denominator (or factor $n^3$ from the top and $n^2$ from the bottom):

$$\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = \lim_{n \to \infty} \frac{n^3\left(2 - \frac{1}{n^2}\right)}{n^2\left(5 + \frac{1}{n^2}\right)}$$

Simplify $\frac{n^3}{n^2} = n$:

$$\lim_{n \to \infty} n \cdot \frac{2 - \frac{1}{n^2}}{5 + \frac{1}{n^2}}$$

As $n \to \infty$:
* The factor $n \to +\infty$.
* The fractional part approaches $\frac{2 - 0}{5 + 0} = \frac{2}{5} > 0$.

Multiplying an expression growing to $+\infty$ by a positive constant $\frac{2}{5}$ yields $+\infty$:

$$\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = +\infty$$

---

### 3. Comparison of the Two Cases

* **In the first limit ($\frac{3n + 1}{n^2 + 4}$):** The denominator has degree $2$ while the numerator has degree $1$. Because $n^2$ grows much faster than $3n$, the denominator overwhelms the numerator, pulling the quotient down to **$0$**.
* **In the second limit ($\frac{2n^3 - n}{5n^2 + 1}$):** The numerator has degree $3$ while the denominator has degree $2$. Because $2n^3$ grows faster than $5n^2$ (asymptotically behaving like $\frac{2}{5}n$), the numerator outpaces the denominator without bound, driving the quotient to **$+\infty$**.

---

### 4. General Observation for Rational Sequences

Consider a rational sequence formed by two polynomials $P(n) = a_p n^p + \dots + a_0$ (of degree $p$, with $a_p \ne 0$) and $Q(n) = b_q n^q + \dots + b_0$ (of degree $q$, with $b_q \ne 0$):

$$\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \lim_{n \to \infty} \frac{a_p n^p}{b_q n^q} = \begin{cases} 0 & \text{if } p < q \quad (\text{denominator has higher degree}) \\[8pt] \dfrac{a_p}{b_q} & \text{if } p = q \quad (\text{equal degrees}) \\[8pt] +\infty \text{ or } -\infty & \text{if } p > q \quad (\text{numerator has higher degree, sign given by } \operatorname{sgn}(a_p / b_q)) \end{cases}$$
