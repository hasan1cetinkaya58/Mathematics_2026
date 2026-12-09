## Exercise 8: Sphere

### Problem Statement

Reduce the equation

$$x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

---

### Step 1: Group Variables and Move the Constant Term

Group the $x$-terms, $y$-terms, and $z$-terms together, and move the constant term $-2$ to the right-hand side:

$$(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2$$

---

### Step 2: Complete the Square for Each Variable

Complete the square inside each group by taking half of each linear coefficient and squaring it:
* For $x^2 - 4x$: add $\left(\frac{-4}{2}\right)^2 = (-2)^2 = 4$
* For $y^2 + 2y$: add $\left(\frac{2}{2}\right)^2 = (1)^2 = 1$
* For $z^2 - 6z$: add $\left(\frac{-6}{2}\right)^2 = (-3)^2 = 9$

Add these three values ($4$, $1$, and $9$) to both sides of the equation to preserve equality:

$$(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9$$

---

### Step 3: Write in Canonical Form

Rewrite each quadratic trinomial as a squared binomial and sum the constants on the right-hand side:

$$(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$$

Since $16 = 4^2$, the canonical form of the sphere is:

$$(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 4^2$$

---

### Step 4: Identify the Center and Radius

Comparing with the standard sphere equation $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:

$$\text{Center: } C = (2, -1, 3)$$

$$\text{Radius: } R = \sqrt{16} = 4$$

---

### Step 5: Find Two Points on the Sphere and Verify

We can obtain points on the sphere by moving a distance of $R = 4$ from the center $C(2, -1, 3)$ along any coordinate axis:

1. **First point** (shift by $+4$ along the $x$-axis):
   $$P_1 = (2 + 4, -1, 3) = (6, -1, 3)$$

2. **Second point** (shift by $-4$ along the $z$-axis):
   $$P_2 = (2, -1, 3 - 4) = (2, -1, -1)$$

#### Verification in the Original Equation

Substitute $P_1(6, -1, 3)$ into $x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$:

$$6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 46 - 46 = 0$$

Substitute $P_2(2, -1, -1)$ into $x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$:

$$2^2 + (-1)^2 + (-1)^2 - 4(2) + 2(-1) - 6(-1) - 2 = 4 + 1 + 1 - 8 - 2 + 6 - 2 = 12 - 12 = 0$$

Both points satisfy the equation, confirming they lie on the sphere.
