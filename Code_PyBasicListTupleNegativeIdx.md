Back to [Python Basics](https://github.com/dknife/PythonStudy/wiki/PythonStudy_Basic)

``` python

list = []
list.append('a')
list.append('b')
list.append('c')

tuple = (1,2,3)

print(list, tuple)

# negative index
# -1 : the last element

print(list[-1])
print(tuple[-2])

print(list[0:2])
print(list[0:-2])

for idx, itm in enumerate(list) :
    print(idx, ":", itm)

for idx, itm in enumerate(tuple):
    print(idx, ":", itm)
```
```
---------------- 결과 -------------------
['a', 'b', 'c'] (1, 2, 3)
c
2
['a', 'b']
['a']
0 : a
1 : b
2 : c
0 : 1
1 : 2
2 : 3
```
