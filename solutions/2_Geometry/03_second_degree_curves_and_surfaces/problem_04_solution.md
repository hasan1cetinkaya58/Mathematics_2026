# Exercise 4. Parabola

## Question

**Given:**

The canonical equation of a parabola in $\mathbb{R}^2$:

$$y^2 = 12x$$

**Required:**

1. Identify the vertex, axis of symmetry, and opening direction.
2. Find the points on the parabola corresponding to $x = 3$.
3. Use these points (together with the vertex) to make a sketch.

> **Why this exercise:** Teaches how to move from the equation of a parabola to its basic geometry.

---

## Solution

### Step 1. Identify the Vertex, Axis of Symmetry, and Opening Direction

Compare $y^2 = 12x$ with the standard canonical form of a horizontal parabola with vertex at the origin:

$$y^2 = 4px$$

Matching the coefficient of $x$ gives:

$$4p = 12 \implies p = 3 > 0$$

From this:

- **Vertex:** $(0, 0)$ (since $y = 0$ when $x = 0$, and $x \ge 0$ for all real $y$).
- **Axis of symmetry:** The $x$-axis, given by the equation $y = 0$ (because replacing $y$ with $-y$ leaves $(-y)^2 = y^2 = 12x$ unchanged).
- **Opening direction:** **Opens to the right** (along the positive $x$-axis), because $y^2 \ge 0$ forces $12x \ge 0 \implies x \ge 0$, and $p = 3 > 0$.

*(Optional focal details: Focus at $F(p, 0) = (3, 0)$ and directrix along $x = -p \implies x = -3$.)*

---

### Step 2. Find Points on the Parabola for $x = 3$

Substitute $x = 3$ into the equation $y^2 = 12x$:

$$y^2 = 12(3) = 36$$

Take the square root of both sides:

$$y = \pm \sqrt{36} = \pm 6$$

Thus, the points on the parabola at $x = 3$ are:

$$P_1 = (3, 6) \quad \text{and} \quad P_2 = (3, -6)$$

---

### Step 3. Sketch of the Parabola

```text
         y
         ^         /  (3, 6)
         |        /
         |       /
         |      /
  -------+-----/---------> x
         | (0,0)  (3, 0)
         |      \
         |       \
         |        \
         |         \  (3, -6)
