# Exercise 11. Plane Containing a Line and a Point

## Question

**Given:**

A line $L$ and a point $P$ in $\mathbb{R}^3$:

$$L: (x, y, z) = (1, 0, 2) + t(1, 1, -1), \qquad t \in \mathbb{R}$$

$$P = (0, 2, 1)$$

**Required:**

1. Find the equation of the plane $\Pi$ containing both the line $L$ and the point $P$.
2. Check that both the entire line $L$ and the point $P$ lie in the plane obtained.

> **Why this exercise:** Requires independently constructing two linearly independent directions in the plane.

---

## Solution

### Step 1. Construct Two Linearly Independent Directions in the Plane

From the parametric equation of $L$, read off a base point $P_0$ on $L$ and the direction vector $d$ of $L$:

$$P_0 = (1, 0, 2), \qquad d = (1, 1, -1)$$

First, verify that $P = (0, 2, 1)$ does not already lie on $L$ (so that $L$ and $P$ uniquely determine a plane):

$$1 + t = 0 \implies t = -1, \qquad \text{but at } t = -1: \quad (1, 0, 2) - (1, 1, -1) = (0, -1, 3) \neq (0, 2, 1)$$

Since $P \notin L$, we construct a second direction vector $u$ lying in the plane by connecting $P_0$ to $P$:

$$u = \overrightarrow{P_0P} = P - P_0 = (0 - 1,\ 2 - 0,\ 1 - 2) = (-1, 2, -1)$$

Because $d = (1, 1, -1)$ and $u = (-1, 2, -1)$ are not scalar multiples of each other, they form two linearly independent direction vectors in $\Pi$.

---

### Step 2. Compute the Normal Vector and Equation of the Plane

Compute a normal vector $n = d \times u$ perpendicular to both $d$ and $u$:

$$n = (1, 1, -1) \times (-1, 2, -1) = \bigl(1(-1) - (-1)(2),\ (-1)(-1) - 1(-1),\ 1(2) - 1(-1)\bigr) = (1, 2, 3)$$

Using the point-normal equation $n \cdot (X - P_0) = 0$ with $n = (1, 2, 3)$ and $P_0 = (1, 0, 2)$:

$$1(x - 1) + 2(y - 0) + 3(z - 2) = 0$$

Expanding and simplifying:

$$x - 1 + 2y + 3z - 6 = 0 \implies x + 2y + 3z - 7 = 0$$

Thus, the equation of the plane is:

$$x + 2y + 3z = 7$$

---

### Step 3. Check That Both the Point $P$ and the Entire Line $L$ Lie in $\Pi$

1. **Check the point $P = (0, 2, 1)$:**

Substitute $(x, y, z) = (0, 2, 1)$ into $x + 2y + 3z = 7$:

$$0 + 2(2) + 3(1) = 0 + 4 + 3 = 7 \quad (\text{satisfied})$$

2. **Check the entire line $L: (x, y, z) = (1 + t,\ t,\ 2 - t)$ for all $t \in \mathbb{R}$:**

Substitute the general parametric point of $L$ into $x + 2y + 3z = 7$:

$$(1 + t) + 2(t) + 3(2 - t) = 1 + t + 2t + 6 - 3t = 7 + (1 + 2 - 3)t = 7$$

Because the parameter $t$ cancels out identically and $7 = 7$ holds for every $t \in \mathbb{R}$, the entire line $L$ lies inside the plane $\Pi$.

---

### Final Answer

- **Two independent directions in $\Pi$:** $d = (1, 1, -1)$ and $\overrightarrow{P_0P} = (-1, 2, -1)$
- **Normal vector:** $n = (1, 2, 3)$
- **Equation of the plane:** $x + 2y + 3z = 7$ (or $x + 2y + 3z - 7 = 0$)
