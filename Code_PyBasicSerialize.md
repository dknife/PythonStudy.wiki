Back to [Python Basics](https://github.com/dknife/PythonStudy/wiki/PythonStudy_Basic)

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
