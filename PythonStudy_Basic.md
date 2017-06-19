To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)

### Basics

#### Generator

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

#### List Comprehension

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
