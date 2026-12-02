# Exercise 6. Angle Between Planes

## Question

**Given:**

Two planes in $\mathbb{R}^3$:

$$\Pi_1: x + y + z = 1, \qquad \Pi_2: x - y = 2$$

**Required:**

1. Use the normal vectors to decide whether the planes are parallel.
2. If they are not parallel, compute the acute angle between them.
3. Explain why the normal vectors alone are enough for this calculation.

> **Why this exercise:** Focuses attention on one mechanism—using normals to analyze position and angle—without also introducing the construction of the intersection line.

---

## Solution

### Step 1. Check Whether the Planes Are Parallel Using Normal Vectors

From the general plane equations $Ax + By + Cz = D$, read off the normal vectors of $\Pi_1$ and $\Pi_2$:

$$n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 0)$$

Two planes are parallel if and only if their normal vectors are scalar multiples of each other ($n_1 = k n_2$ for some $k \in \mathbb{R}$). Comparing the third components gives $1 = k \cdot 0 = 0$, which is impossible.

Thus, $n_1$ and $n_2$ are not proportional, meaning **the planes $\Pi_1$ and $\Pi_2$ are not parallel** (they intersect along a line).

---

### Step 2. Compute the Angle Between the Planes

The acute angle $\theta \in [0^\circ, 90^\circ]$ between two intersecting planes equals the acute angle between their normal vectors:

$$\cos\theta = \frac{|n_1 \cdot n_2|}{\|n_1\|\|n_2\|}$$

First, compute the dot product $n_1 \cdot n_2$:

$$n_1 \cdot n_2 = 1 \cdot 1 + 1 \cdot (-1) + 1 \cdot 0 = 1 - 1 + 0 = 0$$

Next, compute the norms of the normal vectors:

$$\|n_1\| = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}, \qquad \|n_2\| = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2}$$

Substitute into the cosine formula:

$$\cos\theta = \frac{|0|}{\sqrt{3} \cdot \sqrt{2}} = 0$$

Taking the inverse cosine:

$$\theta = \arccos(0) = 90^\circ \quad \left(\text{or } \frac{\pi}{2}\text{ rad}\right)$$

Because $n_1 \cdot n_2 = 0$, the two planes are **perpendicular (orthogonal)**.

---

### Step 3. Why Normal Vectors Alone Are Enough

In $\mathbb{R}^3$, a normal vector is perpendicular to every direction lying within its plane. When one plane rotates by an angle $\theta$ relative to another plane, its perpendicular direction (the normal vector) rotates by the exact same angle $\theta$ in the plane perpendicular to their line of intersection.

Therefore, the dihedral angle between two planes is always equal to the angle between their normal vectors (up to taking the acute supplement via $|n_1 \cdot n_2|$), eliminating any need to find the line of intersection or pick points on the planes.

---

### Final Answer

- **Normal vectors:** $n_1 = (1, 1, 1)$ and $n_2 = (1, -1, 0)$
- **Parallelism:** Not parallel, since $n_1$ and $n_2$ are not scalar multiples.
- **Angle between $\Pi_1$ and $\Pi_2$:** $\theta = 90^\circ$ ($\frac{\pi}{2}\text{ rad}$); the planes are perpendicular.
- **Justification:** Rotating a plane rotates its normal by the same angle, so the angle between the planes is completely determined by the angle between their normals.
