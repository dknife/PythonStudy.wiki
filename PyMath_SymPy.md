[Back to Linear Algebra with Python](https://github.com/dknife/PythonStudy/wiki/PythonStudy_LinearAlgebra)

# Python, you are SICK!

### Math with SymPy

If you are using sympy package in Anaconda, make sure your Anaconda python is correctly pointed at in your project settings. - y.m. kang
 
``` python
from sympy import Symbol, factor, pprint, solve

x = Symbol('x')
y = Symbol('y')
expression = x**3 - 2*x**2*y - 2 * x*y**2 + x*y**2 + x**2 * y + y**3

print (expression, " = ", factor(expression))

print ("")

pprint (expression)
pprint (" = ")
pprint (factor(expression))

### Solve equation

print (solve(expression))

expression = x**2 + 5*x + 4
pprint (solve(expression))
```

```
결과 ----------------------
x**3 - x**2*y - x*y**2 + y**3  =  (x - y)**2*(x + y)

 3    2        2    3
x  - x ⋅y - x⋅y  + y 
 = 
       2        
(x - y) ⋅(x + y)
[{x: -y}, {x: y}]
[-4, -1]
```
