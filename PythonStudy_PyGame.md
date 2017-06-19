To [PythonStudy Home](https://github.com/dknife/PythonStudy/wiki)


### PyGame

> py -m pip install pygame




#### BouncingBall

<img src="https://github.com/dknife/PythonStudy/blob/master/PyGame/images/01BouncingBall.JPG" width=200>

``` python
import sys, pygame
pygame.init()

size = width, height = 800, 800
speed = [2, 3]
black = 0, 0, 0

screen = pygame.display.set_mode(size)

ball = pygame.image.load("ball.gif")
ballrect = ball.get_rect()

while 1:
    for event in pygame.event.get():
        if event.type == pygame.QUIT: sys.exit()

    ballrect = ballrect.move(speed)
    if ballrect.left < 0 or ballrect.right > width:
        speed[0] = -speed[0]
    if ballrect.top < 0 or ballrect.bottom > height:
        speed[1] = -speed[1]

    screen.fill(black)
    screen.blit(ball, ballrect)
    pygame.display.flip()

```
