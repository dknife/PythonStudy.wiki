[Back to Linear Algebra with Python](https://github.com/dknife/PythonStudy/wiki/PythonStudy_LinearAlgebra)

### Floor, fractions, complex numbers...

``` python

# Floor operation
print ("floor of 3/2 = ", 3 // 2)
print ("floor of -3/2 = ", -3 // 2)

# Fractional part of 4/3
print ("fractional part of 4/3 = ", 4/3 - 4//3)

# Power (exponentiation)
print ("3^3 = ", 3**3)
print ("sqrt of 2 = ", 2**0.5)

# Fraction
from fractions import Fraction
frac1 = Fraction(3,4)
print (frac1)

frac2 = Fraction(1,5)
print (frac2)

fracSum = frac1 + frac2
print (frac1, " + ", frac2, " = ", fracSum)

print (fracSum, " + ", 1.1, " = ", fracSum + 1.1)


# Complex Numbers
a = 2 + 3j
b = 3 + 3j

print (a, "x" , b, "=" , a*b)
print("conjugate of ", a, " is ", a.conjugate())

# Magnitude of complex numbers
# 1
MagA = (a.real**2 + a.imag**2 ) **0.5
print ("magnitude of a ( sqrt(a.real^2 + a.imag^2) ) = ", MagA)
print ("abs(a) = ", abs(a))

# input
print ("2^x : input x ")
x = float(input())
print ("2^",x, "=", 2**x)

# Farenheight to Celsius
print ("input a Fahrenheight degree: ")
degreeF = float(input())
degreeC = (degreeF-32.0)*Fraction(5,9)
print ('{0} degF = {1} degC'.format(degreeF, degreeC))
```

```
결과
floor of 3/2 =  1
floor of -3/2 =  -2
fractional part of 4/3 =  0.33333333333333326
3^3 =  27
sqrt of 2 =  1.4142135623730951
3/4
1/5
3/4  +  1/5  =  19/20
19/20  +  1.1  =  2.05
(2+3j) x (3+3j) = (-3+15j)
conjugate of  (2+3j)  is  (2-3j)
magnitude of a ( sqrt(a.real^2 + a.imag^2) ) =  3.605551275463989
abs(a) =  3.6055512754639896
2^x : input x 
10
2^ 10.0 = 1024.0
input a Fahrenheight degree: 
98.6
98.6 degF = 37.0 degC
```