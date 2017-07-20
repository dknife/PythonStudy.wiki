<h3><a href="https://github.com/dknife/PythonStudy/wiki/PythonStudy_matplotlib" >Back to matplotlib study home</a></h3>


``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Harmonic Oscillation of Spring-Damper
# -----------------------------------------------------------------------------

# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib.patches import Polygon
from matplotlib.collections import PatchCollection


matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)

P = np.array([[0.0,15.0],[-1.0,15.0-np.sqrt(3.0)],[9.0,15.0-np.sqrt(3.0)]])
V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
S = np.array([[0,1], [1,2], [2,0]])
F = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
l0 = distance(P[0], P[1])

k = 100000000000.0
d = 0.5
g = np.array([0,-9.8])
scat = plt.scatter(P[:, 0], P[:, 1])

polygon = Polygon([P[0], P[1], P[2]], closed = True)
patch=ax.add_patch(polygon)

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag
    P = np.array([[0.0, 15.0], [-1.0, 15.0 - np.sqrt(3.0)], [9.0, 15.0 - np.sqrt(3.0)]])
    V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
    startFlag = False

def update(frame) :
    global P, S, F, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,
    h = 0.001

    for i in range(3):
        F[i] = [0,0]

    for i in range(3):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        m1 = 1.0;
        m2 = 1.0;
        omega1 = k/m1
        omega2 = k/m2
        omega = np.sqrt(omega1 + omega2)

        vr = V[b]-V[a]
        deform = l - l0
        ab = (P[b] - P[a])
        abBar = ab / l
        dldt = np.dot(ab, vr)/l

        alpha = d*k/(2.0*np.sqrt(k*(m1+m2)))
        A = np.sqrt(deform*deform + dldt*dldt*(m1+m2)/(k*(m1+m2)))
        dDA = 0.0
        arcsine = 0.0
        if A != 0.0 :
            dDA = deform/A;
            arcsine = np.arcsin(dDA)
        if deform>0 and dldt < 0 :
            arcsine = np.pi - arcsine

        if deform<=0 :
            if dldt > 0 :
                arcsine = 2.0 * np.pi + arcsine
            else :
                arcsine = np.pi - arcsine

        t = arcsine
        T0 = t / omega
        T1 = T0 + h
        exp_kdt0 = np.exp(-alpha*T0)
        exp_kdh = np.exp(-alpha*h*omega)
        coeff = 0.5 * A * k / (omega*omega + d*d)
        swt = np.sin(omega*T0)
        cwt = np.cos(omega*T0)
        swh = np.sin(omega*h)
        cwh = np.cos(omega*h)

        f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(d*cwh-omega*swh) - d) + cwt*(exp_kdh*(d*swh + omega*cwh) - omega) )
        F[a] += (f/h)*abBar;
        F[b] -= (f/h)*abBar;

    for i in range(3):
        if i > -1 :
            V[i] += g*h + F[i]*h
    for i in range(3):
        P[i] += V[i]

    # collision
    e = 0.0;
    for i in range(3):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)
    polygon.set_xy(P)
    patch = ax.add_patch(polygon)
    return scat, patch

plt.grid(True)

