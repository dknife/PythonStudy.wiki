To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)

## Basics

### Basic Programming with List, for, if and class

[[View Code|Code_PyBasicListForIfClass]]


### Generator

[[View Code|Code_PyBasicGenerator]]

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

[[View Code|Code_PyBasicListComprehension]]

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

[[View Code|Code_PyBasicMultiArgs]]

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

[[View Code|Code_PyBasicSet]]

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

[[View Code|Code_PyBasicSerialize]]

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



