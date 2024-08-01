The taylor series produces terms at $(s-p)$, and for this we really need the terms to be at $s$. Just expand and run out the calculations. The shortcut is to use Pascal's triangle, then on each row just flip the sign of every other term. Taking the right diagonal downwards gets you the coefficients of each new term

```math
b_0 + b_1(x-p) + b_2(x-p)^2 + b_3(x-p)^4 \rightarrow
 (b_0-b_1p + b_2p^2 - b_3p^3 +b_4p^4) +(b_1-2b_2p+3b_3p^2 - 4b_4p^3)x + (b_2-3b_3p + 6b_4p^2)x^2 + (b_3-4b_4p)x^3 + b_4x^4
```
