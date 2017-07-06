To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)

## Linear Algebra with Python

### [[Products of Various Data|PyLA_Products]]





### [[Matrix representation|PyLA_MatrixRepresentation]]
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
