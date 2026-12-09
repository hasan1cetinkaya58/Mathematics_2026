## Exercise 10: Paraboloids

### Problem Statement

Compare

$$z = x^2 + y^2 \qquad \text{and} \qquad z = x^2 - y^2.$$

For each surface, describe the cross-sections $x = 0$, $y = 0$, and $z = c$, then make a qualitative sketch.

---

### 1. First Surface: Elliptic (Circular) Paraboloid — $z = x^2 + y^2$

Because both $x^2$ and $y^2$ appear with the **same positive sign**, this surface is an **elliptic paraboloid** (specifically a *circular paraboloid* due to rotational symmetry around the $z$-axis) opening upward from its vertex at the origin $(0, 0, 0)$.

#### Cross-Sections

1. **Plane $x = 0$ (the $yz$-plane):**
   $$z = y^2$$
   This is a **parabola** in the $yz$-plane with vertex at $(0, 0, 0)$, opening **upward** along the positive $z$-axis.

2. **Plane $y = 0$ (the $xz$-plane):**
   $$z = x^2$$
   This is also a **parabola** in the $xz$-plane with vertex at $(0, 0, 0)$, opening **upward** along the positive $z$-axis.

3. **Horizontal Planes $z = c$:**
   $$x^2 + y^2 = c$$
   * **For $c > 0$:** The slice is a **circle** of radius $r = \sqrt{c}$ centered at $(0, 0, c)$. As $c$ increases, the circles widen smoothly.
   * **For $c = 0$:** The slice degenerates into a **single point** at the vertex $(0, 0, 0)$.
   * **For $c < 0$:** There are **no real points** (empty set $\emptyset$), meaning the entire surface lies on or above the $xy$-plane ($z \ge 0$).

---

### 2. Second Surface: Hyperbolic Paraboloid — $z = x^2 - y^2$

Because $x^2$ and $y^2$ appear with **opposite signs**, this surface is a **hyperbolic paraboloid** (saddle surface) with a saddle point at the origin $(0, 0, 0)$.

#### Cross-Sections

1. **Plane $x = 0$ (the $yz$-plane):**
   $$z = -y^2$$
   This is a **parabola** in the $yz$-plane with vertex at $(0, 0, 0)$, opening **downward** along the negative $z$-axis.

2. **Plane $y = 0$ (the $xz$-plane):**
   $$z = x^2$$
   This is a **parabola** in the $xz$-plane with vertex at $(0, 0, 0)$, opening **upward** along the positive $z$-axis.

3. **Horizontal Planes $z = c$:**
   $$x^2 - y^2 = c$$
   * **For $c > 0$:** Dividing by $c$ gives $\frac{x^2}{c} - \frac{y^2}{c} = 1$, which is a **hyperbola** opening left and right along the **$x$-direction** (vertices at $(\pm\sqrt{c}, 0, c)$).
   * **For $c = 0$:** We get $x^2 - y^2 = 0 \implies (x - y)(x + y) = 0$, which is a pair of **intersecting straight lines** $y = x$ and $y = -x$ in the $xy$-plane meeting at $(0, 0, 0)$.
   * **For $c < 0$:** Writing $y^2 - x^2 = \vert{}c\vert{}$ gives $\frac{y^2}{\vert{}c\vert{}} - \frac{x^2}{\vert{}c\vert{}} = 1$, which is a **hyperbola** opening front and back along the **$y$-direction** (vertices at $(0, \pm\sqrt{\vert{}c\vert{}}, c)$).

---

### 3. Side-by-Side Comparison

| Feature | $z = x^2 + y^2$ (Circular Paraboloid) | $z = x^2 - y^2$ (Hyperbolic Paraboloid) |
| :--- | :--- | :--- |
| **Trace in $x = 0$** | Upward parabola ($z = y^2$) | Downward parabola ($z = -y^2$) |
| **Trace in $y = 0$** | Upward parabola ($z = x^2$) | Upward parabola ($z = x^2$) |
| **Slice $z = c > 0$** | Circle of radius $\sqrt{c}$ | Hyperbola opening along the $x$-axis |
| **Slice $z = 0$** | Single point $(0, 0, 0)$ | Two intersecting lines $y = \pm x$ |
| **Slice $z = c < 0$** | Empty ($\emptyset$) | Hyperbola opening along the $y$-axis |
| **Origin $(0,0,0)$** | Global minimum (bowl vertex) | Saddle point |

---

### 4. Qualitative Sketches

```text
  1. Circular Paraboloid: z = x^2 + y^2        2. Hyperbolic Paraboloid: z = x^2 - y^2
              (Bowl Shape)                                  (Saddle Shape)

                  z                                              z
                  |                                              |
             . - ~ ~ - .                                   \     |     /
          .-'           '-.                                 \    |    /   <-- z = x^2
         (   z = c > 0     )                                 \   |   /        (opens up)
          '-.           .-'                                   \  |  /
           \  ' - _ - '  /                                . - ~ ~ ~ - .
            \     |     /                               .'   .-"""-.   '.
             \    |    /                               /    /   |   \    \
              \   |   /                                    |    O    |     <-- Saddle at (0,0,0)
               \  |  /                                     |  (y=±x) |
                \ | /                                           |
        --------- O --------- y                       ----------+---------- y
                 /|\                                           /|\
                x |                                           x |
            Vertex (0,0,0)                                 z = -y^2 (opens down)
