# Exercise 8. Intersection Point of a Line and a Plane

## Question

**Given:**

A line $L$ and a plane $\Pi$ in $\mathbb{R}^3$:

$$L: (x, y, z) = (1, 0, 2) + t(1, 2, -1), \qquad t \in \mathbb{R}$$

$$\Pi: x + y + z = 4$$

**Required:**

1. Find the intersection point of the line $L$ and the plane $\Pi$.
2. Check the result by substituting it into both descriptions.

> **Why this exercise:** Practices the most important computational case of the line–plane relationship.

---

## Solution

### Step 1. Check That the Line Intersects the Plane Uniquely

Extract the direction vector of $L$ and the normal vector of $\Pi$:

$$d = (1, 2, -1), \qquad n = (1, 1, 1)$$

Compute their dot product:

$$d \cdot n = 1 \cdot 1 + 2 \cdot 1 + (-1) \cdot 1 = 1 + 2 - 1 = 2 \neq 0$$

Since $d \cdot n \neq 0$, the line $L$ is not parallel to $\Pi$ and therefore intersects $\Pi$ at a single unique point.

---

### Step 2. Substitute the Parametric Equations into the Plane Equation

Write the parametric coordinate equations of $L$:

$$x = 1 + t, \qquad y = 2t, \qquad z = 2 - t$$

Substitute $x$, $y$, and $z$ into $\Pi: x + y + z = 4$:

$$(1 + t) + (2t) + (2 - t) = 4$$

Combine like terms and solve for $t$:

$$3 + 2t = 4 \implies 2t = 1 \implies t = \frac{1}{2}$$

---

### Step 3. Compute the Coordinates of the Intersection Point

Substitute $t = \dfrac{1}{2}$ back into the parametric equation of $L$:

$$(x, y, z) = (1, 0, 2) + \frac{1}{2}(1, 2, -1) = \left(1 + \frac{1}{2},\ 0 + 1,\ 2 - \frac{1}{2}\right) = \left(\frac{3}{2},\ 1,\ \frac{3}{2}\right)$$

Thus, the intersection point is $P = \left(\dfrac{3}{2},\ 1,\ \dfrac{3}{2}\right)$.

---

### Step 4. Verify the Result in Both Descriptions

1. **In the plane equation ($x + y + z = 4$):**

$$\frac{3}{2} + 1 + \frac{3}{2} = \frac{6}{2} + 1 = 3 + 1 = 4 \quad (\text{satisfied})$$

2. **In the line equation ($(x, y, z) = (1, 0, 2) + t(1, 2, -1)$):**

Check each coordinate for $t = \dfrac{1}{2}$:

$$1 + \frac{1}{2} = \frac{3}{2}, \qquad 0 + 2\left(\frac{1}{2}\right) = 1, \qquad 2 - \frac{1}{2} = \frac{3}{2}$$

All three coordinates match $P = \left(\dfrac{3}{2},\ 1,\ \dfrac{3}{2}\right)$ simultaneously for $t = \dfrac{1}{2}$, confirming that $P$ lies on both $L$ and $\Pi$.

---

### Final Answer

- **Parameter value:** $t = \dfrac{1}{2}$
- **Intersection point:** $P = \left(\dfrac{3}{2},\ 1,\ \dfrac{3}{2}\right)$
