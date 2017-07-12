Back to [Python Basics](https://github.com/dknife/PythonStudy/wiki/PythonStudy_Basic)



``` python 
from functools import partial

def mult(x,y) :
    return x*y

def power(x,y) :
    return y**x

dbl = partial(mult, 2)
sqr = partial(power, 2)

print(dbl(5))
print(sqr(5))

```
```
결과 -------------------
10
25
```
