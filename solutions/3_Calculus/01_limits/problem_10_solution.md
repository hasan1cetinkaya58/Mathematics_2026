## Exercise 10: Continuity of a Piecewise Function

### Problem Statement

Find $a$ so that

$$f(x) = \begin{cases} ax + 1, & x < 2, \\ x^2 - 1, & x \ge 2 \end{cases}$$

is continuous at $x = 2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

---

### Step 1: Recall the Definition of Continuity at a Point

A function $f(x)$ is **continuous at $x = 2$** if and only if three conditions hold simultaneously:
1. $f(2)$ is defined,
2. $\lim_{x \to 2} f(x)$ exists (meaning the left-hand limit and right-hand limit exist and are equal), and
3. $\lim_{x \to 2} f(x) = f(2)$.

Equivalently, all three of the following quantities must exist and agree:

$$\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2)$$

---

### Step 2: Compute the Three Quantities at $x = 2$

1. **Function Value at $x = 2$:**
   Since $x = 2$ satisfies the condition $x \ge 2$, we use the second branch $f(x) = x^2 - 1$:
   $$f(2) = 2^2 - 1 = 4 - 1 = 3$$

2. **Left-Hand Limit ($x \to 2^-$):**
   For $x < 2$, $f(x)$ is given by the first branch $ax + 1$:
   $$\lim_{x \to 2^-} f(x) = \lim_{x \to 2^-} (ax + 1) = a(2) + 1 = 2a + 1$$

3. **Right-Hand Limit ($x \to 2^+$):**
   For $x > 2$, $f(x)$ is given by the second branch $x^2 - 1$:
   $$\lim_{x \to 2^+} f(x) = \lim_{x \to 2^+} (x^2 - 1) = 2^2 - 1 = 4 - 1 = 3$$

---

### Step 3: Explicit Comparison and Solving for $a$

| Quantity | Expression Used | Evaluated Value at $x = 2$ |
| :--- | :--- | :---: |
| **Left-hand limit** $\lim_{x \to 2^-} f(x)$ | $ax + 1$ ($x < 2$) | $2a + 1$ |
| **Right-hand limit** $\lim_{x \to 2^+} f(x)$ | $x^2 - 1$ ($x \ge 2$) | $3$ |
| **Function value** $f(2)$ | $x^2 - 1$ ($x = 2$) | $3$ |

* **Agreement between the right-hand limit and function value:** Notice that $\lim_{x \to 2^+} f(x) = 3 = f(2)$ already holds automatically because the second branch $x^2 - 1$ is a polynomial defined on the closed half-line $x \ge 2$.
* **Matching the left-hand limit:** For the two-sided limit $\lim_{x \to 2} f(x)$ to exist and equal $f(2)$, the left-hand limit must match the shared value $3$:

$$2a + 1 = 3$$

Subtract $1$ from both sides:

$$2a = 2$$

Divide by $2$:

$$a = 1$$

---

### Verification

When $a = 1$, the function becomes:

$$f(x) = \begin{cases} x + 1, & x < 2, \\ x^2 - 1, & x \ge 2 \end{cases}$$

At $x = 2$:

$$\lim_{x \to 2^-} f(x) = 2(1) + 1 = 3, \qquad \lim_{x \to 2^+} f(x) = 2^2 - 1 = 3, \qquad f(2) = 2^2 - 1 = 3.$$

Since $\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2) = 3$, the two branches meet seamlessly at the point $(2, 3)$ without a jump or gap, so **$f(x)$ is continuous at $x = 2$ for $a = 1$**.
