## Exercise 7: Classifying a Second-Degree Equation

### Problem Statement

Determine the type of object described by each of the following second-degree equations:

$$4x^2 + 9y^2 = 36, \qquad x^2 - y^2 = 1, \qquad x^2 - 4y = 0, \qquad x^2 + y^2 + 1 = 0$$

In the last case, explain why there are no real points.

---

### 1. First Equation: $4x^2 + 9y^2 = 36$

Divide both sides of the equation by $36$ so that the right-hand side equals $1$:

$$\frac{4x^2}{36} + \frac{9y^2}{36} = \frac{36}{36}$$

Simplify the fractions to obtain the canonical form:

$$\frac{x^2}{9} + \frac{y^2}{4} = 1$$

Since both squared terms have positive coefficients with unequal denominators ($a = 3$, $b = 2$), this equation describes an **ellipse** centered at the origin $(0, 0)$.

---

### 2. Second Equation: $x^2 - y^2 = 1$

Rewrite the equation with explicit denominators of $1$:

$$\frac{x^2}{1^2} - \frac{y^2}{1^2} = 1$$

Because the $x^2$ and $y^2$ terms have opposite signs and the right-hand side is $1$, this equation describes a **hyperbola** (specifically a rectangular hyperbola) centered at the origin $(0, 0)$ with horizontal transverse axis.

---

### 3. Third Equation: $x^2 - 4y = 0$

Isolate the squared variable on the left-hand side:

$$x^2 = 4y$$

Only one variable ($x$) is squared while the other ($y$) is linear. Comparing with the standard form $x^2 = 4py$ (where $p = 1$), this equation describes a **parabola** with vertex at the origin $(0, 0)$ opening upward along the positive $y$-axis.

---

### 4. Fourth Equation: $x^2 + y^2 + 1 = 0$

Move the constant term to the right-hand side:

$$x^2 + y^2 = -1$$

This equation describes an **imaginary circle** (or the **empty set** $\emptyset$ in the real plane $\mathbb{R}^2$).

**Why there are no real points:**
For any real numbers $x, y \in \mathbb{R}$, their squares are always non-negative:

$$x^2 \ge 0 \quad \text{and} \quad y^2 \ge 0$$

Consequently, the sum of their squares must also be non-negative:

$$x^2 + y^2 \ge 0$$

Since $-1 < 0$, no pair of real coordinates $(x, y)$ can satisfy $x^2 + y^2 = -1$.

---

### Summary Table

| Equation | Canonical Form | Geometric Object |
| :--- | :--- | :--- |
| $4x^2 + 9y^2 = 36$ | $\dfrac{x^2}{9} + \dfrac{y^2}{4} = 1$ | **Ellipse** |
| $x^2 - y^2 = 1$ | $\dfrac{x^2}{1} - \dfrac{y^2}{1} = 1$ | **Hyperbola** |
| $x^2 - 4y = 0$ | $x^2 = 4y$ | **Parabola** |
| $x^2 + y^2 + 1 = 0$ | $x^2 + y^2 = -1$ | **Empty set / Imaginary circle** (no real points) |
