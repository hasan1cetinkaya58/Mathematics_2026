## Exercise 9: One-Sided Limits and an Asymptote

### Problem Statement

Analyze the left-hand and right-hand limits of

$$f(x) = \frac{1}{x - 2}$$

as $x \to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

---

### Step 1: Analyze the Left-Hand Limit ($x \to 2^-$)

When $x$ approaches $2$ from the **left** ($x \to 2^-$), $x$ takes values strictly less than $2$ ($x < 2$). Consequently:
* The denominator $x - 2$ is **negative** ($x - 2 < 0$).
* As $x$ gets arbitrarily close to $2$, the magnitude $\vert{}x - 2\vert{}$ approaches $0$ ($x - 2 \to 0^-$).
* Dividing the positive constant $1$ by a tiny negative number produces a negative number of arbitrarily large magnitude:

$$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty$$

*(For example: at $x = 1.9$, $f(1.9) = -10$; at $x = 1.999$, $f(1.999) = -1000$.)*

---

### Step 2: Analyze the Right-Hand Limit ($x \to 2^+$)

When $x$ approaches $2$ from the **right** ($x \to 2^+$), $x$ takes values strictly greater than $2$ ($x > 2$). Consequently:
* The denominator $x - 2$ is **positive** ($x - 2 > 0$).
* As $x$ gets arbitrarily close to $2$, the denominator approaches $0$ from above ($x - 2 \to 0^+$).
* Dividing the positive constant $1$ by a tiny positive number produces a positive number of arbitrarily large magnitude:

$$\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty$$

*(For example: at $x = 2.1$, $f(2.1) = 10$; at $x = 2.001$, $f(2.001) = 1000$.)*

---

### Step 3: Existence of the Two-Sided Limit

For a finite two-sided limit $\lim_{x \to 2} f(x) = L$ to exist, both one-sided limits must exist as **finite** numbers and be **equal** ($\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = L$).

Here:
1. Neither one-sided limit is finite (both diverge to infinity).
2. Even as improper infinite limits, they go in **opposite directions** ($-\infty \ne +\infty$).

Therefore, **the two-sided limit $\lim_{x \to 2} \frac{1}{x - 2}$ does not exist**.

---

### Step 4: Vertical Asymptote and Geometric Interpretation

Because at least one one-sided limit of $f(x)$ at $x = 2$ is infinite ($\pm\infty$), the vertical line

$$x = 2$$

is a **vertical asymptote** of the graph of $f(x) = \frac{1}{x - 2}$.

#### Geometric Behavior on the Graph
* **To the left of $x = 2$ ($x < 2$):** The curve lies below the $x$-axis and plunges steeply downward along the dashed line $x = 2$ toward $-\infty$.
* **To the right of $x = 2$ ($x > 2$):** The curve lies above the $x$-axis and shoots steeply upward along the dashed line $x = 2$ toward $+\infty$.
* *(Note: As $x \to \pm\infty$, $f(x) \to 0$, so the $x$-axis $y = 0$ is also a horizontal asymptote, shifting the standard hyperbola $y = \frac{1}{x}$ two units to the right.)*

```text
                       y
                       |       :
                       |       :  /  <-- lim (x -> 2+) f(x) = +∞
                       |       : /
                       |       :/
                       |       :
                       |       : . - ~ ~ ~ - .
        ---------------+-------+---------------> x
                       0       2
                . - ~ ~ ~ - .  :
                       |       :
                       |      /:
                       |     / :
                       |    /  :  <-- lim (x -> 2-) f(x) = -∞
                       |       :
                         Vertical Asymptote: x = 2
