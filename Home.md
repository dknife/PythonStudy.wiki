[To Home](https://github.com/dknife/dknife.github.io/wiki)

Jump to 
| [Research](https://github.com/dknife/dknife.github.io/wiki/Research_Homepage) |
[Lectures](https://github.com/dknife/dknife.github.io/wiki/Lecture_Homepage) | 
[Bookmarks](https://github.com/dknife/dknife.github.io/wiki/Bookmarks_Homepage) |

## Young-Min's Python Study


### Basics

#### Generator

``` python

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

### PyGame

> py -m pip install pygame
