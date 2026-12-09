## Exercise 15: Recognition and Sketch Without a Given Name

### Problem Statement

Consider the two equations:

$$4x^2 + 9y^2 - 8x + 36y + 4 = 0, \qquad 4x^2 + y^2 = z^2.$$

1. For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.
2. For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z = c$ and the cross-sections by the planes $x = 0$ and $y = 0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

---

### Part 1: First Equation — $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

#### Step 1: Group Terms and Factor Out Leading Coefficients

Group the $x$-terms and $y$-terms together, and move the constant term $+4$ to the right-hand side:

$$(4x^2 - 8x) + (9y^2 + 36y) = -4$$

Factor out $4$ from the $x$-group and $9$ from the $y$-group:

$$4(x^2 - 2x) + 9(y^2 + 4y) = -4$$

#### Step 2: Complete the Square

Complete the square inside each set of parentheses:
* For $x^2 - 2x$: add $\left(\frac{-2}{2}\right)^2 = (-1)^2 = 1$ inside the parentheses, which adds $4 \cdot 1 = 4$ to the left-hand side.
* For $y^2 + 4y$: add $\left(\frac{4}{2}\right)^2 = 2^2 = 4$ inside the parentheses, which adds $9 \cdot 4 = 36$ to the left-hand side.

Balance the equation by adding $4$ and $36$ to the right-hand side:

$$4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) = -4 + 4 + 36$$

Write the expressions in parentheses as squared binomials:

$$4(x - 1)^2 + 9(y + 2)^2 = 36$$

#### Step 3: Reduce to Canonical Form

Divide both sides of the equation by $36$ so that the right-hand side equals $1$:

$$\frac{4(x - 1)^2}{36} + \frac{9(y + 2)^2}{36} = \frac{36}{36}$$

Simplify the fractions to obtain the canonical form:

$$\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1$$

#### Step 4: Curve Recognition and Key Features

Because both squared terms are added with positive, unequal denominators, the curve is a **shifted ellipse**. Comparing with $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:

* **Center:**
  $$C = (h, k) = (1, -2)$$
* **Semiaxis Lengths:**
  $$a^2 = 9 \implies a = 3 \quad (\text{major semiaxis, horizontal})$$
  $$b^2 = 4 \implies b = 2 \quad (\text{minor semiaxis, vertical})$$
* **Vertices (endpoints of the major axis, $h \pm a$):**
  $$V_1 = (1 - 3, -2) = (-2, -2), \qquad V_2 = (1 + 3, -2) = (4, -2)$$
* **Co-vertices (endpoints of the minor axis, $k \pm b$):**
  $$B_1 = (1, -2 - 2) = (1, -4), \qquad B_2 = (1, -2 + 2) = (1, 0)$$
* **Linear Eccentricity ($c$) and Foci:**
  $$c = \sqrt{a^2 - b^2} = \sqrt{9 - 4} = \sqrt{5} \approx 2.24$$
  $$F_1 = (1 - \sqrt{5}, -2), \qquad F_2 = (1 + \sqrt{5}, -2)$$
* **Eccentricity ($e$):**
  $$e = \frac{c}{a} = \frac{\sqrt{5}}{3} \approx 0.75$$

#### Step 5: Sketch of the Shifted Ellipse

```text
                      y
                      |
       ---------------+---B2(1,0)----------+-------> x
      -2              0   1                4
                      |
      V1(-2,-2) . - ~ ~ ~ ~ ~ - .  V2(4,-2)
            .-'       |           '-.
      -----+----F1----+---C(1,-2)----+--F2---------
            '-.       |           .-'
                ' - _ _ _ _ _ - '
                      | B1(1,-4)
                      |
