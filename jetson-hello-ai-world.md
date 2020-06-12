### Hello AI World Tutorial from NVIDIA

Vision primitives, such as 
* imageNet for image recognition, 
* detectNet for object localization, and 
* segNet for semantic segmentation, 
inherit from the shared tensorNet object. Examples are provided for streaming from live camera feed and pr

https://youtu.be/bcM5AQSAzUY
26 minute video tutorial, walking through the following steps

0:00 Setup the Jetson Nano.

2:31 Build from source, detailed here:
https://github.com/dusty-nv/jetson-inference/blob/master/docs/building-repo-2.md

7:08 Run some photos thru image classification.
$ ./detectnet-console.py images/peds_0 output_0.jpg

12:10 Coding your own object recognition program
$ mkdir ~/skateboard
