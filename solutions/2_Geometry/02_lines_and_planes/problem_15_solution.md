# Exercise 14. Contrast: Intersection and Parallelism

## Question

**Given:**

A starting point $P = (0, 0, 1)$, two direction vectors:

$$v_1 = (2, 1, -1), \qquad v_2 = (2, 1, 0)$$

and the plane $\Pi: z = 0$ in $\mathbb{R}^3$.

**Required:**

1. Write the parametric equations of the two lines $L_1$ and $L_2$ passing through $P$ with direction vectors $v_1$ and $v_2$, respectively.
2. Analyze the position of each line relative to the plane $z = 0$.
3. For the line that intersects the plane, find the intersection point.
4. For the other line, explain how to recognize parallelism without solving an equation.

> **Why this exercise:** Compares two very similar data sets that lead to different outcomes and forces recognition of the geometric condition before calculation.

---

## Solution

### Step 1. Write the Parametric Equations and Normal Vector

From the base point $P = (0, 0, 1)$ and the direction vectors $v_1 = (2, 1, -1)$ and $v_2 = (2, 1, 0)$:

$$L_1: (x, y, z) = (0, 0, 1) + t(2, 1, -1) = (2t,\ t,\ 1 - t), \qquad t \in \mathbb{R}$$

$$L_2: (x, y, z) = (0, 0, 1) + s(2, 1, 0) = (2s,\ s,\ 1), \qquad s \in \mathbb{R}$$

The plane $\Pi: z = 0$ (the $xy$-plane) can be written as $0x + 0y + 1z = 0$, so its unit normal vector is:

$$n = (0, 0, 1)$$

---

### Step 2. Analyze Line $L_1$ and Find Its Intersection Point

Compute the dot product of the direction vector $v_1$ with the plane's normal vector $n$:

$$v_1 \cdot n = (2, 1, -1) \cdot (0, 0, 1) = 2(0) + 1(0) + (-1)(1) = -1 \neq 0$$

Since $v_1 \cdot n \neq 0$, $L_1$ is not parallel to $\Pi$ and therefore **intersects $\Pi$ at a unique point**.

Substitute the $z$-coordinate of $L_1$ ($z = 1 - t$) into the plane equation $z = 0$:

$$1 - t = 0 \implies t = 1$$

Substitute $t = 1$ back into the parametric equation of $L_1$:

$$(x, y, z) = (2(1),\ 1,\ 1 - 1) = (2, 1, 0)$$

*(Check: The point $(2, 1, 0)$ has $z = 0$, so it lies on $\Pi$.)*

---

### Step 3. Analyze Line $L_2$ and Recognize Parallelism Without Solving an Equation

For line $L_2$, we can recognize immediately—without setting up or solving any parameter equation—that $L_2$ is **strictly parallel** to the plane $z = 0$ by inspecting the geometry directly:

1. **Zero $z$-component in the direction vector (orthogonality to the normal):** The third component of $v_2 = (2, 1, 0)$ is $0$, so $v_2 \cdot n = (2, 1, 0) \cdot (0, 0, 1) = 0$. Moving along $v_2$ never changes the height $z$ above the $xy$-plane.
2. **Base point lies outside the plane:** The starting point $P = (0, 0, 1)$ is at constant height $z = 1 \neq 0$.

Because every point on $L_2$ starts at height $z = 1$ and moves purely horizontally ($\Delta z = 0$), $L_2$ remains at constant height $z = 1$ forever and can never meet the plane $z = 0$.

---

### Step 4. Side-by-Side Comparison

| Line | Direction Vector $v$ | $v \cdot n$ | Base Point $P$ | Relative Position to $z = 0$ | Intersection Point |
|---|---|---|---|---|---|
| $L_1$ | $v_1 = (2, 1, -1)$ | $-1 \neq 0$ | $(0, 0, 1)$ | Intersects plane transversally | $(2, 1, 0)$ |
| $L_2$ | $v_2 = (2, 1, 0)$ | $0$ | $(0, 0, 1) \notin \Pi$ | Strictly parallel to plane | None |

---

### Final Answer

- **Line $L_1$:** Intersects the plane $z = 0$ at the single point $(2, 1, 0)$ (for $t = 1$).
- **Line $L_2$:** Strictly parallel to the plane $z = 0$ (no intersection).
- **Direct geometric recognition:** Because $v_2 = (2, 1, 0)$ has zero $z$-component ($v_2 \cdot n = 0$), the line moves strictly parallel to the plane $z = 0$, and since its base point $P = (0, 0, 1)$ has $z = 1 \neq 0$, it never intersects the plane.
