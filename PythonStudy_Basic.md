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