startBox = plt.axes([0.1, 0.9, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.2, 0.9, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, interval = 10, blit=True)
plt.show()

```

### 0721C version home
``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib.patches import Polygon
from matplotlib.collections import PatchCollection


matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)
nW = 10
nH = 8
nP = nW * nH
nS = (nW-1)*nH + (nH-1)*nW + (nW-1)*(nH-1)*2
wLen = 1.0

P = np.zeros((nP,2))
S = np.zeros((nS,2), dtype=np.int)
V = np.zeros((nP,2))
F = np.zeros((nP,2))
tempF = np.zeros((nP,2))

def SetVertices(nw, nh, width) :
    idx = 0
    for i in range(nw):
        for j in range(nh):
            P[idx]=[i*width-5,15.0-j*width+i]
            idx+=1

def SetSprings(nw, nh) :
    for i in range((nw-1)*nh) :
        r = i//(nw-1)
        c = i%(nw-1)
        idx = c*nh+r
        S[i] = [idx, idx+nh]
    for i in range((nh-1)*nw) :
        c = i//(nh-1)
        r = i%(nh-1)
        idx = c*nh+r
        S[i+(nw-1)*nh] = [idx, idx+1]
    for i in range(0, (nw-1)*(nh-1)*2, 2):
        halfI = i/2
        r = halfI//(nw - 1)
        c = halfI %(nw - 1)
        idx = c * nh + r
        S[i + (nw - 1) * nh + (nh - 1) * nw]     = [idx, idx + 1 + nh]
        S[i + (nw - 1) * nh + (nh - 1) * nw + 1] = [idx + 1, idx + nh]


SetVertices(nW, nH, wLen)
SetSprings(nW, nH)


l0 = []

for i in range(nS):
    a = S[i][0]
    b = S[i][1]
    l0.append(distance(P[a], P[b]))

k = 100000000.0
#k = 4000.0
d = 0.1
g = np.array([0,-9.8])
h = 0.03
m1 = 1.01
m2 = 1.01
omega = np.sqrt(k * (m1 + m2) / (m1*m2)) * np.sqrt(1 - d * d * (m1 + m2) / (2.0 * k * (m1 * m2)))
alpha = d*(m1+m2)/(2.0*(m1*m2))

scale = 8.123456789
iter = int(h // (np.pi *scale / omega)) + 1
h = np.pi*scale / omega
print (h)
criticalInterval = np.pi/omega




scat = plt.scatter(P[:, 0], P[:, 1])

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag
    P = np.array([[0.0, 15.0], [-1.0, 15.0 - np.sqrt(3.0)], [9.0, 15.0 - np.sqrt(3.0)], [0.0, 15.0 - np.sqrt(3.0) * 2.0]])
    V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
    startFlag = False

def update(frame) :
    global P, S, F, tempF, h, m1, m2, omega, alpha, iter, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,

    #if h > np.pi * 0.5 / omega:
    #    h = np.pi * 0.4 / omega


    print (iter)
    for iteration in range(iter):
        for i in range(nP):
            tempF[i] = F[i]
            F[i] = [0,0]


        for i in range(nS):  # for every spring
            a = S[i][0]
            b = S[i][1]
            l = distance(P[a], P[b])


            vr = V[b]-V[a]
            deform = l - l0[i]
            ab = (P[b] - P[a])
            if l>0.0:
                abBar = ab / l
                dldt = np.dot(ab, vr)/l
            else :
                abBar = np.array([1.0, 0.0])
                dldt = 0.0


            A = np.sqrt(deform*deform + 2.0*(m1*m2)*dldt*dldt/(k*(m1+m2)))
            dDA = 0.0
            arcsine = 0.0
            if A != 0.0 :
                dDA = deform/A;
                arcsine = np.arcsin(dDA)
            if deform>0 and dldt < 0 :
                arcsine = np.pi - arcsine

            if deform<=0 :
                if dldt > 0 :
                    arcsine = 2.0 * np.pi + arcsine
                else :
                    arcsine = np.pi - arcsine

            t = arcsine
            T0 = t / omega
            exp_kdt0 = np.exp(-alpha*T0)
            exp_kdh = np.exp(-alpha*h)
            coeff = 0.5 * A * k / ((m1+m2)*(omega*omega + alpha*alpha))    # int f / m = dV
            swt = np.sin(omega*T0)
            cwt = np.cos(omega*T0)
            swh = np.sin(omega*h)
            cwh = np.cos(omega*h)

            f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(alpha*cwh-omega*swh) - alpha) + cwt*(exp_kdh*(alpha*swh + omega*cwh) - omega) )
            F[a] += (f*m2/(m1+m2))*abBar
            F[b] -= (f*m1/(m1+m2))*abBar


        for i in range(nP):
            tempV = V[i]
            if i > -1 :
                tempP = P[i]
                V[i] += g*h + (F[i]) *0.5
                P[i] += V[i]*h
        # collision
        e = 0.0;
        for i in range(nP):
            if P[i][1] < 0:
                P[i][1] -= (1.0+e)*P[i][1]
                if V[i][1] < 0:
                    V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch

def updateE(frame) :
    global P, S, F, l0, k, h, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,

    for iteration in range(iter) :
        for i in range(nP):
            F[i] = [0,0]

        for i in range(nS):  # for every spring
            a = S[i][0]
            b = S[i][1]
            l = distance(P[a], P[b])
            m1 = 1.0;
            m2 = 1.0;


            vr = V[b]-V[a]
            deform = l - l0[i]
            ab = (P[b] - P[a])
            if l>0.0:
                abBar = ab / l
            else :
                abBar = np.array([1.0, 0.0])

            F[a] += k*deform*abBar;
            F[b] -= k*deform*abBar;

        for i in range(nP):
            if i > -1 :
                V[i] += g*h + F[i]*h
                P[i] += V[i]*h

        print(h)
        # collision
        e = 0.0;
        for i in range(nP):
            if P[i][1] < 0:
                P[i][1] -= (1.0+e)*P[i][1]
                if V[i][1] < 0:
                    V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch
plt.grid(True)

plt.title("Young-Min's Stiff Harmonic Oscillator")
plt.text(-9, 16, r'$\kappa_s$ = ' + str(k))
plt.text(-9, 15, r'$\omega_d$ = ' + str(omega))
plt.text(-9, 14, r'$\alpha$ = ' + str(alpha))
plt.text(-9, 13, r'$\kappa_d$ = ' + str(d))
plt.text(-9, 12, r'$mass$ = ' + str(m1))
plt.text( 3, 15, r'$Ae^{-\alpha t} \sin {\omega_{d} t}$ ')
plt.text( 3, 14, r'$h_{c}$ = ' + str(criticalInterval))
plt.text( 3, 13, r'$h$ = ' + str(h))
plt.text( 3, 12, r'$\frac{h}{h_c}$ = ' + str(h/criticalInterval))

startBox = plt.axes([0.2, 0.8, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.3, 0.8, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, interval = 10, frames = 2000, blit=False)
#animation.save('triangle.mp4', writer="ffmpeg")

plt.show()
```
### 0721B version home
``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib.patches import Polygon
from matplotlib.collections import PatchCollection


matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)
nW = 10
nH = 8
nP = nW * nH
nS = (nW-1)*nH + (nH-1)*nW + (nW-1)*(nH-1)*2
wLen = 1.0

P = np.zeros((nP,2))
S = np.zeros((nS,2), dtype=np.int)
V = np.zeros((nP,2))
F = np.zeros((nP,2))
tempF = np.zeros((nP,2))

def SetVertices(nw, nh, width) :
    idx = 0
    for i in range(nw):
        for j in range(nh):
            P[idx]=[i*width-5,15.0-j*width+i]
            idx+=1

def SetSprings(nw, nh) :
    for i in range((nw-1)*nh) :
        r = i//(nw-1)
        c = i%(nw-1)
        idx = c*nh+r
        S[i] = [idx, idx+nh]
    for i in range((nh-1)*nw) :
        c = i//(nh-1)
        r = i%(nh-1)
        idx = c*nh+r
        S[i+(nw-1)*nh] = [idx, idx+1]
    for i in range(0, (nw-1)*(nh-1)*2, 2):
        halfI = i/2
        r = halfI//(nw - 1)
        c = halfI %(nw - 1)
        idx = c * nh + r
        S[i + (nw - 1) * nh + (nh - 1) * nw]     = [idx, idx + 1 + nh]
        S[i + (nw - 1) * nh + (nh - 1) * nw + 1] = [idx + 1, idx + nh]


SetVertices(nW, nH, wLen)
SetSprings(nW, nH)


l0 = []

for i in range(nS):
    a = S[i][0]
    b = S[i][1]
    l0.append(distance(P[a], P[b]))

