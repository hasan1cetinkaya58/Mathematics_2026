# Exercise 7. A Line Relative to a Plane

## Question

**Given:**

A line $L$ and a plane $\Pi$ in $\mathbb{R}^3$:

$$L: (x, y, z) = (1, 1, 0) + t(1, -1, 0), \qquad t \in \mathbb{R}$$

$$\Pi: x + y + z = 2$$

**Required:**

1. Determine whether the line intersects the plane at one point, is parallel to it (without intersecting), or lies entirely in it.
2. Explain the role of the dot product of the direction vector and the normal vector.

> **Why this exercise:** Builds a universal test for the relative position of a line and a plane.

---

## Solution

### Step 1. Extract the Direction Vector and Normal Vector

From the parametric equation of $L$ and the general equation of $\Pi$:

- **Point on the line ($t = 0$):** $P_0 = (1, 1, 0)$
- **Direction vector of $L$:** $d = (1, -1, 0)$
- **Normal vector of $\Pi$:** $n = (1, 1, 1)$

---

### Step 2. Compute the Dot Product $d \cdot n$

Calculate the dot product of the line's direction vector $d$ and the plane's normal vector $n$:

$$d \cdot n = 1 \cdot 1 + (-1) \cdot 1 + 0 \cdot 1 = 1 - 1 + 0 = 0$$

Since $d \cdot n = 0$, the direction vector $d$ is orthogonal to the normal vector $n$, meaning the line $L$ is either strictly parallel to $\Pi$ or lies completely inside $\Pi$.

---

### Step 3. Substitute Parametric Equations into the Plane Equation

Express the coordinates of a general point on $L$ in terms of $t$:

$$x = 1 + t, \qquad y = 1 - t, \qquad z = 0$$

Substitute these expressions into $\Pi: x + y + z = 2$:

$$(1 + t) + (1 - t) + 0 = 2 \implies 2 = 2$$

This identity ($2 = 2$) holds for **every** $t \in \mathbb{R}$. In particular, the base point $P_0 = (1, 1, 0)$ satisfies $1 + 1 + 0 = 2$, so $P_0 \in \Pi$, and every point of $L$ lies in $\Pi$.

Therefore, **the line $L$ lies entirely in the plane $\Pi$**.

---

### Step 4. Role of the Dot Product $d \cdot n$ in the Universal Test

Substituting $X(t) = P_0 + td$ into $n \cdot X = D$ gives:

$$(d \cdot n)t = D - n \cdot P_0$$

This leads to a universal classification for any line and plane in $\mathbb{R}^3$:

1. **If $d \cdot n \neq 0$:** The line is not orthogonal to the normal vector, so there is a unique parameter $t = \dfrac{D - n \cdot P_0}{d \cdot n}$ and the line intersects the plane at **one unique point**.
2. **If $d \cdot n = 0$ and $n \cdot P_0 \neq D$:** The line moves parallel to the plane, and its base point is outside the plane ($0 \cdot t = \text{nonzero}$, no solution), so the line is **strictly parallel** to the plane.
3. **If $d \cdot n = 0$ and $n \cdot P_0 = D$:** The line moves parallel to the plane and passes through a point in the plane ($0 \cdot t = 0$, infinitely many solutions), so the **line lies entirely in the plane**.

---

### Final Answer

- **Relative position:** The line $L$ **lies entirely in** the plane $\Pi$.
- **Justification:** $d \cdot n = (1, -1, 0) \cdot (1, 1, 1) = 0$ (direction is parallel to the plane) and the base point $P_0 = (1, 1, 0)$ satisfies $1 + 1 + 0 = 2$ (so $P_0 \in \Pi$).
- **Role of $d \cdot n$:** Determines whether $L$ pierces $\Pi$ at one point ($d \cdot n \neq 0$) or runs parallel to $\Pi$ ($d \cdot n = 0$), in which case checking a single point $P_0$ distinguishes between lying in the plane and being disjoint from it.
