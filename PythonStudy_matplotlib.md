To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)


### matplotlib

> py -m pip install matplotlib

### install ffmpeg (for windows)

1. Download FFMPEG for windows
2. Unzip at proper location (i.e., D:\ffmpeg)
3. Modify your Environment Variable "Path" include the ffmpeg directory (i.e.. D:\ffmpeg)



#### Simple Bar chart

<img src="https://github.com/dknife/PythonStudy/blob/master/matplotlib/images/01Bars.JPG" width=300>
Click -> [[Code|PyMat_SimpleBar]]



### Polar Bars

<img src="https://github.com/dknife/PythonStudy/blob/master/matplotlib/images/PolarBar.JPG" width=300>
Click -> [[Code|PyMat_PolarBars]]



### Histogram

<img src="https://github.com/dknife/PythonStudy/blob/master/matplotlib/images/histogram.JPG" width=300>
Click -> [[Code|PyMat_Histogram]]



<img src="https://github.com/dknife/PythonStudy/blob/master/matplotlib/images/quick.gif" width=256>
Click -> [[Code|PyMat_ArtistAni]]

### ArtistAnimation
``` python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
N = 100
fig, ax = plt.subplots()
xdata = np.arange(0,N)
ydata = np.random.randn(N)+3

ims = []

def partition(list, s, e):
    left = s+1
    right = e
    p = list[s]
    done = False
    while not done :
        while left <= right and list[left]<=p:
            left += 1
        while list[right]>=p and right>=left:
            right -= 1
        if left > right:
            done = True
        else :
            temp = list[left]
            list[left] = list[right]
            list[right] = temp

    list[s] = list[right]
    list[right] = p
    return right


def qsort(list, start, end) :
    if start<end :
        pivot = partition(list, start, end)
        ims.append(plt.bar(xdata, ydata, color='c'))
        qsort(list, start, pivot-1)
        qsort(list, pivot+1, end)

plt.title("Quicksort with normally distributed random numbers")
qsort(ydata, 0, N-1)
#plt.bar(xdata, ydata)
im_ani = animation.ArtistAnimation(fig, ims, interval=50, repeat_delay=100, blit=True)
plt.show()

```