k = 100000000.0
#k = 4000.0
d = 0.1
g = np.array([0,-9.8])
h = 0.03
m1 = 5.01
m2 = 5.01
omega = np.sqrt(k * (m1 + m2) / (m1*m2)) * np.sqrt(1 - d * d * (m1 + m2) / (2.0 * k * (m1 * m2)))
alpha = d*(m1+m2)/(2.0*(m1*m2))
iter = int(h // (np.pi *11.4 / omega)) + 1
h = h / iter
print (h)
criticalInterval = np.pi/omega




scat = plt.scatter(P[:, 0], P[:, 1])

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag
    P = np.array([[0.0, 15.0], [-1.0, 15.0 - np.sqrt(3.0)], [9.0, 15.0 - np.sqrt(3.0)], [0.0, 15.0 - np.sqrt(3.0) * 2.0]])
    V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
    startFlag = False

def update(frame) :
    global P, S, F, tempF, h, m1, m2, omega, alpha, iter, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,

    #if h > np.pi * 0.5 / omega:
    #    h = np.pi * 0.4 / omega


    print (iter)
    for iteration in range(iter):
        for i in range(nP):
            tempF[i] = F[i]
            F[i] = [0,0]


        for i in range(nS):  # for every spring
            a = S[i][0]
            b = S[i][1]
            l = distance(P[a], P[b])


            vr = V[b]-V[a]
            deform = l - l0[i]
            ab = (P[b] - P[a])
            if l>0.0:
                abBar = ab / l
                dldt = np.dot(ab, vr)/l
            else :
                abBar = np.array([1.0, 0.0])
                dldt = 0.0


            A = np.sqrt(deform*deform + 2.0*(m1*m2)*dldt*dldt/(k*(m1+m2)))
            dDA = 0.0
            arcsine = 0.0
            if A != 0.0 :
                dDA = deform/A;
                arcsine = np.arcsin(dDA)
            if deform>0 and dldt < 0 :
                arcsine = np.pi - arcsine

            if deform<=0 :
                if dldt > 0 :
                    arcsine = 2.0 * np.pi + arcsine
                else :
                    arcsine = np.pi - arcsine

            t = arcsine
            T0 = t / omega
            exp_kdt0 = np.exp(-alpha*T0)
            exp_kdh = np.exp(-alpha*h)
            coeff = 0.5 * A * k / ((m1+m2)*(omega*omega + alpha*alpha))    # int f / m = dV
            swt = np.sin(omega*T0)
            cwt = np.cos(omega*T0)
            swh = np.sin(omega*h)
            cwh = np.cos(omega*h)

            f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(alpha*cwh-omega*swh) - alpha) + cwt*(exp_kdh*(alpha*swh + omega*cwh) - omega) )
            F[a] += (f*m2/(m1+m2))*abBar
            F[b] -= (f*m1/(m1+m2))*abBar


        for i in range(nP):
            tempV = V[i]
            if i > -1 :
                tempP = P[i]
                V[i] += g*h + (F[i])*0.5
                P[i] += 0.5*(tempV+V[i])*h
        # collision
        e = 0.0;
        for i in range(nP):
            if P[i][1] < 0:
                P[i][1] -= (1.0+e)*P[i][1]
                if V[i][1] < 0:
                    V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch

def updateE(frame) :
    global P, S, F, l0, k, h, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,

    for iteration in range(iter) :
        for i in range(nP):
            F[i] = [0,0]

        for i in range(nS):  # for every spring
            a = S[i][0]
            b = S[i][1]
            l = distance(P[a], P[b])
            m1 = 1.0;
            m2 = 1.0;


            vr = V[b]-V[a]
            deform = l - l0[i]
            ab = (P[b] - P[a])
            if l>0.0:
                abBar = ab / l
            else :
                abBar = np.array([1.0, 0.0])

            F[a] += k*deform*abBar;
            F[b] -= k*deform*abBar;

        for i in range(nP):
            if i > -1 :
                V[i] += g*h + F[i]*h
                P[i] += V[i]*h

        print(h)
        # collision
        e = 0.0;
        for i in range(nP):
            if P[i][1] < 0:
                P[i][1] -= (1.0+e)*P[i][1]
                if V[i][1] < 0:
                    V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch
plt.grid(True)

