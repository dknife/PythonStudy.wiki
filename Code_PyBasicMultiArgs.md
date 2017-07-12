Back to [Python Basics](https://github.com/dknife/PythonStudy/wiki/PythonStudy_Basic)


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