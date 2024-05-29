Basic workflow is as follows:
1. Take the function and its fitting params and create the [[Pade Approximation]].
2. On the results of that, do a [[partial fraction decomposition|PFD]], which gets us the numerators ($\overrightarrow K$) and roots ($\overrightarrow \sigma$) for recursive convolution
3. Init the solver


# Tasks
- [ ] rref
- [ ] pade: create fit
- [ ] pfd
- [ ] root finding, quartic
- [ ] 