plt.title("Young-Min's Stiff Harmonic Oscillator")
plt.text(-9, 16, r'$\kappa_s$ = ' + str(k))
plt.text(-9, 15, r'$\omega_d$ = ' + str(omega))
plt.text(-9, 14, r'$\alpha$ = ' + str(alpha))
plt.text(-9, 13, r'$\kappa_d$ = ' + str(d))
plt.text(-9, 12, r'$mass$ = ' + str(m1))
plt.text(-9, 11, r'$h$ = ' + str(h))
plt.text( 3, 15, r'$Ae^{-\alpha t} \sin {\omega_{d} t}$ ')
plt.text( 3, 14, r'$h_{c}$ = ' + str(criticalInterval))
startBox = plt.axes([0.2, 0.8, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.3, 0.8, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, interval = 10, frames = 2000, blit=True)
#animation.save('triangle.mp4', writer="ffmpeg")

plt.show()
```

### 0721A version home

``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib.patches import Polygon
from matplotlib.collections import PatchCollection


matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)
nW = 10
nH = 8
nP = nW * nH
nS = (nW-1)*nH + (nH-1)*nW + (nW-1)*(nH-1)*2
wLen = 1.0

P = np.zeros((nP,2))
S = np.zeros((nS,2), dtype=np.int)
V = np.zeros((nP,2))
F = np.zeros((nP,2))
tempF = np.zeros((nP,2))

def SetVertices(nw, nh, width) :
    idx = 0
    for i in range(nw):
        for j in range(nh):
            P[idx]=[i*width,15.0-j*width]
            idx+=1

def SetSprings(nw, nh) :
    for i in range((nw-1)*nh) :
        r = i//(nw-1)
        c = i%(nw-1)
        idx = c*nh+r
        S[i] = [idx, idx+nh]
    for i in range((nh-1)*nw) :
        c = i//(nh-1)
        r = i%(nh-1)
        idx = c*nh+r
        S[i+(nw-1)*nh] = [idx, idx+1]
    for i in range(0, (nw-1)*(nh-1)*2, 2):
        halfI = i/2
        r = halfI//(nw - 1)
        c = halfI %(nw - 1)
        idx = c * nh + r
        S[i + (nw - 1) * nh + (nh - 1) * nw]     = [idx, idx + 1 + nh]
        S[i + (nw - 1) * nh + (nh - 1) * nw + 1] = [idx + 1, idx + nh]


SetVertices(nW, nH, wLen)
SetSprings(nW, nH)


l0 = []

for i in range(nS):
    a = S[i][0]
    b = S[i][1]
    l0.append(distance(P[a], P[b]))

k = 50000.0
d = 0.2
g = np.array([0,-9.8])
scat = plt.scatter(P[:, 0], P[:, 1])

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag
    P = np.array([[0.0, 15.0], [-1.0, 15.0 - np.sqrt(3.0)], [9.0, 15.0 - np.sqrt(3.0)], [0.0, 15.0 - np.sqrt(3.0) * 2.0]])
    V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
    startFlag = False

def update(frame) :
    global P, S, F, tempF, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,
    h = 0.01

    for i in range(nP):
        tempF[i] = F[i]
        F[i] = [0,0]

    m1 = 1.5;
    m2 = 1.5;
    omega1 = k / m1
    omega2 = k / m2
    omega = np.sqrt(k / (m1 + m2)) * np.sqrt(1 - d * d / (4.0 * (k) * (m1 + m2)))
    if omega  > np.pi * 2.0 / h :
        omega = np.pi * 2.0 / h
    Period = np.pi * 2.0 / omega
    dt = h
    while dt > Period:
        dt -= Period

    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])


        vr = V[b]-V[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])
        if l>0.0:
            abBar = ab / l
            dldt = np.dot(ab, vr)/l
        else :
            abBar = np.array([1.0, 0.0])
            dldt = 0.0

        alpha = d/(2.0*(m1+m2))
        A = np.sqrt(deform*deform + dldt*dldt/(k))
        dDA = 0.0
        arcsine = 0.0
        if A != 0.0 :
            dDA = deform/A;
            arcsine = np.arcsin(dDA)
        if deform>0 and dldt < 0 :
            arcsine = np.pi - arcsine

        if deform<=0 :
            if dldt > 0 :
                arcsine = 2.0 * np.pi + arcsine
            else :
                arcsine = np.pi - arcsine

        t = arcsine
        T0 = t / omega
        exp_kdt0 = np.exp(-alpha*T0)
        exp_kdh = np.exp(-alpha*h)
        coeff = 0.5* A * k / ((m1+m2)*(omega*omega + alpha*alpha))
        swt = np.sin(omega*T0)
        cwt = np.cos(omega*T0)
        swh = np.sin(omega*h)
        cwh = np.cos(omega*h)

        f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(alpha*cwh-omega*swh) - alpha) + cwt*(exp_kdh*(alpha*swh + omega*cwh) - omega) )
        F[a] += (f)*abBar
        F[b] -= (f)*abBar


    for i in range(nP):
        tempV = V[i]
        if i > 0 :
            V[i] += g*h + (F[i])*dt*0.5/h
            P[i] += 0.5*(tempV+V[i])*h

    # collision
    e = 0.0;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch

def updateE(frame) :
    global P, S, F, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,
    h = 0.01

    for i in range(nP):
        F[i] = [0,0]

    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        m1 = 1.0;
        m2 = 1.0;


        vr = V[b]-V[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])
        if l>0.0:
            abBar = ab / l
        else :
            abBar = np.array([1.0, 0.0])

        F[a] += k*deform*abBar;
        F[b] -= k*deform*abBar;

    for i in range(nP):
        if i > -1 :
            V[i] += g*h + F[i]*h
            P[i] += V[i]*h

    # collision
    e = 0.0;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch
plt.grid(True)

startBox = plt.axes([0.1, 0.9, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.2, 0.9, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, interval = 10, blit=True)
#animation.save('triangle.mp4', writer="ffmpeg")
plt.show()
```

``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib.patches import Polygon
from matplotlib.collections import PatchCollection


matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)
nP = 4
nS = 6
P = np.array([[0.0,15.0],[-1.0,15.0-np.sqrt(3.0)],[9.0,15.0-np.sqrt(3.0)],[0.0,15.0-np.sqrt(3.0)*2.0]])
V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0], [0.0,0.0]])
S = np.array([[0,1], [1,2], [2,0], [1,3], [3,2], [0,3]])
F = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0], [0.0,0.0],[0.0, 0.0]])
l0 = distance(P[0], P[1])

k = 1000000000000000.0
d = 0.5
g = np.array([0,-9.8])
scat = plt.scatter(P[:, 0], P[:, 1])

#polygon1 = Polygon([P[0], P[1], P[2]], closed = True)
#polygon2 = Polygon([P[1], P[3], P[2]], closed = True)
#patch=ax.add_patch(polygon1)
#patch=ax.add_patch(polygon2)

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag
    P = np.array([[0.0, 15.0], [-1.0, 15.0 - np.sqrt(3.0)], [9.0, 15.0 - np.sqrt(3.0)], [0.0, 15.0 - np.sqrt(3.0) * 2.0]])
    V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
    startFlag = False

