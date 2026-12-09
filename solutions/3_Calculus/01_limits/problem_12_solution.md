## Exercise 12: Exponential Function Limit

### Problem Statement

Compute

$$\lim_{x \to 0} (1 + 3x)^{1/x}.$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

---

### Step 1: Identify the Indeterminate Form

As $x \to 0$:
* The base approaches $1 + 3(0) = 1$.
* The exponent $\frac{1}{x}$ grows without bound ($\pm\infty$ depending on whether $x \to 0^+$ or $x \to 0^-$).

Thus, the limit has the indeterminate form **$1^\infty$**, which is the hallmark of limits connected to Euler's number $e$.

---

### Step 2: Transform the Expression Using a Substitution

Recall from Exercise 5 the classical limit defining $e$ for sequences:

$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e$$

For a continuous real variable, the equivalent fundamental limit (both as $t \to \pm\infty$ and, via $u = \frac{1}{t}$, as $u \to 0$) is:

$$\lim_{t \to \pm\infty} \left(1 + \frac{1}{t}\right)^t = e \qquad \Longleftrightarrow \qquad \lim_{u \to 0} (1 + u)^{1/u} = e$$

To match this exact pattern, set:

$$u = 3x \qquad \left(\text{or equivalently } t = \frac{1}{3x}\right)$$

Notice two key properties of this substitution:
1. As $x \to 0$, we have $u = 3x \to 0$ (and $u \ne 0$ whenever $x \ne 0$).
2. Solving for $x$ gives $x = \frac{u}{3}$, so the original exponent becomes:
   $$\frac{1}{x} = \frac{3}{u} = 3 \cdot \frac{1}{u}$$

---

### Step 3: Rewrite the Exponent and Evaluate the Limit

Rewrite $(1 + 3x)^{1/x}$ in terms of $u = 3x$ using the power rule $A^{bc} = (A^b)^c$:

$$\lim_{x \to 0} (1 + 3x)^{1/x} = \lim_{u \to 0} (1 + u)^{3/u} = \lim_{u \to 0} \left[(1 + u)^{1/u}\right]^3$$

Because the outer power function $y \mapsto y^3$ is continuous everywhere on $\mathbb{R}$, we can pass the limit inside the brackets:

$$\left[\lim_{u \to 0} (1 + u)^{1/u}\right]^3 = e^3$$

---

### Connection with Exercise 5

1. **Same Underlying $1^\infty$ Balance:** In Exercise 5, $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e$ balances a perturbation of $\frac{1}{n}$ added to $1$ against an exponent of $n$ (the exact reciprocal of $\frac{1}{n}$).
2. **Effect of the Coefficient $3$:** Setting $t = \frac{1}{3x}$ shows that:
   $$(1 + 3x)^{1/x} = \left[\left(1 + \frac{1}{t}\right)^t\right]^3$$
   where $t \to +\infty$ as $x \to 0^+$ and $t \to -\infty$ as $x \to 0^-$. Because the perturbation $3x$ added to $1$ is **$3$ times larger** than $x$, the exponent $\frac{1}{x} = 3 \cdot \frac{1}{3x}$ acts effectively as three copies of the standard $e$-limit multiplied together, raising the limiting value from $e^1 = e$ to **$e^3$**.

*(More generally, the same transformation shows that $\lim_{x \to 0} (1 + kx)^{1/x} = e^k$ for any constant $k \in \mathbb{R}$.)*
