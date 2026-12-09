## Exercise 9: Ellipsoid and Its Cross-Sections

### Problem Statement

Consider the ellipsoid

$$\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1.$$

Give the semiaxis lengths, describe the cross-section $z = 0$, and explain how the cross-sections $z = c$ change for $|c| < 4$.

---

### Step 1: Semiaxis Lengths

Compare the given equation with the standard canonical equation of an ellipsoid centered at the origin $(0, 0, 0)$:

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1$$

Taking the positive square roots of the denominators gives the three semiaxis lengths along the coordinate axes:

$$a^2 = 9 \implies a = 3 \quad (\text{along the } x\text{-axis})$$

$$b^2 = 4 \implies b = 2 \quad (\text{along the } y\text{-axis})$$

$$c^2 = 16 \implies c = 4 \quad (\text{along the } z\text{-axis})$$

---

### Step 2: Cross-Section at $z = 0$

Substitute $z = 0$ into the ellipsoid equation to find its intersection with the $xy$-plane:

$$\frac{x^2}{9} + \frac{y^2}{4} + \frac{0^2}{16} = 1$$

$$\frac{x^2}{9} + \frac{y^2}{4} = 1$$

This cross-section is an **ellipse** in the plane $z = 0$, centered at $(0, 0, 0)$, with:
* **Major semiaxis** $a = 3$ along the $x$-axis (vertices at $(\pm 3, 0, 0)$)
* **Minor semiaxis** $b = 2$ along the $y$-axis (vertices at $(0, \pm 2, 0)$)

---

### Step 3: Family of Cross-Sections $z = c$ for $|c| < 4$

To examine horizontal slices parallel to the $xy$-plane, substitute $z = c$ (with $-4 < c < 4$) into the equation:

$$\frac{x^2}{9} + \frac{y^2}{4} + \frac{c^2}{16} = 1$$

Move the constant term $\frac{c^2}{16}$ to the right-hand side:

$$\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}$$

Because $|c| < 4$, we have $1 - \frac{c^2}{16} > 0$. Divide both sides by $k(c) = 1 - \frac{c^2}{16}$ to write the slice in canonical ellipse form:

$$\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1$$

#### How the Cross-Sections Evolve as $|c|$ Varies:

1. **Shape:** Every horizontal plane $z = c$ with $|c| < 4$ intersects the ellipsoid in an **ellipse** centered at $(0, 0, c)$ whose semiaxes are:

   $$a(c) = 3\sqrt{1 - \frac{c^2}{16}}, \qquad b(c) = 2\sqrt{1 - \frac{c^2}{16}}$$

2. **Constant Aspect Ratio:** Because both semiaxes scale by the exact same factor $\sqrt{1 - \frac{c^2}{16}}$, all cross-sections are **geometrically similar** ellipses with a fixed axis ratio:

   $$\frac{a(c)}{b(c)} = \frac{3}{2}$$

3. **Size Behavior:**
   * **At $c = 0$ (equator):** The ellipse reaches its maximum size with semiaxes $a(0) = 3$ and $b(0) = 2$.
   * **As $|c|$ increases toward $4$:** The scaling factor $\sqrt{1 - \frac{c^2}{16}}$ decreases monotonically, so the ellipses shrink smoothly and symmetrically above and below the $xy$-plane.
   * **At the boundary $|c| = 4$ (poles):** The cross-section degenerates into the single top and bottom polar points $(0, 0, 4)$ and $(0, 0, -4)$ (and for $|c| > 4$, the cross-section is empty).