def update(frame) :
    global P, S, F, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,
    h = 0.001

    for i in range(nP):
        F[i] = [0,0]

    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        m1 = 1.0;
        m2 = 1.0;
        omega1 = k/m1
        omega2 = k/m2
        omega = np.sqrt(omega1 + omega2)

        vr = V[b]-V[a]
        deform = l - l0
        ab = (P[b] - P[a])
        abBar = ab / l
        dldt = np.dot(ab, vr)/l

        alpha = d*np.sqrt(k)/(2.0*np.sqrt((m1+m2)))
        A = np.sqrt(deform*deform + dldt*dldt*(m1+m2)/(k*(m1+m2)))
        dDA = 0.0
        arcsine = 0.0
        if A != 0.0 :
            dDA = deform/A;
            arcsine = np.arcsin(dDA)
        if deform>0 and dldt < 0 :
            arcsine = np.pi - arcsine

        if deform<=0 :
            if dldt > 0 :
                arcsine = 2.0 * np.pi + arcsine
            else :
                arcsine = np.pi - arcsine

        t = arcsine
        T0 = t / omega
        T1 = T0 + h
        exp_kdt0 = np.exp(-alpha*T0)
        exp_kdh = np.exp(-alpha*h*omega)
        coeff = 0.5 * A * k / (omega*omega + d*d)
        swt = np.sin(omega*T0)
        cwt = np.cos(omega*T0)
        swh = np.sin(omega*h)
        cwh = np.cos(omega*h)

        f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(d*cwh-omega*swh) - d) + cwt*(exp_kdh*(d*swh + omega*cwh) - omega) )
        F[a] += (f/h)*abBar;
        F[b] -= (f/h)*abBar;

    for i in range(nP):
        if i > -1 :
            V[i] += g*h + F[i]*h
    for i in range(nP):
        P[i] += V[i]

    # collision
    e = 0.0;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch

plt.grid(True)

startBox = plt.axes([0.1, 0.9, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.2, 0.9, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, interval = 10, blit=True)
#animation.save('triangle.mp4', writer="ffmpeg")
plt.show()
```


### version 0718
``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib import collections as mc

matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)

nW = 8
nH = 8
nP = nW * nH
nS = (nW-1)*nH + (nH-1)*nW + (nW-1)*(nH-1)*2
wLen = 1.0
h = 0.01
k = 20000.0
d = 0.2
mass = 0.5

g = np.array([0,-9.8])

P = np.zeros((nP,2))
S = np.zeros((nS,2), dtype=np.int)
Vs = np.zeros((nP,2))
Vx = np.zeros((nP,2))
Fs = np.zeros((nP,2))
Fx = np.zeros((nP,2))
dX = np.zeros((nP,2))

def SetVertices(nw, nh, width) :
    idx = 0
    for i in range(nw):
        for j in range(nh):
            P[idx]=[i*width,15.0-j*width]
            idx+=1

def SetSprings(nw, nh) :
    for i in range((nw-1)*nh) :
        r = i//(nw-1)
        c = i%(nw-1)
        idx = c*nh+r
        S[i] = [idx, idx+nh]
    for i in range((nh-1)*nw) :
        c = i//(nh-1)
        r = i%(nh-1)
        idx = c*nh+r
        S[i+(nw-1)*nh] = [idx, idx+1]
    for i in range(0, (nw-1)*(nh-1)*2, 2):
        halfI = i/2
        r = halfI//(nw - 1)
        c = halfI %(nw - 1)
        idx = c * nh + r
        S[i + (nw - 1) * nh + (nh - 1) * nw]     = [idx, idx + 1 + nh]
        S[i + (nw - 1) * nh + (nh - 1) * nw + 1] = [idx + 1, idx + nh]


SetVertices(nW, nH, wLen)
SetSprings(nW, nH)

l0 = []

for i in range(nS):
    a = S[i][0]
    b = S[i][1]
    l0.append(distance(P[a], P[b]))


scat = plt.scatter(P[:, 0], P[:, 1])

#polygon1 = Polygon([P[0], P[1], P[2]], closed = True)
#polygon2 = Polygon([P[1], P[3], P[2]], closed = True)
#patch=ax.add_patch(polygon1)
#patch=ax.add_patch(polygon2)

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def getTime(deformation, deriv_deform, frequency, amplitude) :
    arcsine = 0.0
    defPerAmp = deformation / amplitude
    if defPerAmp > 1.0 :
        defPerAmp = 1.0
    elif defPerAmp < -1.0 :
        defPerAmp = -1.0

    if amplitude != 0.0:
        arcsine = np.arcsin(defPerAmp)
    else :
        return 0.0

    if deformation > 0 and deriv_deform < 0:
        arcsine = np.pi - arcsine

    if deformation <= 0:
        if deriv_deform > 0:
            arcsine = 2.0 * np.pi + arcsine
        else:
            arcsine = np.pi - arcsine

    t = arcsine
    if frequency != 0.0 :
        return t / frequency
    else :
        return 0.0

def getPhi(alpha, omega, A, k, T0, h) :
    exp_kdt0 = np.exp(-alpha * T0)
    exp_kdh = np.exp(-alpha * h)
    coeff =  A * k / ((omega * omega + alpha * alpha))  # 0.5 should be inverse proportional to mass
    swt = np.sin(omega * T0)
    cwt = np.cos(omega * T0)
    swh = np.sin(omega * h)
    cwh = np.cos(omega * h)

    f = -coeff * exp_kdt0 * (swt * (exp_kdh * (alpha * cwh - omega * swh) - alpha)
                             + cwt * (exp_kdh * (alpha * swh + omega * cwh) - omega))
    return f

def getPhi2(alpha, omega, A, k, T0, h) :
    exp_kdt0 = np.exp(-alpha * T0)
    exp_kdh = np.exp(-alpha * h)
    swt = np.sin(omega * T0)
    cwt = np.cos(omega * T0)
    swh = np.sin(omega * h)
    cwh = np.cos(omega * h)

    return A * exp_kdt0 * ( exp_kdh *(swt*cwh+cwt*swh) - swt)

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag, nW, nH, wLen
    SetVertices(nW, nH, wLen)
    SetSprings(nW, nH)
    startFlag = False

def update(frame) :
    global P, S, Fs, Fx, Vs, Vx, l0, k, d, startFlag

    if startFlag is False:
        scat.set_offsets(P)
        return scat,

    omega = (k / mass - (d ** 2.0) / (4.0 * mass ** 2.0)) ** 0.5
    alpha = d *  (k**0.5) / (2.0*mass)

    for i in range(nP):
        Fs[i] = [0,0]
        Fx[i] = [0,0]
        dX[i] = [0,0]


    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])

        vr = Vx[b]-Vx[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])
        if l > 0.0 :
            abBar = ab / l
            dldt = np.dot(ab, vr)/l
        else :
            abBar = np.array([1.0, 0.0])
            dldt = 0.0

        #alpha = d*k/(2.0*np.sqrt(k*(m1+m2))) ################### should be clearly explained

        A = (deform * deform + dldt * dldt * mass / (2.0*k))**0.5

        T0 = getTime(deform, dldt, omega, A)


        #print(deform, dldt, omega1, A1)
        #print(deform, dldt, omega2, A2)
        #print(T01, T02)
        phi = getPhi(alpha, omega, A, k, T0, h)/mass
        Fs[a] += (phi)*abBar
        #Fx[a] += d*vr
        Fs[b] -= (phi)*abBar
        #Fx[b] -= d*vr
        phi2 = getPhi2(alpha, omega, A, k, T0, h)
        dX[a] -= phi2*abBar/4
        dX[b] += phi2*abBar/4
    for i in range(nP):
        if i != -1: # and i != nH*(nW-1) :
            temp = Vs[i]
            Vs[i] += Fs[i]
            Vx[i] += Fx[i]*h/mass + g*h
            pPos = P[i]
            P[i] += dX[i] + Vx[i] * h
            Vx[i] = (P[i]-pPos-0.5*(temp+Vs[i])*h)/h

    for i in range(nP):
        temp = P[i]

        #Vx[i] += Vs[i]

    # collision
    e = 0.1;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if Vx[i][1] < 0:
                Vx[i][1] -= (1.0 + e) * Vx[i][1]

    scat.set_offsets(P)
    return scat,

def updateEuler(frame) :
    global P, S, Fx, Vx, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,


    for i in range(nP):
        Fx[i] = [0,0]

    for i in range(nS):
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        vr = Vx[b]-Vx[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])/l
        Fx[a] += (k*deform)*ab + d*vr;
        Fx[b] -= (k*deform)*ab + d*vr;

    for i in range(nP):
        if i != -1:  # and i != nH*(nW-1) :
            Vx[i] += g*h + Fx[i]*h/mass
    for i in range(nP):
        P[i] += Vx[i]*h

    # collision
    e = 0.1;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if Vx[i][1] < 0:
                Vx[i][1] -= (1.0 + e) * Vx[i][1]

    scat.set_offsets(P)
    return scat,

plt.grid(True)

startBox = plt.axes([0.1, 0.9, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.2, 0.9, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, frames=1000, interval = 30, blit=True)
#animation.save('triangle.mp4', writer="ffmpeg")
plt.show()
```

### version 0717
``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib import collections as mc

matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)

