# Exercise 5. Hyperbola and Asymptotes

## Question

**Given:**

The canonical equation of a hyperbola in $\mathbb{R}^2$:

$$\frac{x^2}{16} - \frac{y^2}{9} = 1$$

**Required:**

1. Find the intercepts with the $x$-axis.
2. Find the equations of the asymptotes.
3. Make a sketch of the hyperbola together with its asymptotes.
4. Explain why the asymptotes describe the behavior of the curve far from the center.

> **Why this exercise:** Shows the role of asymptotes in understanding the global shape of a hyperbola.

---

## Solution

### Step 1. Find the Intercepts with the $x$-Axis

Set $y = 0$ in the given equation:

$$\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies \frac{x^2}{16} = 1 \implies x^2 = 16$$

Taking square roots gives:

$$x = \pm \sqrt{16} = \pm 4$$

Thus, the $x$-intercepts (vertices) are:

$$(-4, 0) \quad \text{and} \quad (4, 0)$$

*(Setting $x = 0$ gives $-\dfrac{y^2}{9} = 1 \implies y^2 = -9$, which has no real solutions, so there are no $y$-intercepts.)*

---

### Step 2. Find the Asymptotes

Compare $\dfrac{x^2}{16} - \dfrac{y^2}{9} = 1$ with the standard horizontal hyperbola form $\dfrac{x^2}{a^2} - \dfrac{y^2}{b^2} = 1$, where:

$$a^2 = 16 \implies a = 4, \qquad b^2 = 9 \implies b = 3$$

Setting the right-hand side to $0$ (or taking $y = \pm \dfrac{b}{a}x$) gives the asymptotes:

$$\frac{x^2}{16} - \frac{y^2}{9} = 0 \implies \frac{y^2}{9} = \frac{x^2}{16} \implies y = \pm \frac{3}{4}x$$

So the two asymptotes are:

$$y = \frac{3}{4}x \quad \text{and} \quad y = -\frac{3}{4}x$$

---

### Step 3. Sketch of the Hyperbola and Its Asymptotes

```text
           \            y            /
            \           ^           /
             \   (-4,0)|(4,0)    /
    ----------\---(  )---(  )---/--------> x
              /         |         \
             /          |          \
            /           |           \
           /            |            \
   y = -3/4 x                       y = +3/4 x
