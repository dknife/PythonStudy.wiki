To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)

## Linear Algebra with Python

### [[Products of Various Data|PyLA_Products]]


``` python

import numpy as np

def printProducts(x, y) :
    print(x, " dot ", y, " = ", np.dot(x, y))
    print(x, " vdot ", y, " = ", np.vdot(x, y))
    print(x, " inner ", y, " = ", np.inner(x, y))
    print(x, " outer ", y, " = ", np.outer(x, y))


#scalar dot
a = 3
b = 4
printProducts(a,b)

a = [1,2,3]
b = [1,2,3]
printProducts(a,b)

a = 2 + 6j
b = 3 + 2j
printProducts(a,b)

a = [2 + 6j, 1+3j]
b = [3 + 2j, 3+1j]
printProducts(a,b)

a = [[1,1], [2,2]]
b = [[3,3], [4,4]]
printProducts(a,b)
```
```
--------------------------------- 결과 ----------------
3  dot  4  =  12
3  vdot  4  =  12
3  inner  4  =  12
3  outer  4  =  [[12]]
[1, 2, 3]  dot  [1, 2, 3]  =  14
[1, 2, 3]  vdot  [1, 2, 3]  =  14
[1, 2, 3]  inner  [1, 2, 3]  =  14
[1, 2, 3]  outer  [1, 2, 3]  =  [[1 2 3]
 [2 4 6]
 [3 6 9]]
(2+6j)  dot  (3+2j)  =  (-6+22j)
(2+6j)  vdot  (3+2j)  =  (18-14j)
(2+6j)  inner  (3+2j)  =  (-6+22j)
(2+6j)  outer  (3+2j)  =  [[-6.+22.j]]
[(2+6j), (1+3j)]  dot  [(3+2j), (3+1j)]  =  (-6+32j)
[(2+6j), (1+3j)]  vdot  [(3+2j), (3+1j)]  =  (24-22j)
[(2+6j), (1+3j)]  inner  [(3+2j), (3+1j)]  =  (-6+32j)
[(2+6j), (1+3j)]  outer  [(3+2j), (3+1j)]  =  [[-6.+22.j  0.+20.j]
 [-3.+11.j  0.+10.j]]
[[1, 1], [2, 2]]  dot  [[3, 3], [4, 4]]  =  [[ 7  7]
 [14 14]]
[[1, 1], [2, 2]]  vdot  [[3, 3], [4, 4]]  =  22
[[1, 1], [2, 2]]  inner  [[3, 3], [4, 4]]  =  [[ 6  8]
 [12 16]]
[[1, 1], [2, 2]]  outer  [[3, 3], [4, 4]]  =  [[3 3 4 4]
 [3 3 4 4]
 [6 6 8 8]
 [6 6 8 8]]
```


### Matrix representation
``` python
import numpy as np

a = [1,2]  # a list
b = [3,4]  # another list
c = [a,b]
print(c)
print("The length of the list(c) of lists(a,b) is 2 not (2 by 2):",len(c))

C = np.array(c)
print(C)
print("Numpy can make it a matrix with the size of 2 by 2:", C.shape)
```
```
-------------- 결과 ---------------
[[1, 2], [3, 4]]
The length of the list(c) of lists(a,b) is 2 not (2 by 2): 2
[[1 2]
 [3 4]]
Numpy can make it a matrix with the size of 2 by 2: (2, 2)
```

### Matrix Power 

``` python
import numpy as np
from numpy import linalg as la

imgI = np.array([[0, 1], [-1, 0]]) # imaginary identity matrix im

print(imgI)

i2 = la.matrix_power(imgI, 2) # -I
i3 = la.matrix_power(imgI, 3) # -im
i4 = la.matrix_power(imgI, 4) #  I
i5 = la.matrix_power(imgI, 5) #  im

print(i2)
print(i3)
print(i4)
print(i5)
```

```
------------------ 결과 --------------------
[[ 0  1]
 [-1  0]]
[[-1  0]
 [ 0 -1]]
[[ 0 -1]
 [ 1  0]]
[[1 0]
 [0 1]]
[[ 0  1]
 [-1  0]]
```
