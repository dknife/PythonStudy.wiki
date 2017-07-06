<h3><a href="https://github.com/dknife/PythonStudy/wiki/PythonStudy_matplotlib" >Back to matplotlib study home</a></h3>


``` python
import matplotlib.pyplot as plt

import numpy as np
import matplotlib.pyplot as plt

N = 100000
x = np.linspace(0, 100, N)
y = 100 + 15*np.random.randn(N)
colors = y


plt.figure(1)
ax1 = plt.subplot(211) # 2 rows, 1 column, figure 1

plt.scatter(x, y, c=colors, cmap='cool', alpha=0.2)
ax2 = plt.subplot(212) # 2 rows, 1 column, figure 2
n, bins, patches = plt.hist(y, 100, normed=1, color='b',  alpha=0.75)
plt.grid(True)
print(n, bins, patches)


plt.show()
```

<img src="https://github.com/dknife/PythonStudy/blob/master/matplotlib/images/bubble.gif" width=256>
Click -> [[Code|PyMat_FuncAni]]

### FuncAnimation
``` python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

def bubble(list, start, end) :
    idx = start
    while idx < end :
        if list[idx] > list[idx+1]:
            t = list[idx]
            list[idx] = list[idx+1]
            list[idx+1] = t
        idx += 1

def bubbleSort(list, N) :
    nList = N-1
    while nList>0 :
        bubble(list, 0, nList)
        nList -= 1

N = 100

fig, ax = plt.subplots()
xdata = np.arange(0,N)
ydata = np.random.randn(N)+3
backup = []

for ydataElement in ydata :
    backup.append(ydataElement)

rects = plt.bar(xdata, ydata, color='c', animated = True)
plt.ylim(0,6)

def resetData(list):
    backup=np.random.randn(N)+3
    for i in range(len(backup)) :
        list[i] = backup[i]

global n
n=N

def update(frame):
    global n
    bubble(ydata, 0, n-1)
    for rect, h in zip(rects,ydata):
        rect.set_height(h)
    n-=1
    if n<1 :
        n = N
        resetData(ydata)
    print(n)
    return rects
plt.title("Bubble sort with normally distributed numbers")
ani = FuncAnimation(fig, update,  interval=1, blit=True)

plt.show()

```