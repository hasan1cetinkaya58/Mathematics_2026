# Exercise 10. Projection of a Point onto a Plane

## Question

**Given:**

A point $P = (2, 1, 3)$ and a plane $\Pi: x + y + z = 3$ in $\mathbb{R}^3$.

**Required:**

1. Find the orthogonal projection $P'$ of $P$ onto the plane $\Pi$.
2. Find the reflection $P''$ of $P$ across the plane $\Pi$.
3. Check that the midpoint of the segment joining $P$ and $P''$ lies on the plane $\Pi$.

> **Why this exercise:** Combines the normal, intersection, and distance into the construction of a projection and reflection.

---

## Solution

### Step 1. Construct the Line Through $P$ Perpendicular to $\Pi$

From the plane equation $\Pi: x + y + z = 3$, read off the normal vector:

$$n = (1, 1, 1)$$

The orthogonal projection $P'$ is the intersection of $\Pi$ with the line $L$ passing through $P = (2, 1, 3)$ in the direction of $n = (1, 1, 1)$:

$$L: (x, y, z) = (2, 1, 3) + t(1, 1, 1), \qquad t \in \mathbb{R}$$

In component form:

$$x = 2 + t, \qquad y = 1 + t, \qquad z = 3 + t$$

---

### Step 2. Find the Orthogonal Projection $P'$

Substitute the parametric coordinates of $L$ into the plane equation $x + y + z = 3$:

$$(2 + t) + (1 + t) + (3 + t) = 3$$

Combine like terms and solve for $t$:

$$6 + 3t = 3 \implies 3t = -3 \implies t = -1$$

Substitute $t = -1$ back into the equation of $L$ to obtain the projection $P'$:

$$P' = (2 + (-1),\ 1 + (-1),\ 3 + (-1)) = (1, 0, 2)$$

*(Check that $P' \in \Pi$: $1 + 0 + 2 = 3$, satisfied.)*

---

### Step 3. Find the Reflection $P''$ Across $\Pi$

Because $P'$ is the midpoint of $P$ and its mirror reflection $P''$ (moving twice as far along the normal direction from $P$, corresponding to $t = 2(-1) = -2$):

$$P' = \frac{P + P''}{2} \implies P'' = 2P' - P$$

Substituting $P' = (1, 0, 2)$ and $P = (2, 1, 3)$:

$$P'' = 2(1, 0, 2) - (2, 1, 3) = (2, 0, 4) - (2, 1, 3) = (0, -1, 1)$$

*(Equivalently, at $t = -2$ on $L$: $(2 - 2,\ 1 - 2,\ 3 - 2) = (0, -1, 1)$.)*

---

### Step 4. Check That the Midpoint Lies on the Plane

Compute the midpoint $M$ of the segment $\overline{PP''}$ joining $P = (2, 1, 3)$ and $P'' = (0, -1, 1)$:

$$M = \left(\frac{2 + 0}{2},\ \frac{1 + (-1)}{2},\ \frac{3 + 1}{2}\right) = (1, 0, 2) = P'$$

Substitute $M = (1, 0, 2)$ into the plane equation $x + y + z = 3$:

$$1 + 0 + 2 = 3 \quad (\text{satisfied})$$

The midpoint $M = (1, 0, 2)$ coincides with the orthogonal projection $P'$ and lies on the plane $\Pi$.

---

### Final Answer

- **Orthogonal projection $P'$:** $(1, 0, 2)$
- **Reflection $P''$:** $(0, -1, 1)$
- **Midpoint verification:** $M = \dfrac{P + P''}{2} = (1, 0, 2) = P'$, which satisfies $1 + 0 + 2 = 3$ and therefore lies on $\Pi$.
