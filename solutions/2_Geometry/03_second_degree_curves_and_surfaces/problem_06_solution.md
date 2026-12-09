## Exercise 6: Shifted Ellipse

### Problem Statement

Reduce the equation

$$4x^2 + 9y^2 - 16x + 18y - 11 = 0$$

to canonical form. Give the center and semiaxis lengths, and check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form obtained.

---

### Step 1: Group Terms and Factor Out Leading Coefficients

Group the $x$-terms and $y$-terms together, and move the constant term to the right-hand side:

$$(4x^2 - 16x) + (9y^2 + 18y) = 11$$

Factor out the coefficients of $x^2$ and $y^2$ from each group:

$$4(x^2 - 4x) + 9(y^2 + 2y) = 11$$

---

### Step 2: Complete the Square

Complete the square inside each set of parentheses:
* For $x^2 - 4x$, add $\left(\frac{-4}{2}\right)^2 = 4$ inside the parentheses. Since it is multiplied by $4$, this adds $4 \cdot 4 = 16$ to the left-hand side.
* For $y^2 + 2y$, add $\left(\frac{2}{2}\right)^2 = 1$ inside the parentheses. Since it is multiplied by $9$, this adds $9 \cdot 1 = 9$ to the left-hand side.

Add $16$ and $9$ to the right-hand side to keep the equation balanced:

$$4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9$$

Simplify both sides and write the expressions in parentheses as squared binomials:

$$4(x - 2)^2 + 9(y + 1)^2 = 36$$

---

### Step 3: Reduce to Canonical Form

Divide the entire equation by $36$ so that the right-hand side becomes $1$:

$$\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = \frac{36}{36}$$

Simplify the fractions to obtain the canonical form of the shifted ellipse:

$$\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$$

---

### Step 4: Center and Semiaxis Lengths

Compare the canonical form with the standard shifted ellipse equation:

$$\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$$

From the denominators and shifts, we identify the center and semiaxis lengths:

$$\text{Center: } (h, k) = (2, -1)$$

$$a^2 = 9 \implies a = 3 \quad (\text{horizontal semiaxis length})$$

$$b^2 = 4 \implies b = 2 \quad (\text{vertical semiaxis length})$$

---

### Step 5: Verification at the Center

Let $f(x, y)$ denote the left-hand side of the original equation:

$$f(x, y) = 4x^2 + 9y^2 - 16x + 18y - 11$$

Substitute the center coordinates $(x, y) = (2, -1)$ into $f(x, y)$:

$$f(2, -1) = 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11$$

$$f(2, -1) = 16 + 9 - 32 - 18 - 11$$

$$f(2, -1) = -36$$

**Consistency Check:**
Rewriting the original left-hand side using the completed-square form from Step 2 gives:

$$f(x, y) = 4(x - 2)^2 + 9(y + 1)^2 - 36$$

Evaluating at the center $(2, -1)$ makes both squared terms zero, leaving $f(2, -1) = -36$. Dividing the relation $f(x, y) + 36 = 36$ by $36$ yields the canonical form:

$$\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = 1$$
