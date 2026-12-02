# Exercise 9. Distances

## Question

**Given:**

1. Point $P = (2, 3)$ and line $L: 3x + 4y - 10 = 0$ in $\mathbb{R}^2$.
2. Point $Q = (2, -1, 3)$ and plane $\Pi: 2x - 2y + z - 4 = 0$ in $\mathbb{R}^3$.

**Required:**

1. Compute the distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$.
2. Compute the distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$.
3. Compare the two formulas and explain their common connection with the normal direction.

> **Why this exercise:** Organizes two similar formulas through one geometric idea.

---

## Solution

### Step 1. Distance from $P = (2, 3)$ to the Line $3x + 4y - 10 = 0$

In $\mathbb{R}^2$, the perpendicular distance from a point $P = (x_0, y_0)$ to a line $Ax + By + C = 0$ with normal vector $n = (A, B)$ is:

$$d(P, L) = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}$$

Here $A = 3$, $B = 4$, $C = -10$, and $(x_0, y_0) = (2, 3)$:

$$d(P, L) = \frac{|3(2) + 4(3) - 10|}{\sqrt{3^2 + 4^2}} = \frac{|6 + 12 - 10|}{\sqrt{9 + 16}} = \frac{|8|}{\sqrt{25}} = \frac{8}{5} = 1.6$$

---

### Step 2. Distance from $Q = (2, -1, 3)$ to the Plane $2x - 2y + z - 4 = 0$

In $\mathbb{R}^3$, the perpendicular distance from a point $Q = (x_0, y_0, z_0)$ to a plane $Ax + By + Cz + D = 0$ with normal vector $n = (A, B, C)$ is:

$$d(Q, \Pi) = \frac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}}$$

Here $A = 2$, $B = -2$, $C = 1$, $D = -4$, and $(x_0, y_0, z_0) = (2, -1, 3)$:

$$d(Q, \Pi) = \frac{|2(2) - 2(-1) + 1(3) - 4|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{|4 + 2 + 3 - 4|}{\sqrt{4 + 4 + 1}} = \frac{|5|}{\sqrt{9}} = \frac{5}{3}$$

---

### Step 3. Comparison of the Two Formulas and Connection to the Normal Direction

Both formulas share the exact same algebraic and geometric structure:

| Space | Object Equation | Normal Vector $n$ | Distance Formula |
|---|---|---|---|
| $\mathbb{R}^2$ (Line) | $Ax + By + C = 0$ | $n = (A, B)$ | $\dfrac{\|n \cdot (P - X_0)\|}{\|n\|} = \dfrac{\|Ax_0 + By_0 + C\|}{\sqrt{A^2 + B^2}}$ |
| $\mathbb{R}^3$ (Plane) | $Ax + By + Cz + D = 0$ | $n = (A, B, C)$ | $\dfrac{\|n \cdot (Q - X_0)\|}{\|n\|} = \dfrac{\|Ax_0 + By_0 + Cz_0 + D\|}{\sqrt{A^2 + B^2 + C^2}}$ |

**Common geometric idea (orthogonal projection onto the normal):**

1. Pick any reference point $X_0$ lying on the line (or plane), so $n \cdot X_0 + C = 0$ (or $n \cdot X_0 + D = 0$).
2. The shortest distance from the external point $P$ (or $Q$) to the hyperplane is measured strictly **along the perpendicular (normal) direction** $n$.
3. That distance is the magnitude of the scalar projection of the displacement vector $\overrightarrow{X_0P} = P - X_0$ onto the unit normal vector $\hat{n} = \dfrac{n}{\|n\|}$:

$$d = \left| (P - X_0) \cdot \frac{n}{\|n\|} \right| = \frac{|n \cdot P - n \cdot X_0|}{\|n\|}$$

Substituting $-n \cdot X_0 = C$ (in $\mathbb{R}^2$) or $-n \cdot X_0 = D$ (in $\mathbb{R}^3$) immediately produces both formulas, showing they are dimension-specific instances of the single vector projection formula $\dfrac{|n \cdot (P - X_0)|}{\|n\|}$.

---

### Final Answer

- **Distance from $P = (2, 3)$ to $3x + 4y - 10 = 0$:** $\dfrac{8}{5}$ ($1.6$)
- **Distance from $Q = (2, -1, 3)$ to $2x - 2y + z - 4 = 0$:** $\dfrac{5}{3}$
- **Common principle:** Both formulas compute the absolute scalar projection $\dfrac{|n \cdot (P - X_0)|}{\|n\|}$ of the displacement vector onto the normal vector $n$, differing only in the dimension ($2$ vs. $3$) of $n$.