nW = 10
nH = 8
nP = nW * nH
nS = (nW-1)*nH + (nH-1)*nW + (nW-1)*(nH-1)*2
wLen = 1.0

P = np.zeros((nP,2))
S = np.zeros((nS,2), dtype=np.int)
V = np.zeros((nP,2))
F = np.zeros((nP,2))

def SetVertices(nw, nh, width) :
    idx = 0
    for i in range(nw):
        for j in range(nh):
            P[idx]=[i*width,15.0-j*width]
            idx+=1

def SetSprings(nw, nh) :
    for i in range((nw-1)*nh) :
        r = i//(nw-1)
        c = i%(nw-1)
        idx = c*nh+r
        S[i] = [idx, idx+nh]
    for i in range((nh-1)*nw) :
        c = i//(nh-1)
        r = i%(nh-1)
        idx = c*nh+r
        S[i+(nw-1)*nh] = [idx, idx+1]
    for i in range(0, (nw-1)*(nh-1)*2, 2):
        halfI = i/2
        r = halfI//(nw - 1)
        c = halfI %(nw - 1)
        idx = c * nh + r
        S[i + (nw - 1) * nh + (nh - 1) * nw]     = [idx, idx + 1 + nh]
        S[i + (nw - 1) * nh + (nh - 1) * nw + 1] = [idx + 1, idx + nh]


SetVertices(nW, nH, wLen)
SetSprings(nW, nH)

l0 = []

for i in range(nS):
    a = S[i][0]
    b = S[i][1]
    l0.append(distance(P[a], P[b]))

k = 2000.0
d = 0.2
g = np.array([0,-9.8])
scat = plt.scatter(P[:, 0], P[:, 1])

#polygon1 = Polygon([P[0], P[1], P[2]], closed = True)
#polygon2 = Polygon([P[1], P[3], P[2]], closed = True)
#patch=ax.add_patch(polygon1)
#patch=ax.add_patch(polygon2)

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag, nW, nH, wLen
    SetVertices(nW, nH, wLen)
    SetSprings(nW, nH)
    startFlag = False

def update(frame) :
    global P, S, F, l0, k, d, startFlag
    h = 0.01

    if startFlag is False:
        scat.set_offsets(P)
        return scat,


    for i in range(nP):
        F[i] = [0,0]

    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        m1 = 0.5;
        m2 = 0.5;
        omega1 = k/m1
        omega2 = k/m2
        omega = np.sqrt(omega1 + omega2) #* np.sqrt(1-d*d/(4.0*(k)*(m1+m2)))

        vr = V[b]-V[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])
        if l > 0.0 :
            abBar = ab / l
            dldt = np.dot(ab, vr)/l
        else :
            abBar = np.array([1.0, 0.0])
            dldt = 0.0

        #alpha = d*k/(2.0*np.sqrt(k*(m1+m2))) ################### should be clearly explained
        alpha = d/ 2.0*(m1+m2)  # /(2.0*np.sqrt(k*(m1+m2))) ################### should be clearly explained
        A = np.sqrt(deform*deform + dldt*dldt*(m1*m2)/(k*(m1+m2)))

        dDA = 0.0
        arcsine = 0.0
        if A != 0.0 :
            arcsine = np.arcsin(deform/A)

        if deform>0 and dldt < 0 :
            arcsine = np.pi - arcsine

        if deform<=0 :
            if dldt > 0 :
                arcsine = 2.0 * np.pi + arcsine
            else :
                arcsine = np.pi - arcsine

        t = arcsine
        T0 = t/omega
        exp_kdt0 = np.exp(-alpha*T0)
        exp_kdh = np.exp(-alpha*h)
        coeff =  0.5 * A * k / ((omega*omega + alpha*alpha)) # 0.5 should be inverse proportional to mass
        swt = np.sin(omega*T0)
        cwt = np.cos(omega*T0)
        swh = np.sin(omega*h)
        cwh = np.cos(omega*h)

        f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(alpha*cwh-omega*swh) - alpha) + cwt*(exp_kdh*(alpha*swh + omega*cwh) - omega) )
        F[a] += (f/m1)*abBar;
        F[b] -= (f/m2)*abBar;

    for i in range(nP):
        if i != 0: #and i != nH*(nW-1) :
            vPrev = V[i];
            V[i] +=  F[i] + g*h
            P[i] += V[i]*h

    # collision
    e = 0.0;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)
    return scat,

