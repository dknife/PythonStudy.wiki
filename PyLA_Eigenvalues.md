[Back to Linear Algebra with Python](https://github.com/dknife/PythonStudy/wiki/PythonStudy_LinearAlgebra)

### Eigenvalues

``` python

import numpy as np
from numpy import linalg as la

a = [1,1,0]
b = [0,2,1]
c = [0,0,3]

M = np.array([a,b,c])

eigenvalues = la.eigvals(M)

print(eigenvalues)

```