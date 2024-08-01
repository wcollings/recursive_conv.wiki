Basic workflow is as follows:
1. Take the function and its fitting params and create the [[Pade Approximation]].
2. On the results of that, do a [[partial fraction decomposition]], which gets us the numerators ($\overrightarrow K$) and roots ($\overrightarrow \sigma$) for recursive convolution
3. Init the solver
4. At each time step:
   - take in the current state variables
   - update the output state variables by means of [recursive convolution](sara_1)
   - cache results
   - return the results and wait for the next time step

Please see the [[styleguide]]!
