## Exercise 11: An $n$-th Root

### Problem Statement

Compute

$$\lim_{n \to \infty} \sqrt[n]{5^n + 2^n}.$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

---

### Step 1: Identify the Dominant Term and Factor It Out

Inside the $n$-th root, we have a sum of two exponential terms: $5^n$ and $2^n$. Since $5 > 2 > 0$, the term $5^n$ grows exponentially faster than $2^n$ and dominates the sum as $n \to \infty$.

Factor out the dominant term $5^n$ from inside the radical:

$$\sqrt[n]{5^n + 2^n} = \sqrt[n]{5^n \left(1 + \frac{2^n}{5^n}\right)} = \sqrt[n]{5^n \left(1 + \left(\frac{2}{5}\right)^n\right)}$$

---

### Step 2: Simplify the $n$-th Root

Using the radical property $\sqrt[n]{A \cdot B} = \sqrt[n]{A} \cdot \sqrt[n]{B}$ for positive numbers $A, B > 0$, extract $\sqrt[n]{5^n} = 5$:

$$\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = \lim_{n \to \infty} 5 \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 5 \lim_{n \to \infty} \left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}}$$

---

### Step 3: Evaluate the Limit (Using the Squeeze Theorem)

Notice that for all $n \ge 1$, since $0 < \left(\frac{2}{5}\right)^n < 1$:

$$1 < 1 + \left(\frac{2}{5}\right)^n < 2$$

Taking the $n$-th root across this inequality (since $x \mapsto x^{1/n}$ is strictly increasing on $(0, \infty)$) gives:

$$\sqrt[n]{1} < \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} < \sqrt[n]{2}$$

$$1 < \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} < 2^{\frac{1}{n}}$$

As $n \to \infty$:
* The lower bound is the constant $1 \to 1$.
* The upper bound satisfies $\lim_{n \to \infty} 2^{\frac{1}{n}} = 2^0 = 1$.

By the **Squeeze Theorem**, the middle factor converges to $1$:

$$\lim_{n \to \infty} \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 1$$

Multiplying by $5$ yields the final limit:

$$\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5 \cdot 1 = 5$$

---

### Explanation: Which Term Dominates and Why the Transformation Differs from Polynomial Quotients

1. **Which Term Dominates:**
   The exponential term **$5^n$** dominates $2^n$. Their ratio is $\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n$, which decays exponentially to $0$ because the base $\frac{2}{5} < 1$. Thus, for large $n$, $2^n$ contributes a vanishingly small fraction to the sum $5^n + 2^n$.

2. **Why the Transformation Looks Different from a Quotient of Polynomials:**
   * **In a quotient of polynomials** (such as $\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$), we factor out the highest power $n^k$ from both the top and bottom so that the dominant factors **cancel algebraically** ($\frac{n^2}{n^2} = 1$), leaving a ratio of constant coefficients.
   * **In an $n$-th root of exponential sums** ($\sqrt[n]{5^n + 2^n}$), there is no denominator to cancel against; instead, the dominant factor $5^n$ is pulled out through the **$n$-th root operator**, which strips off the exponent $n$ ($\sqrt[n]{5^n} = 5$). Furthermore, the leftover remainder $\left(1 + \left(\frac{2}{5}\right)^n\right)^{1/n}$ is not a simple sum of fractions tending to $0$, but a **varying $n$-th root** whose exponent $\frac{1}{n} \to 0$ simultaneously compresses the bracketed expression toward $1$.
