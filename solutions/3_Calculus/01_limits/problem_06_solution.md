## Exercise 6: From a Sequence to a Function — Limit at Infinity

### Problem Statement

Compute

$$\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2}.$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

---

### Step 1: Factor Out the Highest Power of $x$

The highest power of $x$ appearing in both the numerator and the denominator is $x^2$. Factor $x^2$ out of every term in both the numerator and the denominator:

$$\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \lim_{x \to \infty} \frac{x^2\left(3 - \frac{1}{x} + \frac{1}{x^2}\right)}{x^2\left(5 + \frac{4}{x} - \frac{2}{x^2}\right)}$$

---

### Step 2: Cancel the Common Factor $x^2$

For all $x \ne 0$, $x^2 \ne 0$, so we can cancel $x^2$ from the numerator and the denominator:

$$\lim_{x \to \infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}$$

---

### Step 3: Evaluate the Limit

As $x \to \infty$, every reciprocal term $\frac{c}{x^k}$ ($k > 0$) approaches $0$:

$$\lim_{x \to \infty} \frac{1}{x} = 0, \qquad \lim_{x \to \infty} \frac{1}{x^2} = 0, \qquad \lim_{x \to \infty} \frac{4}{x} = 0, \qquad \lim_{x \to \infty} \frac{2}{x^2} = 0$$

Applying the sum and quotient limit laws yields:

$$\lim_{x \to \infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}} = \frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}$$

---

### Comparison with Exercise 1: What Stays the Same vs. What Changes

#### What Stays the Same
1. **Algebraic Technique:** The computational procedure is identical—factor out the highest-degree term ($x^2$ instead of $n^2$), cancel it, and use the fact that negative powers ($\frac{1}{x}, \frac{1}{x^2}$) vanish as the argument grows without bound.
2. **Dominant-Term Principle:** Lower-degree terms become negligible compared to the leading terms $3x^2$ and $5x^2$, so the limit equals the ratio of the leading coefficients ($\frac{3}{5}$, just as Exercise 1 gave $\frac{4}{2} = 2$).
3. **Arithmetic Limit Laws:** The sum, difference, constant-multiple, and quotient rules for limits apply identically.

#### What Changes When Moving from $n$ to $x$
1. **Discrete vs. Continuous Domain:** In Exercise 1, $n \in \mathbb{N} = \{1, 2, 3, \dots\}$ takes only discrete positive integer values. Here, $x \in \mathbb{R}$ varies continuously through all real numbers, meaning the expression must approach $\frac{3}{5}$ along *every* path of large real values, not just at integer steps.
2. **Direction of Infinity ($+\infty$ vs. $-\infty$):** Because $n$ is a natural number, $n \to \infty$ automatically means $n \to +\infty$. For a real variable $x$, one must distinguish between $x \to +\infty$ and $x \to -\infty$ (though for a rational function like this one, both limits equal $\frac{3}{5}$, expressions with odd-degree radicals or exponentials can behave differently at $+\infty$ and $-\infty$).
3. **Domain Restrictions (Poles):** Unlike a sequence defined on $\mathbb{N}$ whose denominator might never vanish for $n \ge 1$, a rational function of $x \in \mathbb{R}$ can have real roots in its denominator ($5x^2 + 4x - 2 = 0$ at $x = \frac{-2 \pm \sqrt{14}}{5}$). Because those poles lie inside a bounded interval, the function is still well-defined for all sufficiently large $x$ (specifically for $x > \frac{-2 + \sqrt{14}}{5} \approx 0.35$).
