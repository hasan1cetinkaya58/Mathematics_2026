## Exercise 14: A $0/0$ Limit with Trigonometry

### Problem Statement

Compute

$$\lim_{x \to 0} \frac{1 - \cos x}{x^2}.$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

---

### Step 1: Identify the Indeterminate Form

Substituting $x = 0$ directly into the numerator and denominator gives:

$$\frac{1 - \cos 0}{0^2} = \frac{1 - 1}{0} = \frac{0}{0}$$

Because this produces the indeterminate form $\frac{0}{0}$ and l'Hôpital's rule is excluded, we rewrite $1 - \cos x$ using a trigonometric identity so it connects to $\lim_{u \to 0} \frac{\sin u}{u} = 1$.

---

### Step 2: Apply a Trigonometric Identity

Recall the half-angle identity for sine:

$$\sin^2\left(\frac{x}{2}\right) = \frac{1 - \cos x}{2} \implies 1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$$

*(Alternatively, multiplying top and bottom by $1 + \cos x$ gives $\frac{1 - \cos^2 x}{x^2(1 + \cos x)} = \frac{\sin^2 x}{x^2(1 + \cos x)}$, which leads to the same value.)*

Substitute $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$ into the limit:

$$\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}$$

---

### Step 3: Match the Argument to the Fundamental Limit

To apply $\lim_{u \to 0} \frac{\sin u}{u} = 1$, set $u = \frac{x}{2}$, which means $x = 2u$ and $x^2 = 4u^2$. Notice also that as $x \to 0$, we have $u = \frac{x}{2} \to 0$ (with $u \ne 0$ for $x \ne 0$).

Rewrite the expression in terms of $\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}$:

$$\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2} = 2 \cdot \frac{\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2} = \frac{1}{2} \left[\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right]^2$$

---

### Step 4: Evaluate the Limit

Since $\lim_{x \to 0} \frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}} = 1$, applying the power and constant-multiple limit laws yields:

$$\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2} \left[\lim_{x \to 0} \frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right]^2 = \frac{1}{2} \cdot 1^2 = \frac{1}{2}$$

---

### Why Combining These Two Tools Works

1. **The Half-Angle Identity Bridges $\cos x$ and $\sin\left(\frac{x}{2}\right)$:** Replacing $1 - \cos x$ with $2\sin^2\left(\frac{x}{2}\right)$ converts a cosine difference into a square of sine at half the angle, turning the quadratic denominator $x^2$ into $4\left(\frac{x}{2}\right)^2$—the exact square of the sine's argument.
2. **The Fundamental Limit Resolves the $0/0$ Cancellation:** Once grouped as $\frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2$, the $0/0$ behavior is isolated inside $\frac{\sin(x/2)}{x/2} \to 1$, leaving $\frac{1}{2} \cdot 1^2 = \frac{1}{2}$.

---

