A brief discussion/proposal for the desired syntax of the text interface.

Domains and ranges
------------------
Currently, only support for scalar variables and ranges are planned. In other words, this means functions can only represent maps from R^n to R for some n.

Assignments
-----------
Assign a function of x to f:

    f(x) := 2 * x + 1

Assign a value to a constant:

    c := 5

Assign a value to a constant given another constant

    d := c + 1

Assign a function of x that uses constants in the environment to g:

    g(x) := x^2 + d

This assigns to g the function value g(x) = x^2 + 6.

Evaluation
----------
Functions are evaluated when they are called with arguments:

    f(2)
    > 5

Constants are simply printed:

    d
    > 6

Implementation notes
----------------------

- Constants are simply functions that don't take any arguments, so they are always evaluated when called.