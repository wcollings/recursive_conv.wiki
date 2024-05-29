
Assume we have a function that a quotient of two polynomials:

$$
f(t)=\frac{a_0+a_1t+a_2t^2+a_3t^3}{b_0+b_1t+b_2t^2+b_3t^3+b_4t^4}
$$

We then split the denominator into its [roots](https://github.com/wcollings/recursive_conv/wiki/Roots-of-a-polynomial):

$$
f(t)=\frac{a_0+a_1t+a_2t^2+a_3t^3}{(t-z_0)(t-z_1)(t-z_2)(t-z_3)}
$$

We then create 4 vectors, which are product of every term in the denominator besides itself:

$$
\begin{array}{ccccc}
A & = &(t-z_1)(t-z_2)(t-z_3) & = & t^3 -t^2(z_1+z_2+z_3) + t(z_1z_2+z_3(z_1+z_2))-z_1z_2z_3 \\
B & = &(t-z_0)(t-z_2)(t-z_3) & = & t^3 -t^2(z_0+z_2+z_3) + t(z_0z_2+z_3(z_0+z_2))-z_0z_2z_3 \\
C & = &(t-z_0)(t-z_1)(t-z_3) & = & t^3 -t^2(z_0+z_1+z_3) + t(z_0z_1+z_3(z_0+z_1))-z_0z_1z_3 \\
D & = &(t-z_0)(t-z_1)(t-z_2) & = & t^3 -t^2(z_0+z_1+z_2) + t(z_0z_1+z_2(z_0+z_1))-z_0z_1z_2 \\
\end{array}
$$

Then place that into a matrix, columns are the coefficients, and append the numerator to that

$$
\left[
\begin{array}{cccc|c}
-z_1z_2z_3 & -z_0z_2z_3 & -z_0z_1z_3 & -z_0z_1z_2 & a_0\\
(z_1z_2+z_3(z_1+z_2)) & (z_0z_2+z_3(z_0+z_2)) & (z_0z_1+z_3(z_0+z_1)) & (z_0z_1+z_2(z_0+z_1)) & a_1\\
-(z_1+z_2+z_3) &  -(z_0+z_2+z_3) &  -(z_0+z_1+z_3) & -(z_0+z_1+z_2) & a_2\\
1 & 1 & 1 & 1 & a_3\\
\end{array}
\right]
$$

And then you just [[rref]] it to:

$$
I
\left[
\begin{array}{c|c}
A\\
B\\
C\\
D\\
\end{array}
\right]
$$

Then:

$$
f(t)=\frac{a_0+a_1t+a_2t^2+a_3t^3}{b_0+b_1t+b_2t^2+b_3t^3+b_4t^4} = \frac{A}{t-z_0} + \frac{B}{t-z_1} + \frac{C}{t-z_2} + \frac{D}{t-z_3} 
$$