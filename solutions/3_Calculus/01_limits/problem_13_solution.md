## Exercise 13: Fundamental Trigonometric Limit

### Problem Statement

Using

$$\lim_{x \to 0} \frac{\sin x}{x} = 1,$$

compute

$$\lim_{x \to 0} \frac{\sin 5x}{x}, \qquad \lim_{x \to 0} \frac{\sin 2x}{\sin 3x}.$$

In each case, show how you reduce the expression to the fundamental limit.

---

### 1. First Limit: $\lim_{x \to 0} \frac{\sin 5x}{x}$

#### Step 1: Identify the Indeterminate Form and Target Pattern
Direct substitution at $x = 0$ gives $\frac{\sin 0}{0} = \frac{0}{0}$. To apply the fundamental trigonometric limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$, the denominator must match the exact argument $u = 5x$ inside the sine function.

#### Step 2: Multiply and Divide by $5$
Multiply both the numerator and the denominator by $5$ (so the overall expression remains unchanged):

$$\lim_{x \to 0} \frac{\sin 5x}{x} = \lim_{x \to 0} \left(5 \cdot \frac{\sin 5x}{5x}\right) = 5 \lim_{x \to 0} \frac{\sin 5x}{5x}$$

#### Step 3: Substitute $u = 5x$ and Evaluate
Let $u = 5x$. Since $x \to 0$ implies $u \to 0$ (and $u \ne 0$ for $x \ne 0$), the limit reduces directly to the fundamental trigonometric limit:

$$5 \lim_{u \to 0} \frac{\sin u}{u} = 5 \cdot 1 = 5$$

---

### 2. Second Limit: $\lim_{x \to 0} \frac{\sin 2x}{\sin 3x}$

#### Step 1: Identify the Indeterminate Form
Direct substitution at $x = 0$ gives $\frac{\sin 0}{\sin 0} = \frac{0}{0}$. Here, **both** the numerator and the denominator contain sine functions with different arguments ($2x$ and $3x$).

#### Step 2: Divide Numerator and Denominator by $x$ and Match Each Argument
For $x \ne 0$, divide both the numerator and the denominator by $x$ (or multiply and divide by $2x$ and $3x$ respectively):

$$\lim_{x \to 0} \frac{\sin 2x}{\sin 3x} = \lim_{x \to 0} \frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}} = \lim_{x \to 0} \frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}} = \frac{2}{3} \cdot \frac{\lim_{x \to 0} \frac{\sin 2x}{2x}}{\lim_{x \to 0} \frac{\sin 3x}{3x}}$$

#### Step 3: Substitute $u = 2x$ and $v = 3x$ and Evaluate
As $x \to 0$, both $u = 2x \to 0$ and $v = 3x \to 0$. Applying $\lim_{t \to 0} \frac{\sin t}{t} = 1$ to both the numerator and the denominator (which is valid because the denominator limit $3 \cdot 1 = 3 \ne 0$) gives:

$$\frac{2}{3} \cdot \frac{\lim_{u \to 0} \frac{\sin u}{u}}{\lim_{v \to 0} \frac{\sin v}{v}} = \frac{2}{3} \cdot \frac{1}{1} = \frac{2}{3}$$

---

### Summary of Results

| Limit Expression | Algebraic Reduction | Final Value |
| :--- | :--- | :---: |
| $\lim_{x \to 0} \frac{\sin 5x}{x}$ | $5 \lim_{x \to 0} \frac{\sin 5x}{5x}$ | $5$ |
| $\lim_{x \to 0} \frac{\sin 2x}{\sin 3x}$ | $\frac{2}{3} \cdot \frac{\lim_{x \to 0} \frac{\sin 2x}{2x}}{\lim_{x \to 0} \frac{\sin 3x}{3x}}$ | $\frac{2}{3}$ |

*(General takeaway: For small $x \to 0$, $\sin(kx) \approx kx$, so any ratio $\frac{\sin(ax)}{\sin(bx)}$ reduces immediately to $\frac{a}{b}$ for $b \ne 0$.)*
