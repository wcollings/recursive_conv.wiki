Our approximation is pretty simple, in the form:

```math
r(x)=\frac{a_1x+a_0}{b_2x^2+b_1x+b_0}
```

So the roots of the top are self-evident, and the roots of the bottom are easy to find. A simple trick for computing them is as follows:

1. Put it in the following form, dividing the terms through and then halving the second term: $x^2 + 2\alpha_1 x + \alpha_0$

2. The quadratic formula reduces to:

```math
-\alpha_1 \pm \sqrt{\alpha_1^2-c}
```

Then simply evaluate!