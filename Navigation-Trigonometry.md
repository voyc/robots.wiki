# Navigation Trigonometry

nav.py

trigonometry for navigation

a route is a series of lines and arcs between points on a map

a point can be defined relative to a center point in two ways:
        by cartesian coordiates: x,y
        by polor coordinates: theta, radius

a line can be represented in two ways:
        by two points
        by starting point, heading, and length

an arc can be represented as:
        centerpoint, two thetas, radius, direction (clockwise or counter-clockwise)

## Drop a Triangle

example nav problem:
        given a line AB, find the heading and length of the line

make a right triangle such that line AB is the hypotenuse, with three angles a,b,c, where:
        c is the right angle, opposite the hyp
        a at point A is parallel to the x-axis, with length dx from angle c
        b at point B is parallel to the y-axis, with length dy from angle c

from the two points A,B, we know:
        angle c = 90 degrees
        dx = xB - xA,  horizontal vector
        dy = yB - yA,  vertical vector
        slope of AB = dy/dx, ratio of vertical over horizontal

from here, there are multiple solutions using the equations below

## Trigonometry Functions

the primary functions return the ratio of the sides, per soh cah toa
        opp/hyp = sin(a)
        adj/hyp = cos(a)
        opp/adj = tan(a)
where
        adj is dx
        opp is dy
        hyp is line AB

the inverse functions return the angle, given the ratio of the two sides 
        a = arcsin(opp/hyp)
        a = arccos(adj/hyp)
        a = arctan(opp/adj)

-----PYTHAGOREAN THEOREM-----

        sq(dx) + sq(dy) = sq(hyp)  

-----LAW OF SINES-----

        see: https://www.mathsisfun.com/algebra/trig-sine-law.html 

        The ratios of eadh side over the sine of its opposite angle
        are equal.
                opp(a)/sin(a) = opp(b)/sin(b)  = opp(c)/sin(c)

-----



Terms

        Heading - direction the vehicle is pointing
        Course - direction the vehicle is moving, may be different from heading due to drift
        Bearing - direction to destination or navigational aid
        Relative bearing - angle between heading and bearing

        angle - the angle within the right triangle, always < 90 degrees (in radians)
        theta - the obtuse angle indicating direction within the circle (in radians)

units conventions:
        radians - 2pi to a circle, oriented at 3 o'clock
        compass degrees - 360 to a circle, oriented to 12 o'clock

        heading, course and bearing are given in compass degrees
        relative bearing is given in degrees
        angle and theta are given in radians

an inverse function undoes the function
        arctangent is the inverse of tangent

ratio = tan(angle)      # tangent takes an angle and returns a ratio 
angle = arctan(ratio)   # arctangent takes the ratio and returns the angle
slope = tan(theta)      # toa, ratio of opposite to adjacent, y/x, slope      
theta = arctan(slope)   # inverse of tangent, get the angle theta from the slope  

slope does not distinguish between lines going up or down
positive slope indicates a direct relationship between x and y
negative slope indicates an inverse relationship between x and y
negative change in y means line is going down, else up 
negative change in x means line is going left, else right

theta does distinguish between lines going up or down
theta is an obtuse angle between 0 and 2pi
theta between 0 and pi indicates the line is going up
theta between pi and 2pi indicates the line is going down


-dy, -dx => +slope, down to the left , quadrant 3 ll
+dy, +dx => +slope, up   to the right, quadrant 1 ur
-dy, +dx => -slope, down to the right, quadrant 4 lr
+dy, -dx => -slope, up   to the left , quadrant 2 ul

theta should always be positive
arctan(negative slope) returns a negative theta

as slope approaches vertical from the right it approaches infinity
as slope approaches vertical from the left it approaches -infinity

an angle can be expressed as radians or degrees
let angle refer to the angle within a right triangle, always < 90 degrees or pi/2
let theta refer to the obtuse angle relative to the right-side x axis

slope = ratio dy/dx = tan(angle)   # tan() returns a ratio
angle = arctan(dy/dx)              # arctan() returns an angle in radians

-90 degrees < angle < +90 degrees 
 -1.57 rads < angle < +1.57 rads      # pi/2 = 1.57

if dy/dx is negative, arctan(dy/dx) is negative (in quadrants 2 and 4)

Summary
        slope -> angle -> theta -> heading

        


sides -> ratio -> angle -> theta -> heading
dx,dy -> dy/dx -> arctan() -> theta -> heading
sides = dx,dy
ratio = dy/dx
angle = arctan(ratio)
theta = thetaFromAngle(angle,dx,dy)
heading = headingFromTheta(theta)

give a line AB
where
        slope is the ratio of dx,dy,  between -inf and +inf
        angle is the angle of our line to the x-axis, between -pi/2 and +pi/2 in radians
        theta is between +=2pi radians, oriented to horizontal axis pointing right
        heading is between 0-360 degrees, oriented to straight up north
        quadrant is 1,2,3, or 4

 ----slope--->    angle-> -----theta---->  heading   quadrant
                           rads   *pi degr  
 +inf +dy / 0dx     1.57   1.57  0.50   90        0   vertical north 
    1 +dy / +dx     0.79   0.79  0.25   45       45   ur quadrant 1 
    0 0dy / +dx        0   0     0       0       90   horizontal east 
   -1 +dy / -dx    -0.79   5.50  1.75  315      135   lr quadrant 4 
 -inf -dy / 0dx    -1.57   4.71  1.50  270      180   vertical south     
    1 -dy / -dx     0.79   3.93  1.25  225      225   ll quadrant 3
    0 0dy / -dx        0   3.14  1.00  180      270   horizontal west
   -1 +dy / -dx    -0.79   2.35  0.75  135      315   ul quadrant 2

                                                                                              73,1-8         9%
