
Assume we have a function that a quotient of two polynomials:

$$
f(t)=\frac{a_0+a_1t+a_2t^2+a_3t^3}{b_0+b_1t+b_2t^2+b_3t^3+b_4t^4}
$$

We then split the denominator into its [roots](https://github.com/wcollings/recursive_conv/wiki/Roots-of-a-polynomial):

$$
f(t)=\frac{a_0+a_1t+a_2t^2+a_3t^3}{(t-z_0)(t-z_1)(t-z_2)(t-z_3)}
$$

We then create 4 vectors, which are just the original denominator divided by one of the roots

$$
\begin{array}{cccc}
P & = & t-z_0 & \enclose{longdiv}{b_0+b_1t+b_2t^2+b_3t^3+b_4t^4}\\
Q & = & t-z_1 & \enclose{longdiv}{b_0+b_1t+b_2t^2+b_3t^3+b_4t^4}\\
R & = & t-z_2 & \enclose{longdiv}{b_0+b_1t+b_2t^2+b_3t^3+b_4t^4}\\
S & = & t-z_3 & \enclose{longdiv}{b_0+b_1t+b_2t^2+b_3t^3+b_4t^4}\\
\end{array}
$$

Then place that into a matrix, columns are the coefficients, and append the numerator to that

$$
\left[
\begin{array}{cccc|c}
P & Q & R & S & a
\end{array}
\right]
$$

And then you just [[rref]] it to:

$$
\left[
I
\begin{array}{|c}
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