# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

**Given:**

A line $L$ and a plane $\Pi$ in $\mathbb{R}^3$ defined in vector form:

$$L: x(t) = p + tv \quad (t \in \mathbb{R}, \ v \neq 0), \qquad \Pi: n \cdot x = d \quad (n \neq 0)$$

**Required:**

1. State the exact algebraic and geometric conditions distinguishing the three possible relative positions:
   - **Case 1:** One unique intersection point.
   - **Case 2:** Strictly parallel (no common points).
   - **Case 3:** The line is contained entirely in the plane.
2. Illustrate each case with a simple numerical example.

> **Why this exercise:** Requires formulating a general mathematical criterion instead of carrying out one isolated calculation.

---

## Solution

### Step 1. Derive the Governing Linear Equation

A point $x(t) = p + tv$ on the line $L$ lies in the plane $\Pi$ if and only if it satisfies $n \cdot x(t) = d$:

$$n \cdot (p + tv) = d$$

Using the linearity of the dot product:

$$n \cdot p + t(n \cdot v) = d \implies (n \cdot v)t = d - n \cdot p$$

This is a single linear equation of the form $At = B$ in one scalar unknown $t \in \mathbb{R}$, where $A = n \cdot v$ and $B = d - n \cdot p$. The number of solutions for $t$ completely classifies the intersection $L \cap \Pi$.

---

### Step 2. General Classification Criteria

| Case | Relative Position | Condition on Direction ($n \cdot v$) | Condition on Base Point ($n \cdot p$) | Solution for $t$ |
|---|---|---|---|---|
| **1** | **One intersection point** | $n \cdot v \neq 0$ | Any ($n \cdot p \in \mathbb{R}$) | Unique: $t = \dfrac{d - n \cdot p}{n \cdot v}$ |
| **2** | **Strictly parallel** ($L \cap \Pi = \emptyset$) | $n \cdot v = 0$ | $n \cdot p \neq d$ ($p \notin \Pi$) | No solution ($0 \cdot t = \text{nonzero}$) |
| **3** | **Line contained in plane** ($L \subset \Pi$) | $n \cdot v = 0$ | $n \cdot p = d$ ($p \in \Pi$) | Infinitely many ($0 \cdot t = 0$, all $t \in \mathbb{R}$) |

#### Geometric Interpretation of Each Case

1. **Case 1 — Unique Intersection ($n \cdot v \neq 0$):**
   The direction vector $v$ is not orthogonal to the normal vector $n$, meaning $L$ approaches $\Pi$ at a nonzero angle and pierces the plane at a single point:

   $$x^* = p + \left(\frac{d - n \cdot p}{n \cdot v}\right)v$$

2. **Case 2 — Strictly Parallel ($n \cdot v = 0$ and $n \cdot p \neq d$):**
   Since $n \cdot v = 0$, the direction $v$ is orthogonal to $n$ (parallel to $\Pi$), so moving along $L$ never changes the signed distance to $\Pi$. Because the base point $p$ does not satisfy $n \cdot p = d$, the entire line remains at a constant nonzero distance $\dfrac{|d - n \cdot p|}{\|n\|} > 0$ from $\Pi$.

3. **Case 3 — Contained in the Plane ($n \cdot v = 0$ and $n \cdot p = d$):**
   The direction $v$ is parallel to $\Pi$ ($n \cdot v = 0$) and the starting point $p$ already lies in $\Pi$ ($n \cdot p = d$). Hence every point $p + tv$ remains inside $\Pi$ for all $t \in \mathbb{R}$.

---

### Step 3. Numerical Examples for Each Case

Use the fixed plane $\Pi: x + y + z = 3$, where $n = (1, 1, 1)$ and $d = 3$.

#### Example for Case 1 (One Intersection Point)

Let $L_1: x(t) = (0, 0, 0) + t(1, 1, 1)$, so $p = (0, 0, 0)$ and $v = (1, 1, 1)$.

- **Check conditions:**

  $$n \cdot v = (1, 1, 1) \cdot (1, 1, 1) = 3 \neq 0$$

- **Intersection point:**

  $$t = \frac{3 - (1, 1, 1) \cdot (0, 0, 0)}{3} = \frac{3 - 0}{3} = 1 \implies x^* = (0, 0, 0) + 1(1, 1, 1) = (1, 1, 1)$$

  The line $L_1$ intersects $\Pi$ at the single point $(1, 1, 1)$.

#### Example for Case 2 (Strictly Parallel, No Common Points)

Let $L_2: x(t) = (0, 0, 0) + t(1, -1, 0)$, so $p = (0, 0, 0)$ and $v = (1, -1, 0)$.

- **Check conditions:**

  $$n \cdot v = (1, 1, 1) \cdot (1, -1, 0) = 1 - 1 + 0 = 0$$

  $$n \cdot p = (1, 1, 1) \cdot (0, 0, 0) = 0 \neq 3$$

- **Result:** Substituting into $\Pi$ gives $(t) + (-t) + 0 = 3 \implies 0 = 3$ (contradiction). Thus $L_2$ is strictly parallel to $\Pi$ with $L_2 \cap \Pi = \emptyset$.

#### Example for Case 3 (Line Contained in the Plane)

Let $L_3: x(t) = (1, 1, 1) + t(1, -1, 0)$, so $p = (1, 1, 1)$ and $v = (1, -1, 0)$.

- **Check conditions:**

  $$n \cdot v = (1, 1, 1) \cdot (1, -1, 0) = 1 - 1 + 0 = 0$$

  $$n \cdot p = (1, 1, 1) \cdot (1, 1, 1) = 3 = d$$

- **Result:** Substituting into $\Pi$ gives $(1 + t) + (1 - t) + 1 = 3 \implies 3 = 3$ for every $t \in \mathbb{R}$. Thus $L_3 \subset \Pi$.

---

### Final Answer

- **Unique intersection:** $n \cdot v \neq 0$, yielding the single intersection point $x^* = p + \dfrac{d - n \cdot p}{n \cdot v} v$.
- **Strictly parallel (disjoint):** $n \cdot v = 0$ and $n \cdot p \neq d$.
- **Contained in the plane:** $n \cdot v = 0$ and $n \cdot p = d$.
