## Exercise 11: Two Similar Surfaces

### Problem Statement

Compare

$$x^2 + y^2 - z^2 = 1 \qquad \text{and} \qquad x^2 + y^2 - z^2 = -1.$$

For several values $z = c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

---

### 1. Cross-Section Analysis at $z = c$

#### Surface A: $x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet)

Substitute $z = c$ into the equation and move $c^2$ to the right-hand side:

$$x^2 + y^2 = 1 + c^2$$

Since $c^2 \ge 0$ for every real number $c$, the right-hand side satisfies $1 + c^2 \ge 1 > 0$ at all heights. Thus, **a circular cross-section exists for every $c \in \mathbb{R}$** with radius:

$$r(c) = \sqrt{1 + c^2}$$

| Plane $z = c$ | Equation $x^2 + y^2 = 1 + c^2$ | Exists? | Radius $r(c)$ |
| :--- | :--- | :---: | :--- |
| $z = 0$ | $x^2 + y^2 = 1$ | Yes | $r = 1$ (minimum "waist") |
| $z = \pm 1$ | $x^2 + y^2 = 2$ | Yes | $r = \sqrt{2} \approx 1.41$ |
| $z = \pm 2$ | $x^2 + y^2 = 5$ | Yes | $r = \sqrt{5} \approx 2.24$ |
| $z = \pm 3$ | $x^2 + y^2 = 10$ | Yes | $r = \sqrt{10} \approx 3.16$ |

---

#### Surface B: $x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets)

Substitute $z = c$ into the equation and rearrange:

$$x^2 + y^2 = c^2 - 1$$

Because $x^2 + y^2 \ge 0$ for real coordinates, **a real cross-section exists only when $c^2 - 1 \ge 0$ (i.e., $\vert{}c\vert{} \ge 1$)**. When $\vert{}c\vert{} \ge 1$, the slice is a circle of radius:

$$r(c) = \sqrt{c^2 - 1}$$

| Plane $z = c$ | Equation $x^2 + y^2 = c^2 - 1$ | Exists? | Radius / Shape |
| :--- | :--- | :---: | :--- |
| $z = 0$ | $x^2 + y^2 = -1$ | **No** ($\emptyset$) | No real points |
| $z = \pm \frac{1}{2}$ | $x^2 + y^2 = -\frac{3}{4}$ | **No** ($\emptyset$) | No real points |
| $z = \pm 1$ | $x^2 + y^2 = 0$ | Yes | $r = 0$ — single vertex points $(0, 0, \pm 1)$ |
| $z = \pm 2$ | $x^2 + y^2 = 3$ | Yes | $r = \sqrt{3} \approx 1.73$ |
| $z = \pm 3$ | $x^2 + y^2 = 8$ | Yes | $r = \sqrt{8} = 2\sqrt{2} \approx 2.83$ |

---

### 2. Qualitative Comparison

1. **Connectivity (One Piece vs. Two Pieces):**
   * **$x^2 + y^2 - z^2 = 1$** forms a **single connected surface** (a *hyperboloid of one sheet*). Every horizontal plane $z = c$ cuts the surface in a circle; it never pinches off, reaching a narrowest circular throat of radius $1$ in the $xy$-plane ($z = 0$) before flaring outward indefinitely in both the $+z$ and $-z$ directions.
   * **$x^2 + y^2 - z^2 = -1$** splits into **two separate, disconnected bowl-shaped sheets** (a *hyperboloid of two sheets*). There is an empty gap across the open strip $-1 < z < 1$ where no points of the surface exist. One sheet starts at its lowest vertex $(0, 0, 1)$ and opens upward ($z \ge 1$), while the symmetric second sheet starts at $(0, 0, -1)$ and opens downward ($z \le -1$).

2. **Asymptotic Behavior:**
   For large $\vert{}c\vert{}$, both radii $\sqrt{c^2 + 1}$ and $\sqrt{c^2 - 1}$ approach $\vert{}c\vert{}$. Therefore, far from the origin, both surfaces approach the exact same circular cone $x^2 + y^2 = z^2$—one from the outside ($r > \vert{}z\vert{}$) and the other from the inside ($r < \vert{}z\vert{}$).

---

### 3. Qualitative Sketches

```text
  1. Hyperboloid of One Sheet                 2. Hyperboloid of Two Sheets
       x^2 + y^2 - z^2 = 1                        x^2 + y^2 - z^2 = -1
       (Single connected tube)                    (Two disconnected sheets)

                  z                                          z
                  |                                          |
            . - ~ ~ ~ - .                              . - ~ ~ ~ - .
          .'             '.                          .'             '.
          \               /                          \               /
           \             /                            \             /
            \           /                              ' . _ O _ . '  <-- Vertex (0,0,1)
             |  (r = 1) |  <-- Waist at z = 0
      -------+---- O ----+------- y              ------------O------------ y  (Empty gap
             |           |                                  /                  -1 < z < 1)
            /             \                                /
           /               \                           . ' ~ O ~ ' .  <-- Vertex (0,0,-1)
          /                 \                        /               \
          '.               .'                        /               \
            ' - _ _ _ _ - '                          '.             .'
                 /                                     ' - _ _ _ - '
                x