plt.grid(True)

startBox = plt.axes([0.1, 0.9, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.2, 0.9, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, frames=1000, interval = 30, blit=True)
#animation.save('triangle.mp4', writer="ffmpeg")
plt.show()
```

### version 0716
``` python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib import collections as mc

matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)

nW = 10
nH = 8
nP = nW * nH
nS = (nW-1)*nH + (nH-1)*nW + (nW-1)*(nH-1)*2
wLen = 1.0

P = np.zeros((nP,2))
S = np.zeros((nS,2), dtype=np.int)
V = np.zeros((nP,2))
F = np.zeros((nP,2))

def SetVertices(nw, nh, width) :
    idx = 0
    for i in range(nw):
        for j in range(nh):
            P[idx]=[i*width,15.0-j*width]
            idx+=1

def SetSprings(nw, nh) :
    for i in range((nw-1)*nh) :
        r = i//(nw-1)
        c = i%(nw-1)
        idx = c*nh+r
        S[i] = [idx, idx+nh]
    for i in range((nh-1)*nw) :
        c = i//(nh-1)
        r = i%(nh-1)
        idx = c*nh+r
        S[i+(nw-1)*nh] = [idx, idx+1]
    for i in range(0, (nw-1)*(nh-1)*2, 2):
        halfI = i/2
        r = halfI//(nw - 1)
        c = halfI %(nw - 1)
        idx = c * nh + r
        S[i + (nw - 1) * nh + (nh - 1) * nw]     = [idx, idx + 1 + nh]
        S[i + (nw - 1) * nh + (nh - 1) * nw + 1] = [idx + 1, idx + nh]


SetVertices(nW, nH, wLen)
SetSprings(nW, nH)

l0 = []

for i in range(nS):
    a = S[i][0]
    b = S[i][1]
    l0.append(distance(P[a], P[b]))

k = 12500.0
d = 0.5
g = np.array([0,-9.8])
scat = plt.scatter(P[:, 0], P[:, 1])

#polygon1 = Polygon([P[0], P[1], P[2]], closed = True)
#polygon2 = Polygon([P[1], P[3], P[2]], closed = True)
#patch=ax.add_patch(polygon1)
#patch=ax.add_patch(polygon2)

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag, nW, nH, wLen
    SetVertices(nW, nH, wLen)
    SetSprings(nW, nH)
    startFlag = False

def update(frame) :
    global P, S, F, l0, k, d, startFlag
    h = 0.01

    if startFlag is False:
        scat.set_offsets(P)
        return scat,


    for i in range(nP):
        F[i] = [0,0]

    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        m1 = 1.05;
        m2 = 1.05;
        omega1 = k/m1
        omega2 = k/m2
        omega = np.sqrt(omega1 + omega2)

        vr = V[b]-V[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])
        if l > 0.0 :
            abBar = ab / l
            dldt = np.dot(ab, vr)/l
        else :
            abBar = np.array([1.0, 0.0])
            dldt = 0.0

        alpha = d*np.sqrt(k*(m1+m2)) #/(2.0*np.sqrt(k*(m1+m2))) ################### should be clearly explained
        A = np.sqrt(deform*deform + dldt*dldt*(m1*m2)/(k*(m1+m2)))
        dDA = 0.0
        arcsine = 0.0
        if A != 0.0 :
            arcsine = np.arcsin(deform/A)

        if deform>0 and dldt < 0 :
            arcsine = np.pi - arcsine

        if deform<=0 :
            if dldt > 0 :
                arcsine = 2.0 * np.pi + arcsine
            else :
                arcsine = np.pi - arcsine

        t = arcsine
        T0 = t / omega
        T1 = T0 + h
        exp_kdt0 = np.exp(-alpha*T0)
        exp_kdh = np.exp(-alpha*h)
        coeff =  0.5 * A * k / ((omega*omega + alpha*alpha)) # 0.5 should be inverse proportional to mass
        swt = np.sin(omega*T0)
        cwt = np.cos(omega*T0)
        swh = np.sin(omega*h)
        cwh = np.cos(omega*h)

        f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(alpha*cwh-omega*swh) - alpha) + cwt*(exp_kdh*(alpha*swh + omega*cwh) - omega) )
        F[a] += (f/h)*abBar;
        F[b] -= (f/h)*abBar;

    for i in range(nP):
        if i != -1: #0 and i != nH*(nW-1) :
            V[i] +=  F[i]*h + g*h
    for i in range(nP):
        P[i] += V[i]*h

    # collision
    e = 0.0;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)
    return scat,

plt.grid(True)

