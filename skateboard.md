
Electric skateboard - vehicle design.

Step 1. RC, forward, stop, right, left


Drone
*  Step 1. Aerial photo. Identify cones, obstacles.
*  Step 2. Plot course.

Options
*  Drone can fly over the course.
*  Drone only sends video and follows skateboard.
*  System can work with camera mounted on the skateboard.  Works better airborne.

electric skateboard that drives itself with weight-shifter for steering
*   and a drone with downward camera for vision
*    drone launches off the skateboard and follows the board
*    video from the drone transmits to computer and steering instructions then transmit to skateboard
*    software on the computer draws the scene, identifies cones and obstacles, draws lines, calculates angles

step 1, use an off the rack jetson nano vehicle
*    but instead of a camera on the vehicle, use one from a drone
*    establish comm between vehicle and drone
*    build indoor courses with cones

Buy
* USB web cam
* Battery for Jetson
* Drone
* Skateboard


Photos of Cones and vehicle
Detect with camera and Jetson
  Use drone camera handheld
Camera feed from drone to Jetson
Identify the course
Reference each frame
Draw angles among cones
Plot course

Jetson control drone
Fly the course
Keep overhead

Jetson control skateboard
Run the course

Web interface to Jetson
What is WiFi range?
(Phone controlled drones use wifi)
Cheap drones send camera feed to phone
How can we get that feed to the Jetson?

https://youtu.be/7ukDKVHnac4
Transistor

### Hello AI World Tutorial from NVIDIA
Jetpack object detection
https://youtu.be/bcM5AQSAzUY

Vision primitives, such as 
* imageNet for image recognition, 
* detectNet for object localization, and 
* segNet for semantic segmentation, 
inherit from the shared tensorNet object. Examples are provided for streaming from live camera feed and pr



