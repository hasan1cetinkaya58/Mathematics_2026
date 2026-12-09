## Exercise 7: Limit at a Point and Canceling a Factor

### Problem Statement

Compute

$$\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3}.$$

Explain why the value of the function at $x = 3$ is not needed to compute the limit.

---

### Step 1: Check Direct Substitution (Identify the Indeterminate Form)

Attempting to substitute $x = 3$ directly into the numerator and denominator yields:

$$\frac{3^2 - 4(3) + 3}{3 - 3} = \frac{9 - 12 + 3}{0} = \frac{0}{0}$$

This produces the indeterminate form $\frac{0}{0}$, which tells us that $x = 3$ is a root of both the numerator and the denominator and that they share a common factor of $(x - 3)$.

---

### Step 2: Factor the Numerator

Factor the quadratic expression $x^2 - 4x + 3$ by finding two numbers that multiply to $+3$ and add to $-4$ (namely $-1$ and $-3$):

$$x^2 - 4x + 3 = (x - 1)(x - 3)$$

Substitute this factorization back into the limit:

$$\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3} = \lim_{x \to 3} \frac{(x - 1)(x - 3)}{x - 3}$$

---

### Step 3: Cancel the Common Factor and Evaluate the Limit

In the definition of $\lim_{x \to 3}$, we consider values of $x$ arbitrarily close to $3$, **excluding $x = 3$ itself** ($x \ne 3$). Because $x \ne 3$, we have $x - 3 \ne 0$, which allows us to cancel the factor $(x - 3)$:

$$\lim_{x \to 3} \frac{(x - 1)(x - 3)}{x - 3} = \lim_{x \to 3} (x - 1)$$

Now $x - 1$ is a simple linear polynomial, so we can evaluate the limit by direct substitution:

$$\lim_{x \to 3} (x - 1) = 3 - 1 = 2$$

---

### Why the Value of the Function at $x = 3$ Is Not Needed

1. **Definition of a Limit Excludes the Target Point:** By definition, $\lim_{x \to a} f(x) = L$ depends **only** on the behavior of $f(x)$ in a punctured neighborhood $0 < |x - a| < \delta$ around $a$. The point $x = a$ is deliberately excluded—a limit describes where the function is *heading* as $x$ approaches $3$, not what happens *at* $x = 3$.
2. **Equal Functions Away from $x = 3$ Have the Same Limit:** Let $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ and $g(x) = x - 1$. Even though $f(3)$ is undefined (a removable "hole" at $(3, 2)$ on the graph) while $g(3) = 2$, the two functions are completely identical for every $x \ne 3$:
   $$f(x) = g(x) \quad \text{for all } x \ne 3$$
   Since limits depend exclusively on values where $x \ne 3$, both functions must share the exact same limit at $x = 3$, regardless of whether $f(3)$ is undefined, equal to $2$, or assigned any arbitrary value.
