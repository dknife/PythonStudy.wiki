Back to [Python Basics](https://github.com/dknife/PythonStudy/wiki/PythonStudy_Basic)
``` python
import numpy as np
import math
class Triangle :
    points = []

    def __init__(self):
        self.points = [[0,0,0], [0,0,0], [0,0,0]]

    def __init__(self, p1, p2, p3):
        self.points = [p1, p2, p3]

    def printData(self):
        print(self.points)

    def area(self):
        v1 = self.points[1] - self.points[0]
        v2 = self.points[2] - self.points[0]
        crossProduct = np.cross(v1, v2)
        return (math.fabs(np.linalg.norm(crossProduct)*0.5))

triangles = []
for x in range(100):
    points = [np.random.ranf([3]), np.random.ranf([3]), np.random.ranf([3])]
    triangles.append(Triangle(points[0], points[1], points[2]))


maxTriangle = triangles[0]
for tri in triangles :
    if maxTriangle.area() < tri.area() :
        maxTriangle = tri

print("Max Triangle Area: ", maxTriangle.area())
print("Max Triangle : ")
maxTriangle.printData()

```
```
---------------- 결과 -------------------
Max Triangle Area:  0.45203119067801334
Max Triangle : 
[array([ 0.07962271,  0.93018043,  0.51669086]), array([ 0.97411232,  0.37660147,  0.59766292]), array([ 0.10728288,  0.04221709,  0.98693186])]
```
