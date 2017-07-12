To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)

## Basics

### Basic Programming with List, for, if and class

[[Code_PyBasicListForIfClass]]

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
### Generator

[[Code_PyBasicGenerator]]

``` python
import matplotlib.pyplot as plt
import math

def sinValue(max) :
       angle = 0
       while angle < max:
              angle+= 0.01
              yield math.sin(angle)

def cosValue(max):
       angle = 0
       while angle < max:
              angle += 0.01
              yield math.acos(math.fabs(angle)/7.28)

fList = []

fList = list(sinValue(6.28))
plt.plot(fList)
fList = list(cosValue(6.28))
plt.plot(fList)
plt.show()

```

### List Comprehension

[[Code_PyBasicListComprehension]]

``` python
sentence = "the quick brown fox jumps over the lazy dog"
words = sentence.split()
word_lengths = []
for word in words:
      if word != "the":
          word_lengths.append(len(word))

#compute the length sum of words except for the word "the"
lenSum = 0
lens = [len(word) for word in words if word != 'the']
for lens in lens :
    lenSum += lens

print(words)
print(lenSum)
```

### Multiple Arguments for Functions

[[Code_PyBasicMultiArgs]]

``` python

def foo(first, second, third, *therest):
    print("First: %s" % first)
    print("Second: %s" % second)
    print("Third: %s" % third)
    print("And all the rest... %s" % list(therest))

foo("hello", "world", "!", "hah", "a", "huh", "u")

```

```
-------------

First: hello
Second: world
Third: !
And all the rest... ['hah', 'a', 'huh', 'u']
```

### Set

[[Code_PyBasicSet]]

``` python
mySet = set("my name is Eric and Eric is my name".split())

yourSet = set("your name is George Bush and Moron is your name".split())

print(mySet)
print(yourSet)
print(mySet.union(yourSet))
print(mySet)
```
```
---------------
{'Eric', 'name', 'my', 'is', 'and'}
{'name', 'George', 'Moron', 'your', 'is', 'Bush', 'and'}
{'Eric', 'name', 'George', 'Moron', 'my', 'your', 'is', 'Bush', 'and'}
{'Eric', 'name', 'my', 'is', 'and'}
```

### Serialize

[[Code_PyBasicSerialize]]

``` python
import json

# it adds the given name and salary pair to salaries_json, and return it
def add_employee(salaries_json, name, salary):
    # Add your code here
    salaries = json.loads(salaries_json)
    salaries[name] = salary
    return json.dumps(salaries)

# test code
salaries = '{"Alfred" : 300, "Jane" : 400 }'
new_salaries = add_employee(salaries, "Me", 800)
decoded_salaries = json.loads(new_salaries)
print(decoded_salaries["Alfred"])
print(decoded_salaries["Jane"])
print(decoded_salaries["Me"])
```


### Partial Function

[[Code_PyBasicPartialFunc]]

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
