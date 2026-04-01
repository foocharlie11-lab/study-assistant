# Further Mathematics Flashcards 📊

**Subject**: Further Mathematics A-Level  
**Purpose**: Advanced formulae, complex concepts, and theoretical frameworks  
**Format**: Organised by module

---

## Module 1: Matrices

**Matrix Operations**

**Addition/Subtraction**
$$\begin{pmatrix} a & b \\ c & d \end{pmatrix} + \begin{pmatrix} e & f \\ g & h \end{pmatrix} = \begin{pmatrix} a+e & b+f \\ c+g & d+h \end{pmatrix}$$

**Multiplication**
$$\begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} e & f \\ g & h \end{pmatrix} = \begin{pmatrix} ae+bg & af+bh \\ ce+dg & cf+dh \end{pmatrix}$$

**Determinant** (2×2)
$$\det(A) = ad - bc \text{ for } A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$

**Inverse** (2×2)
$$A^{-1} = \frac{1}{ad-bc} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$

**Eigenvalues & Eigenvectors**
$$A\mathbf{v} = \lambda\mathbf{v}$$
Solve $\det(A - \lambda I) = 0$ for eigenvalues $\lambda$, then solve $(A - \lambda I)\mathbf{v} = \mathbf{0}$ for eigenvectors

---

## Module 2: Complex Numbers

**Standard Form**
$$z = a + bi$$ where $i^2 = -1$, $a$ = real part, $b$ = imaginary part

**Argand Diagram**
- Plot $a + bi$ as point $(a, b)$ in complex plane
- Real axis = horizontal, imaginary axis = vertical

**Modulus & Argument**
- Modulus: $|z| = \sqrt{a^2 + b^2}$
- Argument: $\arg(z) = \theta$ where $\tan\theta = \frac{b}{a}$

**Polar Form**
$$z = r(\cos\theta + i\sin\theta) = r\operatorname{cis}\theta$$
where $r = |z|$, $\theta = \arg(z)$

**De Moivre's Theorem**
$$[r(\cos\theta + i\sin\theta)]^n = r^n(\cos n\theta + i\sin n\theta)$$

**Exponential Form**
$$z = re^{i\theta}$$ (Euler's formula)

**Multiplication & Division (Polar)**
- Multiply: $r_1 e^{i\theta_1} \times r_2 e^{i\theta_2} = r_1 r_2 e^{i(\theta_1 + \theta_2)}$
- Divide: $\frac{r_1 e^{i\theta_1}}{r_2 e^{i\theta_2}} = \frac{r_1}{r_2} e^{i(\theta_1 - \theta_2)}$

---

## Module 3: Calculus Extensions

**Hyperbolic Functions**
- $\sinh x = \frac{e^x - e^{-x}}{2}$
- $\cosh x = \frac{e^x + e^{-x}}{2}$
- $\tanh x = \frac{\sinh x}{\cosh x}$

**Hyperbolic Identities**
- $\cosh^2 x - \sinh^2 x = 1$
- $\frac{d}{dx}(\sinh x) = \cosh x$
- $\frac{d}{dx}(\cosh x) = \sinh x$

**Integration by Substitution**
$$\int f(g(x))g'(x) \, dx = \int f(u) \, du$$ 
where $u = g(x)$

**Integration by Parts**
$$\int u \, dv = uv - \int v \, du$$

**Partial Fractions** (decomposing rational functions)
$$\frac{P(x)}{Q(x)} = \frac{A}{(x-a)} + \frac{B}{(x-b)} + \ldots$$

**Differential Equations** (first-order)
**Separable**: $\frac{dy}{dx} = f(x)g(y)$ → separate and integrate

**Linear**: $\frac{dy}{dx} + P(x)y = Q(x)$ → use integrating factor $e^{\int P(x) dx}$

---

## Module 4: Vectors

**Vector Operations**
- Magnitude: $|\mathbf{v}| = \sqrt{x^2 + y^2 + z^2}$
- Addition: $(x_1, y_1, z_1) + (x_2, y_2, z_2) = (x_1 + x_2, y_1 + y_2, z_1 + z_2)$

**Scalar (Dot) Product**
$$\mathbf{a} \cdot \mathbf{b} = |\mathbf{a}||\mathbf{b}|\cos\theta = a_x b_x + a_y b_y + a_z b_z$$

**Vector (Cross) Product**
$$\mathbf{a} \times \mathbf{b} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ a_x & a_y & a_z \\ b_x & b_y & b_z \end{vmatrix}$$
Result is perpendicular to both; magnitude = $|\mathbf{a}||\mathbf{b}|\sin\theta$

**Vector Equation of Line**
$$\mathbf{r} = \mathbf{a} + t\mathbf{d}$$ where $\mathbf{a}$ = position vector, $\mathbf{d}$ = direction vector

**Vector Equation of Plane**
$$\mathbf{r} = \mathbf{a} + s\mathbf{b} + t\mathbf{c}$$
or normal form: $\mathbf{n} \cdot (\mathbf{r} - \mathbf{a}) = 0$

---

## Module 5: Series & Sequences (Advanced)

**Taylor Series**
$$f(x) = f(a) + f'(a)(x-a) + \frac{f''(a)}{2!}(x-a)^2 + \ldots$$

**Maclaurin Series** (Taylor around $x = 0$)
$$f(x) = f(0) + f'(0)x + \frac{f''(0)}{2!}x^2 + \frac{f'''(0)}{3!}x^3 + \ldots$$

**Key Maclaurin Expansions**
- $e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \ldots$
- $\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \ldots$
- $\cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \ldots$
- $\ln(1+x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \ldots$ (for $|x| < 1$)

---

## Module 6: Numerical Methods (Advanced)

**Newton-Raphson**
$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

**Simpson's Rule** (integration)
$$\int_a^b f(x) \, dx \approx \frac{h}{3}[f(a) + 4\sum(\text{odd indices}) + 2\sum(\text{even indices}) + f(b)]$$

**Euler's Method** (ODEs)
$$y_{n+1} = y_n + hf(x_n, y_n)$$
where $h$ = step size

---

**Last updated**: April 1, 2026  
**To add**: Worked examples, practice problems, exam tips
