# Exercise 2. Circle by Completing the Square

## Question

**Given:**

A general second-degree equation in $\mathbb{R}^2$:

$$x^2 + y^2 - 6x + 4y - 3 = 0$$

**Required:**

1. Reduce the equation to canonical form by completing the square.
2. Find the center and radius of the circle.
3. Substitute two simple points lying on the circle into both forms of the equation to verify equivalence.

> **Why this exercise:** Practices completing the square as a transition from a general equation to the geometry of the object.

---

## Solution

### Step 1. Group Terms and Complete the Square

Move the constant term $-3$ to the right-hand side and group the $x$-terms and $y$-terms together:

$$(x^2 - 6x) + (y^2 + 4y) = 3$$

Complete the square separately for $x$ and $y$:

- For $x^2 - 6x$: take half of $-6$, which is $-3$, and add $(-3)^2 = 9$ to both sides.
- For $y^2 + 4y$: take half of $+4$, which is $+2$, and add $(2)^2 = 4$ to both sides.

$$(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4$$

Rewrite each quadratic trinomial as a squared binomial:

$$(x - 3)^2 + (y + 2)^2 = 16$$

This is the canonical form $(x - h)^2 + (y - k)^2 = R^2$.

---

### Step 2. Identify the Center and Radius

Comparing $(x - 3)^2 + (y - (-2))^2 = 4^2$ with $(x - h)^2 + (y - k)^2 = R^2$:

- **Center:** $C = (h, k) = (3, -2)$
- **Radius:** $R = \sqrt{16} = 4$

---

### Step 3. Select Two Simple Points and Check Both Equations

Starting from the center $(3, -2)$ and moving a distance $R = 4$ along the coordinate directions gives simple integer points on the circle, such as:

- $P_1 = (3 + 4, -2) = (7, -2)$ (rightmost point)
- $P_2 = (3, -2 + 4) = (3, 2)$ (topmost point)

#### Check 1 — Point $P_1 = (7, -2)$

1. **In the canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

   $$(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16 \quad (\text{satisfied})$$

2. **In the general form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

   $$7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 53 - 53 = 0 \quad (\text{satisfied})$$

#### Check 2 — Point $P_2 = (3, 2)$

1. **In the canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

   $$(3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 16 \quad (\text{satisfied})$$

2. **In the general form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

   $$3^2 + 2^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 21 - 21 = 0 \quad (\text{satisfied})$$

---

### Final Answer

- **Canonical form:** $(x - 3)^2 + (y + 2)^2 = 16$
- **Center:** $(3, -2)$
- **Radius:** $R = 4$
- **Verification points:** $P_1 = (7, -2)$ and $P_2 = (3, 2)$ both yield $16 = 16$ in canonical form and $0 = 0$ in general form.
