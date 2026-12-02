# Exercise 3. Ellipse

## Question

**Given:**

The canonical equation of an ellipse in $\mathbb{R}^2$:

$$\frac{x^2}{25} + \frac{y^2}{9} = 1$$

**Required:**

1. Find the semiaxis lengths.
2. Find the intercepts with the coordinate axes.
3. Make a sketch of the ellipse.
4. Explain along which axis the ellipse is more stretched and how this is directly visible in the equation.

> **Why this exercise:** Teaches how to read the size and orientation of an ellipse without additional conceptual machinery.

---

## Solution

### Step 1. Find the Semiaxis Lengths

Compare the given equation with the standard canonical form of an ellipse centered at the origin:

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$$

Matching the denominators gives:

$$a^2 = 25 \implies a = \sqrt{25} = 5, \qquad b^2 = 9 \implies b = \sqrt{9} = 3$$

- **Horizontal semiaxis length (along the $x$-axis):** $a = 5$
- **Vertical semiaxis length (along the $y$-axis):** $b = 3$

*(The full major axis has length $2a = 10$, and the full minor axis has length $2b = 6$.)*

---

### Step 2. Find the Intercepts with the Coordinate Axes

1. **$x$-intercepts (set $y = 0$):**

   $$\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies x^2 = 25 \implies x = \pm 5$$

   The $x$-intercepts (vertices) are **$(-5, 0)$** and **$(5, 0)$**.

2. **$y$-intercepts (set $x = 0$):**

   $$\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3$$

   The $y$-intercepts (co-vertices) are **$(0, -3)$** and **$(0, 3)$**.

---

### Step 3. Sketch of the Ellipse

```text
             y
             ^
             |     (0, 3)
             |   .-""""""-.
           .-'              '-.
(-5, 0)   |         +          |   (5, 0) ---> x
           '-.              .-'
             '-............-'
             |     (0, -3)
