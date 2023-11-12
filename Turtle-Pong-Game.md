<img align="middle" width="320" alt="demo two" src="https://github.com/SrimanPolusani/pong_turtle_game/blob/master/paddle_pic.png?raw=true">

# Description
It is a ping-pong game built with Turtle module. It had three objects which inherited Turtle object, namely Ball, Paddle and ScoreBoard. The code for keyboard commands is in main.py. When ball hits the paddle, it changes the sign of ball's y coordinate to create the bounce. Relocation of the paddle and ball happens after every match. Every bounce on the paddle changes the colour of ball and paddle randomly from a selected set of colours. The velocity of the ball and the movement of the paddle increases gradually

# Tools Used
* Frameworks & Modules: Turtle and Random
* Backend: Python 3

# Code
1.main.py
```Python
import random
import time
from turtle import Screen
from paddle import Paddle
from ball import Ball
from scoreboard import ScoreBoard
from ball import COLORS_LST

screen = Screen()
screen.setup(width=800, height=600)
screen.title('Pong')
screen.tracer(0)
l_paddle = Paddle((-380, 0))  # left paddle object
r_paddle = Paddle((380, 0))  # right paddle object
repeat = True
ball = Ball()  # ball object
r_score_turtle = ScoreBoard()  # turtle object for tracking right side score
l_score_turtle = ScoreBoard()  # turtle object for tracking left side score

while r_score_turtle.repeat and l_score_turtle.repeat:
    screen.listen()
    screen.onkeypress(key='w', fun=l_paddle.go_up)
    screen.onkeypress(key='s', fun=l_paddle.go_down)
    screen.onkeypress(key='Up', fun=r_paddle.go_up)
    screen.onkeypress(key='Down', fun=r_paddle.go_down)

    game_is_on = True
    while game_is_on:
        time.sleep(0.030)

        screen.update()
        ball.move()

        if ball.ycor() > 280 or ball.ycor() < -280:
            ball.bounce_on_wall()
        if ball.distance(r_paddle) < 50 and ball.xcor() > 350:
            ball.bounce_on_paddle(r_paddle)
            r_paddle.color(random.choice(COLORS_LST))

        elif ball.distance(l_paddle) < 50 and ball.xcor() < -350:
            ball.bounce_on_paddle(r_paddle.xcor())
            l_paddle.color(random.choice(COLORS_LST))

        if ball.xcor() > 390 or ball.xcor() < -390:
            if ball.xcor() > 390:  # ball is with right paddle
                l_score_turtle.score_display((-200, 255), score=1)
                r_score_turtle.score_display((200, 255), score=-1)

            else:  # ball is with left paddle
                l_score_turtle.score_display((-200, 255), score=-1)
                r_score_turtle.score_display((200, 255), score=1)

            game_is_on = False
            ball.relocation()
            r_paddle.paddle_relocation(position=(380, 0), new_relocation=True)
            l_paddle.paddle_relocation(position=(-380, 0), new_relocation=True)
            time.sleep(2)

screen.exitonclick()
```
2.paddle.py
```Python
from turtle import Turtle


class Paddle(Turtle):  # Inheriting the turtle object

    def __init__(self, position):
        super().__init__()
        self.shape('square')
        self.speed('fastest')
        self.shapesize(stretch_wid=5, stretch_len=1)
        self.penup()
        self.goto(position)
        self.new_x = 0
        self.new_y = 0
        self.paddle_down_increment = 40
        self.paddle_up_increment = -40
        self.new_relocation = False

    # function for moving paddle up
    def go_up(self):
        self.new_y = self.ycor() + self.paddle_down_increment
        self.new_x = self.xcor()
        if 250 > self.new_y > -250:
            self.goto(x=self.xcor(), y=self.new_y)

    # function for moving paddle down
    def go_down(self):
        self.new_y = self.ycor() + self.paddle_up_increment
        self.new_x = self.xcor()
        if 250 > self.new_y > -250:
            self.goto(x=self.new_x, y=self.new_y)

    # function for relocating the paddle after one match
    def paddle_relocation(self, position, new_relocation):
        self.goto(position)
        self.paddle_down_increment *= 1.020
        self.paddle_up_increment *= 1.020
        while new_relocation:
            self.paddle_up_increment = -40
            self.paddle_down_increment = 40
            new_relocation = False  # breaks the loop
```
3.
```Python
```
