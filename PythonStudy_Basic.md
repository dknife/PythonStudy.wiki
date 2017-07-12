To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)

## Basics

### Basic Programming with List, for, if and class

[[View Code|Code_PyBasicListForIfClass]]


### Generator

[[View Code|Code_PyBasicGenerator]]



### List Comprehension

[[View Code|Code_PyBasicListComprehension]]


### Multiple Arguments for Functions

[[View Code|Code_PyBasicMultiArgs]]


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



