## Exercise 1: Dominant Terms in a Sequence

### Problem Statement

Compute

$$\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.$$

Explain why the highest-degree terms determine the result.

---

### Step 1: Identify and Factor Out the Highest Power of $n$

The highest power of $n$ appearing in both the numerator and the denominator is $n^2$. Factor $n^2$ out of every term in both the numerator and the denominator:

$$\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \lim_{n \to \infty} \frac{n^2\left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}{n^2\left(2 + \frac{5}{n} - \frac{7}{n^2}\right)}$$

---

### Step 2: Cancel the Common Factor $n^2$

For $n \ge 1$, $n^2 \ne 0$, so we can cancel $n^2$ from the numerator and the denominator:

$$\lim_{n \to \infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}$$

---

### Step 3: Evaluate the Limit

As $n \to \infty$, any fraction of the form $\frac{c}{n^k}$ (with $k > 0$) approaches $0$:

$$\lim_{n \to \infty} \frac{3}{n} = 0, \qquad \lim_{n \to \infty} \frac{1}{n^2} = 0, \qquad \lim_{n \to \infty} \frac{5}{n} = 0, \qquad \lim_{n \to \infty} \frac{7}{n^2} = 0$$

Applying the arithmetic limit laws (sum and quotient rules) gives:

$$\lim_{n \to \infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}} = \frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2$$

---

### Why the Highest-Degree Terms Determine the Result

For very large values of $n$, higher powers of $n$ grow vastly faster than lower powers ($n^2 \gg n \gg 1$). Specifically:

1. **Relative Negligibility:** When compared to $n^2$, the lower-degree terms $-3n$ and $+1$ become arbitrarily small percentages of the total value because their ratios to $n^2$ ($\frac{-3}{n}$ and $\frac{1}{n^2}$) vanish as $n \to \infty$.
2. **Asymptotic Equivalence:** For large $n$, the numerator behaves like $4n^2$ ($4n^2 - 3n + 1 \sim 4n^2$) and the denominator behaves like $2n^2$ ($2n^2 + 5n - 7 \sim 2n^2$).
3. **Ratio of Leading Coefficients:** Because both polynomials have the exact same degree ($2$), their growth rates balance out in the quotient, leaving only the ratio of their leading coefficients:

$$\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \lim_{n \to \infty} \frac{4n^2}{2n^2} = \frac{4}{2} = 2$$
