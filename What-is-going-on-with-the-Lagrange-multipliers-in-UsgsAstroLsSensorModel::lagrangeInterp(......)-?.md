Given a set of points (x_i, y_i), Lagrangian interpolation computes a polynomial which attempts to approximate the function y(x):

y(x) \approx L(x) = \sum_{j=0}^k y_j*L_j

The L_j(x) functions are polynomials in their own right (called the fundamental polynomials), and expressed by the product formula:

L_j(x) = \prod_{j\neq i}\frac{x - x_j}{x_i - x_j}

Consider a specific example where x_i=[1,2,3,4], y_i =[2,4,6,8] (y = 2x):
In lagrangeInterp(....) this corresponds to the order=4 case.  Just focus on the numbers
in the denominator and based upon the vector x that are hard-coded within the function:

L_0(x) = \frac{num(x)}{(1-2)*(1-3)*(1-4)} = \frac{num(x)}{-6}<br>
L_1(x) = \frac{num(x)}{(2-1)*(2-3)*(2-4)} = \frac{num(x)}{2}<br>
L_2(x) = \frac{num(x)}{(3-1)*(3-2)*(3-4)} = \frac{num(x)}{-2}<br>
L_3(x) = \frac{num(x)}{(4-1)*(4-2)*(4-3)} = \frac{num(x)}{6}<br>







