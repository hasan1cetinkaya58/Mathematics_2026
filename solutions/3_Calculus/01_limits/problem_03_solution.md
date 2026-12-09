## Exercise 3: A Square Root and Removing an Indeterminate Form

### Problem Statement

Compute

$$\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right).$$

Use the conjugate expression and explain why this transformation removes the difficulty.

---

### Step 1: Identify the Indeterminate Form

As $n \to \infty$, both $\sqrt{n^2 + 5n} \to +\infty$ and $n \to +\infty$. Consequently, the expression has the indeterminate form:

$$\infty - \infty$$

Because two infinitely large quantities are being subtracted, we cannot immediately tell whether their difference approaches $0$, a finite nonzero constant, or $\pm\infty$.

---

### Step 2: Multiply and Divide by the Conjugate Expression

The conjugate of $\sqrt{n^2 + 5n} - n$ is $\sqrt{n^2 + 5n} + n$. Multiply and divide the expression by this conjugate (which is nonzero for all $n \ge 1$):

$$\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) = \lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n}$$

Apply the difference-of-squares identity $(A - B)(A + B) = A^2 - B^2$ to the numerator:

$$\lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n}\right)^2 - n^2}{\sqrt{n^2 + 5n} + n} = \lim_{n \to \infty} \frac{n^2 + 5n - n^2}{\sqrt{n^2 + 5n} + n}$$

Cancel $n^2 - n^2$ in the numerator:

$$\lim_{n \to \infty} \frac{5n}{\sqrt{n^2 + 5n} + n}$$

---

### Step 3: Factor Out the Dominant Term $n$

Factor $n^2$ out from inside the square root in the denominator (noting that $\sqrt{n^2} = n$ since $n > 0$):

$$\sqrt{n^2 + 5n} = \sqrt{n^2\left(1 + \frac{5}{n}\right)} = n\sqrt{1 + \frac{5}{n}}$$

Substitute this back into the denominator and factor out $n$:

$$\lim_{n \to \infty} \frac{5n}{n\sqrt{1 + \frac{5}{n}} + n} = \lim_{n \to \infty} \frac{5n}{n\left(\sqrt{1 + \frac{5}{n}} + 1\right)}$$

Cancel the common factor $n$ for $n \ge 1$:

$$\lim_{n \to \infty} \frac{5}{\sqrt{1 + \frac{5}{n}} + 1}$$

---

### Step 4: Evaluate the Limit

Since $\lim_{n \to \infty} \frac{5}{n} = 0$, we obtain:

$$\lim_{n \to \infty} \frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{1 + 1} = \frac{5}{2}$$

---

### Why This Transformation Removes the Difficulty

1. **Eliminates the Square Root and Cancels Leading Growth:** Multiplying by the conjugate uses $(A - B)(A + B) = A^2 - B^2$ to square the radical, allowing the dominant $n^2$ terms in the numerator ($n^2 - n^2$) to cancel out algebraically and leave only the lower-order term $5n$.
2. **Converts Subtraction into Addition ($\infty - \infty \to \frac{\infty}{\infty}$):** In the denominator, the minus sign between two growing terms becomes a plus sign ($\sqrt{n^2 + 5n} + n$). Adding two positive terms that grow like $n$ prevents cancellation and produces a well-behaved denominator of order $2n$, turning an unstable $\infty - \infty$ difference into a standard $\frac{\infty}{\infty}$ quotient of matching degree $1$.
