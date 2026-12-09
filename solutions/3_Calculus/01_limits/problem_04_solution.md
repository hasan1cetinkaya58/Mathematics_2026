## Exercise 4: Powers and Oscillation

### Problem Statement

Analyze

$$\left(\frac{2}{3}\right)^n, \qquad \left(\frac{3}{2}\right)^n, \qquad (-1)^n, \qquad \frac{(-1)^n}{n}.$$

For each sequence, describe the type of behavior and justify your answer.

---

### 1. First Sequence: $a_n = \left(\frac{2}{3}\right)^n$

* **Behavior Type:** **Convergent** (monotonically decreasing to $0$).
* **Limit:**
  $$\lim_{n \to \infty} \left(\frac{2}{3}\right)^n = 0$$
* **Justification:**
  This is a geometric sequence $q^n$ whose common ratio satisfies $|q| = \frac{2}{3} < 1$. Multiplying repeatedly by a positive number strictly less than $1$ shrinks every consecutive term ($a_{n+1} = \frac{2}{3}a_n < a_n$), driving the terms arbitrarily close to $0$ as $n \to \infty$.

---

### 2. Second Sequence: $b_n = \left(\frac{3}{2}\right)^n$

* **Behavior Type:** **Divergent to $+\infty$** (monotonically increasing without bound).
* **Limit:**
  $$\lim_{n \to \infty} \left(\frac{3}{2}\right)^n = +\infty$$
* **Justification:**
  This is a geometric sequence $q^n$ with common ratio $q = \frac{3}{2} = 1 + \frac{1}{2} > 1$. By Bernoulli's inequality, for all $n \ge 1$:
  $$\left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}$$
  Since $1 + \frac{n}{2} \to +\infty$ as $n \to \infty$, the sequence grows unboundedly and diverges to $+\infty$.

---

### 3. Third Sequence: $c_n = (-1)^n$

* **Behavior Type:** **Divergent by oscillation** (bounded, alternating between $-1$ and $1$).
* **Limit:**
  $$\lim_{n \to \infty} (-1)^n \quad \text{does not exist}$$
* **Justification:**
  The sequence alternates indefinitely: $-1, 1, -1, 1, \dots$. Consider two subsequences:
  * For even indices $n = 2k$: $c_{2k} = (-1)^{2k} = 1 \to 1$.
  * For odd indices $n = 2k + 1$: $c_{2k+1} = (-1)^{2k+1} = -1 \to -1$.

  Because two subsequences converge to different limits ($1 \ne -1$), the sequence fails to approach any single number and diverges.

---

### 4. Fourth Sequence: $d_n = \frac{(-1)^n}{n}$

* **Behavior Type:** **Convergent with damped oscillation** (alternating in sign while shrinking to $0$).
* **Limit:**
  $$\lim_{n \to \infty} \frac{(-1)^n}{n} = 0$$
* **Justification:**
  Although the signs alternate between positive and negative, the magnitude $|d_n| = \frac{1}{n}$ tends to $0$. For every $n \ge 1$, the terms satisfy the inequality:
  $$-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$$
  Since both bounding sequences satisfy $\lim_{n \to \infty} \left(-\frac{1}{n}\right) = 0$ and $\lim_{n \to \infty} \frac{1}{n} = 0$, the **Squeeze Theorem** guarantees that $\lim_{n \to \infty} \frac{(-1)^n}{n} = 0$.

---

### Summary Table

| Sequence | Pattern | Behavior Type | Limit as $n \to \infty$ |
| :--- | :--- | :--- | :--- |
| $\left(\frac{2}{3}\right)^n$ | Geometric, $\|q\| < 1$ | **Convergent** (monotonic decay) | $0$ |
| $\left(\frac{3}{2}\right)^n$ | Geometric, $q > 1$ | **Divergent** (unbounded growth) | $+\infty$ |
| $(-1)^n$ | Constant-amplitude alternation | **Divergent** (oscillating) | Does not exist |
| $\frac{(-1)^n}{n}$ | Damped alternation | **Convergent** (oscillating to $0$) | $0$ |
