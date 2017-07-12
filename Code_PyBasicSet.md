Back to [Python Basics](https://github.com/dknife/PythonStudy/wiki/PythonStudy_Basic)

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