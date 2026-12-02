# Exercise 12. Intersection Line of Two Planes

## Question

**Given:**

Two planes in $\mathbb{R}^3$:

$$\Pi_1: x + y + z = 3, \qquad \Pi_2: x - y + z = 1$$

**Required:**

1. Find a parametric equation of the intersection line $L = \Pi_1 \cap \Pi_2$.
2. Find its direction vector in two ways:
   - **Method 1:** Directly from solving the system of equations.
   - **Method 2:** From the cross product of the normal vectors of the two planes.
3. Compare the results obtained from both methods.

> **Why this exercise:** Shows the equivalence of the algebraic and geometric approaches to constructing an intersection line.

---

## Solution

### Step 1. Solve the System of Equations (Algebraic Approach)

Solve the linear system formed by $\Pi_1$ and $\Pi_2$:

$$\begin{cases} x + y + z = 3 \\ x - y + z = 1 \end{cases}$$

Subtract the second equation from the first:

$$(x + y + z) - (x - y + z) = 3 - 1 \implies 2y = 2 \implies y = 1$$

Substitute $y = 1$ into the first equation:

$$x + 1 + z = 3 \implies x + z = 2 \implies x = 2 - z$$

Introduce the free parameter $z = t \in \mathbb{R}$. Then:

$$x = 2 - t, \qquad y = 1, \qquad z = t$$

Writing this in vector parametric form gives the intersection line $L$:

$$L: (x, y, z) = (2, 1, 0) + t(-1, 0, 1), \qquad t \in \mathbb{R}$$

*(Verification: For any $t \in \mathbb{R}$, $(2 - t) + 1 + t = 3$ and $(2 - t) - 1 + t = 1$, so every point of $L$ lies on both $\Pi_1$ and $\Pi_2$.)*

---

### Step 2. Direction Vector from Both Methods

#### Method 1 — From the Parametric Solution of the System

Reading off the coefficient vector of the parameter $t$ from $(x, y, z) = (2, 1, 0) + t(-1, 0, 1)$ gives:

$$d_1 = (-1, 0, 1)$$

#### Method 2 — From the Cross Product of the Normal Vectors

Read off the normal vectors of $\Pi_1$ and $\Pi_2$:

$$n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 1)$$

Because the intersection line $L$ lies in both $\Pi_1$ and $\Pi_2$, its direction must be orthogonal to both $n_1$ and $n_2$, which is given by their cross product:

$$d_2 = n_1 \times n_2 = (1, 1, 1) \times (1, -1, 1) = \bigl(1(1) - 1(-1),\ 1(1) - 1(1),\ 1(-1) - 1(1)\bigr) = (2, 0, -2)$$

---

### Step 3. Compare the Two Direction Vectors

Compare $d_1 = (-1, 0, 1)$ and $d_2 = (2, 0, -2)$:

$$d_2 = (2, 0, -2) = -2(-1, 0, 1) = -2 d_1$$

The two vectors are non-zero scalar multiples of one another ($d_2 = -2 d_1$), meaning they are **collinear** and define the exact same line direction in $\mathbb{R}^3$ (with opposite orientation and twice the length). This confirms the equivalence of the algebraic elimination method and the geometric normal-vector cross product method.

---

### Final Answer

- **Parametric equation of the intersection line:** $(x, y, z) = (2, 1, 0) + t(-1, 0, 1)$ ($t \in \mathbb{R}$)
- **Direction vector (from system):** $d_1 = (-1, 0, 1)$
- **Direction vector (from cross product $n_1 \times n_2$):** $d_2 = (2, 0, -2)$
- **Comparison:** $d_2 = -2 d_1$; both vectors are scalar multiples and therefore represent the same geometric direction along the line of intersection.
