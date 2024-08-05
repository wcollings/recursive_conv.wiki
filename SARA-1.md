This part of the workflow is mostly based off of [this paper](https://cmst.eu/wp-content/uploads/files/10.12921_cmst.2001.07.02.91-109_Blakiewicz.pdf).
# Givens

## H(s)

```math
H(s)=K_0 + \sum_{i=1}^{I_1} \frac{K_i}{s-\sigma_i} + \sum_{i=I_1}^{I} \frac{K_i}{s-\alpha_i} + \frac{K_i^*}{s-\alpha_i^*}
```

($z^\*$ is the complex conjugate of $z$, i.e. if $z=a+jb$, then $z^*=a-jb$)
## $I_1$
 - the last index of at which $K$ (see below) is real. 
## $\overrightarrow{K}$ 
 - Numerators from decomposed $H(s)$
 - $K_i \in \mathbb{R} \forall i \leq I_1$
 - $K_i \in \mathbb{C} \forall i > I_1$
## $\overrightarrow{\sigma}$
 - Real Denominators from decomposed $H(s)$

## $\overrightarrow{\alpha}$
 - Complex Denominators from decomposed $H(s)$
# Variables
## $\Delta_n$
 - $\Delta_n=t_n-t_{n-1}$, 

## $\Phi_{i,n}$
$$
\Phi_{i,n}= \exp(\sigma_i\Delta_n)
$$

## $\zeta$
- Time normalized coefficient for $\sigma$
```math
\zeta_i = \begin{cases}
-\sigma_i\Delta_n & i=1,\dots I_1 \\
-\alpha_i\Delta_n & i=I_1+1,\dots I
\end{cases}
```
# To find
## $\overrightarrow{q}$
 - Calculated coefficients from table VI (in paper)
## $\overrightarrow{y}[n]$
- Represents the output (as cached and as needed). For the real components,
```math
y_i[n] = \Phi_{i,n}y_i[n-1] + K_i \sum_{l=1}^{R_2}q_{l,i}x[n-l]
```

- for the complex components:
```math
	w_i[n] = \Phi_{i,n} w_i[n-1] + K_i \sum_{l=1}^{R_2}q_{l,i}x[x-l]
```
```math
	w_i^*[n] = \Phi_{i,n}^* w_i^*[n-1] + K_i^* \sum_{l=1}^{R_2}q_{l,i}^*x[x-l]
```
```math
y_i[n] = w_i[n] + w_i^*[n]
```

```math
y[n] = K_0x[n] + \sum_{i=1}^{I} y_i[n]
```

At each time step, you update $y_i$ as needed, cache what needs to be cached, and return the output

# Data structures
We need to store the following information:
- Previous time steps
- Previous state variable values at those time steps
- Previous results (which likely are other state variables, so maybe this is the same as above?)

Then for each convolution we need to run, we need:

- The method of evaluating
    - L needs actual convolution
    - R is just a sum of some delta functions, and so doesn't need to run the integral
    - Do we have a function pointer or something within the struct holding these?
    - Do we just hard-code that into the API that it calls these two?
- The parameters that each method relies on
    - For R, that means the time steps and the scaling factors
    - for L, that means the coefficients and roots
 
# Questions
- In the paper, $\Delta_n$ is only considered as a constant. If that's not the case (it's not for most actual simulators), what does that invalidate?
	- Because $\Delta_n$ was a constant, the values of $\overrightarrow{q}$ were able to be calculated ahead of time as constants. Can we get away with just recalculating them at each time step instead? Is that a good enough compromise?
        - answer: YES. It works fine, as long as $\Delta_n<1$ in all cases. Which it absolutely will be
- Where does the $K_0$ term ($\mathcal{L}^{-1}\\{K_0\\}=K_0\delta[n]$) go?
    - answer: It's not shown in the examples, because such a $K_0$ doesn't exist, but it just gets added in
- This works if our equation is in the form given at the top. However that's not always the case - our resistance is:
```math
	R(s) = A\exp(-C(s-s_0))+B\rightarrow
r(t) = \frac{A}{\exp(Cs_0)}\delta(t+Cs_0) + B\delta(t)
```
- Is there a good way to represent both of those in code? I think it may just have to be different functions entirely...