startBox = plt.axes([0.1, 0.9, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.2, 0.9, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, frames=1000, interval = 30, blit=True)
#animation.save('triangle.mp4', writer="ffmpeg")
plt.show()
```

### 0718Office
```python
# -----------------------------------------------------------------------------
# 2017, Young-Min Kang. All Rights Reserved.
# Euler simulation of Spring-Damper
# -----------------------------------------------------------------------------

import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from matplotlib.widgets import Button
from matplotlib.patches import Polygon
from matplotlib.collections import PatchCollection


matplotlib.rcParams['toolbar'] = 'None'

fig, ax = plt.subplots()

def distance(a, b) :
    lx = a[0] - b[0]
    ly = a[1] - b[1]
    return np.sqrt(lx*lx+ly*ly)
nW = 10
nH = 8
nP = nW * nH
nS = (nW-1)*nH + (nH-1)*nW + (nW-1)*(nH-1)*2
wLen = 1.0

P = np.zeros((nP,2))
S = np.zeros((nS,2), dtype=np.int)
V = np.zeros((nP,2))
F = np.zeros((nP,2))

def SetVertices(nw, nh, width) :
    idx = 0
    for i in range(nw):
        for j in range(nh):
            P[idx]=[i*width,15.0-j*width]
            idx+=1

def SetSprings(nw, nh) :
    for i in range((nw-1)*nh) :
        r = i//(nw-1)
        c = i%(nw-1)
        idx = c*nh+r
        S[i] = [idx, idx+nh]
    for i in range((nh-1)*nw) :
        c = i//(nh-1)
        r = i%(nh-1)
        idx = c*nh+r
        S[i+(nw-1)*nh] = [idx, idx+1]
    for i in range(0, (nw-1)*(nh-1)*2, 2):
        halfI = i/2
        r = halfI//(nw - 1)
        c = halfI %(nw - 1)
        idx = c * nh + r
        S[i + (nw - 1) * nh + (nh - 1) * nw]     = [idx, idx + 1 + nh]
        S[i + (nw - 1) * nh + (nh - 1) * nw + 1] = [idx + 1, idx + nh]


SetVertices(nW, nH, wLen)
SetSprings(nW, nH)


l0 = []

for i in range(nS):
    a = S[i][0]
    b = S[i][1]
    l0.append(distance(P[a], P[b]))

k = 11000.0
d = 0.2
g = np.array([0,-9.8])
scat = plt.scatter(P[:, 0], P[:, 1])

plt.xlim(-10,10)
plt.ylim(0,20)

startFlag = True

def start(event) :
    global startFlag
    startFlag = True

def reset(event) :
    global P, V, startFlag
    P = np.array([[0.0, 15.0], [-1.0, 15.0 - np.sqrt(3.0)], [9.0, 15.0 - np.sqrt(3.0)], [0.0, 15.0 - np.sqrt(3.0) * 2.0]])
    V = np.array([[0.0, 0.0], [0.0, 0.0], [0.0, 0.0], [0.0, 0.0]])
    startFlag = False

def update(frame) :
    global P, S, F, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,
    h = 0.01

    for i in range(nP):
        F[i] = [0,0]

    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        m1 = 1.0;
        m2 = 1.0;
        omega1 = k/m1
        omega2 = k/m2
        omega = np.sqrt(omega1 + omega2) * np.sqrt(1-d*d/(4.0*(k)*(m1+m2)))

        vr = V[b]-V[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])
        if l>0.0:
            abBar = ab / l
            dldt = np.dot(ab, vr)/l
        else :
            abBar = np.array([1.0, 0.0])
            dldt = 0.0

        alpha = d/(2.0*(m1+m2))
        A = np.sqrt(deform*deform + dldt*dldt*(m1+m2)/(k*(m1+m2)))
        dDA = 0.0
        arcsine = 0.0
        if A != 0.0 :
            dDA = deform/A;
            arcsine = np.arcsin(dDA)
        if deform>0 and dldt < 0 :
            arcsine = np.pi - arcsine

        if deform<=0 :
            if dldt > 0 :
                arcsine = 2.0 * np.pi + arcsine
            else :
                arcsine = np.pi - arcsine

        t = arcsine
        T0 = t / omega
        T1 = T0 + h
        exp_kdt0 = np.exp(-alpha*T0)
        exp_kdh = np.exp(-alpha*h*omega)
        coeff = 0.5 * A * k / ((m1+m2)*(omega*omega + d*d))
        swt = np.sin(omega*T0)
        cwt = np.cos(omega*T0)
        swh = np.sin(omega*h)
        cwh = np.cos(omega*h)

        f = -coeff*exp_kdt0 * ( swt*(exp_kdh*(d*cwh-omega*swh) - d) + cwt*(exp_kdh*(d*swh + omega*cwh) - omega) )
        F[a] += (f/m1)*abBar;
        F[b] -= (f/m2)*abBar;

    for i in range(nP):
        if i > -1 :
            temp = V[i]
            V[i] += g*h + F[i]
            P[i] += 0.5*(temp+V[i])*h

    # collision
    e = 0.0;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch

def updateE(frame) :
    global P, S, F, l0, k, d, startFlag
    if startFlag is False:
        scat.set_offsets(P)
        return scat,
    h = 0.01

    for i in range(nP):
        F[i] = [0,0]

    for i in range(nS):  # for every spring
        a = S[i][0]
        b = S[i][1]
        l = distance(P[a], P[b])
        m1 = 1.0;
        m2 = 1.0;


        vr = V[b]-V[a]
        deform = l - l0[i]
        ab = (P[b] - P[a])
        if l>0.0:
            abBar = ab / l
        else :
            abBar = np.array([1.0, 0.0])

        F[a] += k*deform*abBar;
        F[b] -= k*deform*abBar;

    for i in range(nP):
        if i > -1 :
            temp = V[i]
            V[i] += g*h + F[i]*h
            P[i] += 0.5*(temp+V[i])*h

    # collision
    e = 0.0;
    for i in range(nP):
        if P[i][1] < 0:
            P[i][1] -= (1.0+e)*P[i][1]
            if V[i][1] < 0:
                V[i][1] -= (1.0 + e) * V[i][1]

    scat.set_offsets(P)

    return scat, #patch
plt.grid(True)

startBox = plt.axes([0.1, 0.9, 0.1, 0.05])
bStart = Button(startBox, 'Start')
bStart.on_clicked(start)

resetBox = plt.axes([0.2, 0.9, 0.1, 0.05])
bReset = Button(resetBox, 'Reset')
bReset.on_clicked(reset)

animation = FuncAnimation(fig, update, interval = 10, blit=True)
#animation.save('triangle.mp4', writer="ffmpeg")
plt.show()

```