Given a set of points (x_i, y_i), Lagrangian interpolation computes a polynomial which attempts to approximate the function y(x):

y(x) \approx L(x) = \sum_{j=0}^k y_j*l_j

The l_j coefficients are functions themselves which are functions of x:


