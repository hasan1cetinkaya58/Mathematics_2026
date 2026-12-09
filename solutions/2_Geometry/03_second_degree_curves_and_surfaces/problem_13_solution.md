## Exercise 13: Intersection of a Sphere and a Plane

### Problem Statement

Given the sphere

$$x^2 + y^2 + z^2 = 25$$

and the plane $z = 3$, find the equation of the intersection curve and its radius. Then describe what happens for $z = c$ depending on $c$.

---

### Step 1: Intersection with the Plane $z = 3$

Substitute $z = 3$ into the sphere equation $x^2 + y^2 + z^2 = 25$:

$$x^2 + y^2 + 3^2 = 25$$

$$x^2 + y^2 + 9 = 25$$

Subtract $9$ from both sides:

$$x^2 + y^2 = 16$$

Since $16 = 4^2$, the intersection curve is a **circle** lying in the plane $z = 3$, defined by the system of equations:

$$\begin{cases} x^2 + y^2 = 16 \\ z = 3 \end{cases}$$

From $r^2 = 16$, we obtain the center and radius of this intersection circle:

$$\text{Center: } (0, 0, 3)$$

$$\text{Radius: } r = \sqrt{16} = 4$$

---

### Step 2: General Cross-Sections $z = c$ Depending on $c$

Note that the sphere $x^2 + y^2 + z^2 = 25$ is centered at the origin $(0, 0, 0)$ with radius $R = 5$. Intersecting it with an arbitrary horizontal plane $z = c$ yields:

$$x^2 + y^2 + c^2 = 25 \implies x^2 + y^2 = 25 - c^2$$

Depending on the value of $c$, three distinct geometric cases occur:

#### 1. $|c| < 5$ (i.e., $-5 < c < 5$) — Circle of Radius $\sqrt{25 - c^2}$
* Here $25 - c^2 > 0$, so the plane cuts cleanly through the interior of the sphere.
* The intersection is a **circle** centered at $(0, 0, c)$ with radius:
  $$r(c) = \sqrt{25 - c^2}$$
* At $c = 0$ (the $xy$-plane), the intersection reaches its maximum size—the **great circle** $x^2 + y^2 = 25$ of radius $r(0) = 5$. As $|c|$ increases toward $5$, the circle shrinks continuously.

#### 2. $|c| = 5$ (i.e., $c = 5$ or $c = -5$) — Single Tangent Point
* Here $25 - c^2 = 0$, giving $x^2 + y^2 = 0 \implies x = 0, \, y = 0$.
* The plane is **tangent** to the sphere and touches it at a **single point** (radius $r = 0$):
  * North pole $(0, 0, 5)$ when $c = 5$
  * South pole $(0, 0, -5)$ when $c = -5$

#### 3. $|c| > 5$ (i.e., $c > 5$ or $c < -5$) — Empty Intersection ($\emptyset$)
* Here $25 - c^2 < 0$. Since $x^2 + y^2 \ge 0$ for all real $(x, y) \in \mathbb{R}^2$, no real points satisfy $x^2 + y^2 = 25 - c^2$.
* The plane passes completely outside the sphere, so the intersection is the **empty set** ($\emptyset$).

---

### Summary Table

| Value of $c$ | Equation $x^2 + y^2 = 25 - c^2$ | Geometric Intersection | Radius $r(c)$ |
| :--- | :--- | :--- | :--- |
| $c = 0$ | $x^2 + y^2 = 25$ | Great circle in $z = 0$ | $r = 5$ |
| $0 < |c| < 5$ | $x^2 + y^2 = 25 - c^2 > 0$ | Circle centered at $(0, 0, c)$ | $r = \sqrt{25 - c^2}$ |
| $|c| = 5$ | $x^2 + y^2 = 0$ | Single tangent point $(0, 0, \pm 5)$ | $r = 0$ |
| $|c| > 5$ | $x^2 + y^2 = 25 - c^2 < 0$ | **Empty set** ($\emptyset$) | Does not exist |
