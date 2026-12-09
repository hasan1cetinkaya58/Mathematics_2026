## Exercise 12: Recognizing a Surface from Cross-Sections

### Problem Statement

A certain surface has the following properties:
1. The cross-section $z = 0$ is a point.
2. For $z > 0$, the cross-sections $z = \text{const}$ are circles with increasing radius.
3. Vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

---

### Proposed Equation

The simplest equation describing a surface with these properties is the **circular paraboloid**:

$$z = x^2 + y^2$$

*(More generally, any surface of the form $z = a(x^2 + y^2)$ with $a > 0$ satisfies all three conditions.)*

---

### Step-by-Step Justification

#### 1. Cross-Section at $z = 0$ is a Point
Setting $z = 0$ in the proposed equation gives:

$$x^2 + y^2 = 0$$

Since $x^2 \ge 0$ and $y^2 \ge 0$ for all real coordinates $(x, y) \in \mathbb{R}^2$, their sum equals $0$ if and only if $x = 0$ and $y = 0$. Therefore, the intersection with the plane $z = 0$ is the single vertex point:

$$(x, y, z) = (0, 0, 0)$$

---

#### 2. Horizontal Cross-Sections $z = c$ ($c > 0$) are Circles with Increasing Radius
Intersecting the surface with any horizontal plane $z = c$ where $c > 0$ yields:

$$x^2 + y^2 = c$$

This is the standard equation of a **circle** in the plane $z = c$ centered on the $Oz$ axis at $(0, 0, c)$, with radius:

$$r(c) = \sqrt{c}$$

Because $r(c) = \sqrt{c}$ is a strictly increasing function for $c > 0$, the circular cross-sections widen continuously as $z$ increases. (For $c < 0$, $x^2 + y^2 = c$ has no real solutions, so the surface lies entirely in the upper half-space $z \ge 0$.)

---

#### 3. Vertical Cross-Sections Through the $Oz$ Axis are Parabolas
Every vertical plane containing the $Oz$ axis can be parameterized by a direction angle $\theta \in [0, 2\pi)$ in the $xy$-plane:

$$x = t \cos\theta, \qquad y = t \sin\theta \qquad (t \in \mathbb{R})$$

where $t$ represents the signed horizontal distance from the $Oz$ axis along that plane. Substituting these expressions into $z = x^2 + y^2$ gives:

$$z = (t \cos\theta)^2 + (t \sin\theta)^2 = t^2(\cos^2\theta + \sin^2\theta) = t^2$$

For every angle $\theta$ (including the coordinate planes $y = 0 \implies z = x^2$ and $x = 0 \implies z = y^2$), the cross-section is the **upward-opening parabola** $z = t^2$ with vertex at $(0, 0, 0)$, confirming that all three geometric requirements are satisfied.
