## Exercise 8: A Square Root in a Function Limit

### Problem Statement

Compute

$$\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

---

### Step 1: Identify the Indeterminate Form

Substituting $x = 4$ directly into the numerator and denominator yields:

$$\frac{\sqrt{4} - 2}{4 - 4} = \frac{2 - 2}{0} = \frac{0}{0}$$

This is the indeterminate form $\frac{0}{0}$, which indicates that the numerator $\sqrt{x} - 2$ conceals a factor of $(x - 4)$ causing both top and bottom to vanish at $x = 4$.

---

### Step 2: Rationalize the Numerator Using the Conjugate

Multiply both the numerator and the denominator by the conjugate of the numerator, which is $\sqrt{x} + 2$ (note that $\sqrt{x} + 2 \ge 2 > 0$ for all $x \ge 0$):

$$\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} = \lim_{x \to 4} \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)}$$

Apply the difference-of-squares identity $(A - B)(A + B) = A^2 - B^2$ to the numerator:

$$\lim_{x \to 4} \frac{(\sqrt{x})^2 - 2^2}{(x - 4)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}$$

---

### Step 3: Cancel the Common Factor and Evaluate the Limit

Since $x \to 4$ means $x \ne 4$, we have $x - 4 \ne 0$ and can safely cancel the common factor $(x - 4)$ from the numerator and denominator:

$$\lim_{x \to 4} \frac{1}{\sqrt{x} + 2}$$

Now the denominator no longer vanishes at $x = 4$, so we can evaluate the limit by direct substitution:

$$\lim_{x \to 4} \frac{1}{\sqrt{x} + 2} = \frac{1}{\sqrt{4} + 2} = \frac{1}{2 + 2} = \frac{1}{4}$$

---

### Comparison with Exercise 3 (Sequence Limit)

| Feature | Exercise 3: $\lim_{n \to \infty} (\sqrt{n^2 + 5n} - n)$ | Exercise 8: $\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$ |
| :--- | :--- | :--- |
| **Type of Limit** | Sequence at infinity ($n \to \infty$) | Function at a finite point ($x \to 4$) |
| **Initial Indeterminate Form** | $\infty - \infty$ | $\frac{0}{0}$ |
| **Algebraic Tool** | Multiply & divide by conjugate $\sqrt{n^2 + 5n} + n$ | Multiply & divide by conjugate $\sqrt{x} + 2$ |
| **Effect of $(A - B)(A + B) = A^2 - B^2$** | Cancels the dominant $n^2$ terms ($n^2 - n^2 = 0$), leaving $5n$ | Reveals the hidden factor $(x - 4)$ so it cancels with the denominator |
| **Why the Denominator Behaves Well** | Turns subtraction into addition ($\sqrt{n^2 + 5n} + n \sim 2n$) | Turns subtraction into addition ($\sqrt{x} + 2 \to 4 \ne 0$) |

**Core Shared Idea:**
In both exercises, a difference involving a square root ($A - B$) creates an indeterminate form because two terms cancel out—either at infinity ($\infty - \infty$) or at a finite point ($0 / 0$). Multiplying by the conjugate ($A + B$) accomplishes two goals simultaneously:
1. It uses $A^2 - B^2$ to eliminate the radical and perform the exact algebraic cancellation ($n^2 - n^2$ in Exercise 3; dividing out $x - 4$ in Exercise 8).
2. It moves the conjugate into the denominator as a **sum** ($A + B$), where both terms are positive and reinforce each other instead of canceling out.
