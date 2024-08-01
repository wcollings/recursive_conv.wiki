A Pade approximant is a function of the form:

```math
H(x) = \frac{a_0+a_1x + ... + a_Nx^N}{b_0+b_1x+...+b_Mx^M}
```

Where $M>N$.

The first step is to take our function and run a Padé approximation on it. First, create a Taylor expansion of the function:

$$
f(0) + \frac{f'(a)}{1!} + ... \rightarrow \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n
$$

We'll need $(M+N)$ terms total, so we use a seven-point central difference function to evaluate those (see [[numeric differentiation]]). You'll want to approximate the function around ($a=f_0$), the center of the transition point. (You'll also want to re-center the final polynomial around that point, see [[recenter polynomial]]). Then, we can start to generate our approximant. Setting the approximant general form equal to the expansion we just made (we'll use $a_i$ and $b_i$ for the approximant coefficients, and $c_i$ as the Taylor coefficients), we obtain the following system of equations:

$$
\begin{array}{ccl}
a_0 & = & c_0\\
a_1 & = & c_1 + c_0b_1\\
a_2 & = & c_2 + c_1b_1 + c_0b_2\\
... & & ...\\
a_i & = & c_i + \sum_{j=1}^{i} c_{i-j}b_j
\end{array}
$$

For $M$, $N$, we end up with $M+N+1$ equations. The first $M+1$ of which give us $a_i$, and the last $N$ of which give us $b_i$, as follows:
(for this example we're using $M=2$, $N=3$ )

$$
\begin{array}{ccl}
a_0 & = & c_0\\
a_1 & = & c_1 + c_0b_1\\
a_2 & = & c_2 + c_1b_1 + c_0b_2\\
0 & = & c_3 + c_2b_1 + c_1b_2 + c_0b_3\\
0 & = & c_4 + c_3b_1 + c_2b_2 + c_0b_2\\
0 & = & c_5 + c_4b_1 + c_3b_2 + c_2b_3\\
\end{array}
$$

Then you just solve that system of equations, first for $b_i$, then back substitute to get $a_i$, and that's your approximant.

For a fit $P_{3,4}$, this looks like solving:

```math
\left[
\begin{array}{cccc}
c_3 & c_2 & c_1 & c_0\\
c_4 & c_3 & c_2 & c_1\\
c_5 & c_4 & c_3 & c_2\\
c_6 & c_5 & c_4 & c_3
\end{array}
\right]
\left[
\begin{array}{c}
b_1\\
b_2\\
b_3\\
b_4
\end{array}
\right]
=
\left[
\begin{array}{c}
-c_4\\
-c_5\\
-c_6\\
-c_7
\end{array}
\right]
```

(smush them and rref, as usual)
for the $b$ vector, then multiplying out

```math
\left[
\begin{array}{cccc}
c_0 & 0   & 0   & 0\\
c_1 & c_0 & 0   & 0\\
c_2 & c_1 & c_0 & 0 \\
c_3 & c_2 & c_1 & c_0
\end{array}
\right]
\left[
\begin{array}{c}
1 \\
b_1\\
b_2\\
b_3
\end{array}
\right]
=
\left[
\begin{array}{c}
a_0\\
a_1\\
a_2\\
a_3
\end{array}
\right]
```

Our final result is:

```math
H(s) = \frac{a_0+a_1s + a_2s^2 + a_3s^3}{b_0+b_1s+ b_2s^2 + b_3s^3 + b_4s^4}
```

# 2-point Padé approxiants
The method above works well if the function is relatively regular, however if if the function has more than one point at which the derivative changes, it's hard to capture that with a taylor expansion about a single point. For that, we can use a two-point Pade approximant instead. This is relatively simple, all that needs to change is the function you're trying to approximate. If original function was $f(s)$, and has a drastic change at both $s_0$ and $s_1$, then we can instead split this into:

```math
g(s) = f(s_0) + (f(s)-f(s_0))
```
and then create an approximant of $(f(s)-f(s_0))$ around the point $s_1$.

Our final approximant will now be:

```math
H(s) = f(s_0) + \frac{a_0+a_1s + a_2s^2 + a_3s^3}{b_0+b_1s+ b_2s^2 + b_3s^3 + b_4s^4}
```
