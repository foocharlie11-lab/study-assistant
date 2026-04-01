# Mathematics Flashcards 📐

**Subject**: Mathematics A-Level  
**Purpose**: Formulae, definitions, key concepts, worked examples  
**Format**: Organised by module

---

## Module 1: Algebra & Functions

**Quadratic Formula**
$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
For equation $ax^2 + bx + c = 0$

**Completing the Square**
$$ax^2 + bx + c = a\left(x + \frac{b}{2a}\right)^2 + c - \frac{b^2}{4a}$$

**Laws of Indices**
- $a^m \times a^n = a^{m+n}$
- $a^m \div a^n = a^{m-n}$
- $(a^m)^n = a^{mn}$
- $a^0 = 1$
- $a^{-n} = \frac{1}{a^n}$
- $a^{1/n} = \sqrt[n]{a}$

**Surds**
- $\sqrt{a} \times \sqrt{b} = \sqrt{ab}$
- $\frac{\sqrt{a}}{\sqrt{b}} = \sqrt{\frac{a}{b}}$
- Rationalise denominator: $\frac{1}{\sqrt{a}} = \frac{\sqrt{a}}{a}$

---

## Module 2: Sequences & Series

**Arithmetic Sequence**
- $n$-th term: $a_n = a + (n-1)d$ where $a$ = first term, $d$ = common difference
- Sum: $S_n = \frac{n}{2}(2a + (n-1)d)$ or $S_n = \frac{n}{2}(a + l)$ where $l$ = last term

**Geometric Sequence**
- $n$-th term: $a_n = ar^{n-1}$ where $r$ = common ratio
- Sum (finite): $S_n = a\frac{1-r^n}{1-r}$ (if $r \neq 1$)
- Sum (infinite, convergent): $S_\infty = \frac{a}{1-r}$ (if $|r| < 1$)

**Binomial Theorem**
$$(a+b)^n = \sum_{r=0}^{n} \binom{n}{r} a^{n-r} b^r$$
where $\binom{n}{r} = \frac{n!}{r!(n-r)!}$

**Pascal's Triangle**: Coefficients of binomial expansions

---

## Module 3: Trigonometry

**Exact Values** (to memorise)

| Angle | 0° | 30° | 45° | 60° | 90° |
|-------|-----|-----|-----|-----|-----|
| sin | 0 | 1/2 | √2/2 | √3/2 | 1 |
| cos | 1 | √3/2 | √2/2 | 1/2 | 0 |
| tan | 0 | 1/√3 | 1 | √3 | undefined |

**Trigonometric Identities**
- $\sin^2\theta + \cos^2\theta = 1$
- $\tan\theta = \frac{\sin\theta}{\cos\theta}$
- $1 + \tan^2\theta = \sec^2\theta$
- $\sin(A \pm B) = \sin A \cos B \pm \cos A \sin B$
- $\cos(A \pm B) = \cos A \cos B \mp \sin A \sin B$
- $\sin 2A = 2\sin A \cos A$
- $\cos 2A = \cos^2 A - \sin^2 A = 2\cos^2 A - 1 = 1 - 2\sin^2 A$

**Small Angle Approximations** (in radians)
- $\sin\theta \approx \theta$
- $\cos\theta \approx 1 - \frac{\theta^2}{2}$
- $\tan\theta \approx \theta$

---

## Module 4: Calculus

**Differentiation from First Principles**
$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

**Power Rule**
$$\frac{d}{dx}(x^n) = nx^{n-1}$$

**Product Rule**
$$\frac{d}{dx}(uv) = u\frac{dv}{dx} + v\frac{du}{dx}$$

**Quotient Rule**
$$\frac{d}{dx}\left(\frac{u}{v}\right) = \frac{v\frac{du}{dx} - u\frac{dv}{dx}}{v^2}$$

**Chain Rule**
$$\frac{dy}{dx} = \frac{dy}{du} \times \frac{du}{dx}$$

**Integration (Antiderivatives)**
$$\int x^n \, dx = \frac{x^{n+1}}{n+1} + C$$ (for $n \neq -1$)

$$\int \frac{1}{x} \, dx = \ln|x| + C$$

$$\int e^x \, dx = e^x + C$$

$$\int a^x \, dx = \frac{a^x}{\ln a} + C$$

**Definite Integral**
$$\int_a^b f(x) \, dx = [F(x)]_a^b = F(b) - F(a)$$

---

## Module 5: Logarithms & Exponentials

**Laws of Logarithms**
- $\log_a(xy) = \log_a x + \log_a y$
- $\log_a\left(\frac{x}{y}\right) = \log_a x - \log_a y$
- $\log_a(x^n) = n\log_a x$
- $\log_a a = 1$, $\log_a 1 = 0$
- $\log_a x = \frac{\log_b x}{\log_b a}$ (change of base)

**Exponential Growth/Decay**
$$A = A_0 e^{kt}$$
where $A_0$ = initial amount, $k$ = growth constant, $t$ = time

---

## Module 6: Numerical Analysis

**Newton-Raphson Method**
$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$
Iterative method for finding roots of $f(x) = 0$

**Trapezium Rule** (integration)
$$\int_a^b f(x) \, dx \approx \frac{h}{2}\left[f(a) + 2\sum \text{(middle terms)} + f(b)\right]$$
where $h$ = width of each strip

---

## Quick Proof Checklist

- [ ] $\sin^2\theta + \cos^2\theta = 1$ derivation
- [ ] Binomial theorem proof
- [ ] Differentiation of $x^n$ from first principles
- [ ] Integration verification

---

**Last updated**: April 1, 2026  
**To add**: Worked examples, common errors, exam tricks
