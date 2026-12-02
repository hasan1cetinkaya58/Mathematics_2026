# Exercise 13. Closest Point on a Plane

## Question

**Given:**

A plane $\Pi: x + 2y + 2z = 4$ and an external point $P = (3, 0, 0)$ in $\mathbb{R}^3$.

**Required:**

1. Find the point $Q$ on the plane $\Pi$ closest to $P = (3, 0, 0)$.
2. Give the distance between $P$ and $\Pi$.
3. Check that the segment joining $P$ and $Q$ is perpendicular to the plane $\Pi$.

> **Why this exercise:** Combines projection, distance, and the normal direction in one problem.

---

## Solution

### Step 1. Construct the Line Through $P$ Along the Normal Vector

The closest point $Q$ on $\Pi$ to $P$ is the orthogonal projection of $P$ onto $\Pi$. From the plane equation $\Pi: x + 2y + 2z = 4$, read off the normal vector:

$$n = (1, 2, 2)$$

Write the parametric equation of the line $L$ passing through $P = (3, 0, 0)$ in the direction of $n = (1, 2, 2)$:

$$L: (x, y, z) = (3, 0, 0) + t(1, 2, 2), \qquad t \in \mathbb{R}$$

In component form:

$$x = 3 + t, \qquad y = 2t, \qquad z = 2t$$

---

### Step 2. Find the Closest Point $Q$

Substitute the parametric coordinates of $L$ into $\Pi: x + 2y + 2z = 4$:

$$(3 + t) + 2(2t) + 2(2t) = 4$$

Simplify and solve for $t$:

$$3 + t + 4t + 4t = 4 \implies 3 + 9t = 4 \implies 9t = 1 \implies t = \frac{1}{9}$$

Substitute $t = \dfrac{1}{9}$ back into the equation of $L$ to obtain $Q$:

$$Q = \left(3 + \frac{1}{9},\ 2\left(\frac{1}{9}\right),\ 2\left(\frac{1}{9}\right)\right) = \left(\frac{28}{9},\ \frac{2}{9},\ \frac{2}{9}\right)$$

*(Verify that $Q \in \Pi$: $\dfrac{28}{9} + 2\left(\dfrac{2}{9}\right) + 2\left(\dfrac{2}{9}\right) = \dfrac{28 + 4 + 4}{9} = \dfrac{36}{9} = 4$, satisfied.)*

---

### Step 3. Compute the Distance Between $P$ and $\Pi$

Compute the Euclidean distance $\|PQ\|$ between $P = (3, 0, 0)$ and $Q = \left(\dfrac{28}{9},\ \dfrac{2}{9},\ \dfrac{2}{9}\right)$:

$$\overrightarrow{PQ} = Q - P = \left(\frac{28}{9} - 3,\ \frac{2}{9} - 0,\ \frac{2}{9} - 0\right) = \left(\frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right)$$

$$d(P, \Pi) = \|\overrightarrow{PQ}\| = \sqrt{\left(\frac{1}{9}\right)^2 + \left(\frac{2}{9}\right)^2 + \left(\frac{2}{9}\right)^2} = \sqrt{\frac{1 + 4 + 4}{81}} = \sqrt{\frac{9}{81}} = \frac{3}{9} = \frac{1}{3}$$

*(Confirm with the point-to-plane distance formula: $d(P, \Pi) = \dfrac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \dfrac{|-1|}{\sqrt{9}} = \dfrac{1}{3}$, matching the result.)*

---

### Step 4. Check That the Segment $\overline{PQ}$ Is Perpendicular to $\Pi$

A segment $\overline{PQ}$ is perpendicular to $\Pi$ if and only if its direction vector $\overrightarrow{PQ}$ is parallel (a scalar multiple) to the normal vector $n = (1, 2, 2)$:

$$\overrightarrow{PQ} = \left(\frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right) = \frac{1}{9}(1, 2, 2) = \frac{1}{9} n$$

Since $\overrightarrow{PQ} = \dfrac{1}{9} n$, the vector $\overrightarrow{PQ}$ points directly along the normal vector $n$, confirming that the segment $\overline{PQ}$ is perpendicular to the plane $\Pi$.

---

### Final Answer

- **Closest point on $\Pi$:** $Q = \left(\dfrac{28}{9},\ \dfrac{2}{9},\ \dfrac{2}{9}\right)$
- **Distance from $P$ to $\Pi$:** $\dfrac{1}{3}$
- **Perpendicularity check:** $\overrightarrow{PQ} = \left(\dfrac{1}{9},\ \dfrac{2}{9},\ \dfrac{2}{9}\right) = \dfrac{1}{9} n$, which is a scalar multiple of the plane's normal vector $n = (1, 2, 2)$, so $\overline{PQ} \perp \Pi$.
