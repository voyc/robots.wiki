Programming the Tello using Python

The Tello is ideal for someone who wants to write a ground-based autopilot, and not screw around with hardware and firmware and configuration details.

[Tello SDK Documentation](https://terra-1-g.djicdn.com/2d4dce68897a46b19fc717f3576b7c6a/Tello%20%E7%BC%96%E7%A8%8B%E7%9B%B8%E5%85%B3/For%20Tello/Tello%20SDK%20Documentation%20EN_1.3_1122.pdf)
from ryzerobotics.com

Tello3.py <br/>
makes socket connection to the tello<br/>
then runs a loop to send commands to the tello <br/>

IP
* Tello: 192.168.10.1
* ground: 0.0.0.0

UDP ports
* 8889 - commands send and receive
* 8890 - state receive
* 11111 - video stream

## Command overview
These commands are send and receive over port 8889.

Communications
* command - put tello into sdk command mode (ok or error)
* streamon - start sending video stream (ok or error)
* streamoff - stop sending video stream (ok or error)
* wifi ssid pass - set WiFi SSID and password (ok or error)
* wifi? - get WiFi SNR signal-to-noise ratio (snr)

Smart Flight Modes
* takeoff - auto takeoff (ok or error)
* land - auto land (ok or error)
* emergency - stop all motors immediately (ok or error)
* flip x - flip where x is l, r, f, b (ok or error)

Fly via smart commands
* speed x - set speed where x is 10-100 cm/s (ok or error)
* up x - fly up where x is 20-500 cm (ok or error)
* down x - fly down where x is 20-500 cm (ok or error)
* left x - fly left where x is 20-500 cm (ok or error)
* right x - fly right where x is 20-500 cm (ok or error)
* forward x - fly forward where x is 20-500 cm (ok or error)
* back x - fly back where x is 20-500 cm (ok or error)
* cw x - rotate clockwise where x is 1-3600 degrees (ok or error)
* ccw x - rotate counter-clockwise where x is 1-3600 degrees (ok or error)
* go x y z speed - fly to a point relative to current location, x/y/z can be negative (ok or error)
* curve x1 y1 z1 x2 y2 z2 speed - fly a curve, x/y/z can be negative, speed 10-60 cm/s (ok or error)

Fly by attitude, ala RC gimbals
* rc a b c d - send RC control via four channels, a: left/right, b: forward/back, c:up/down, d:yaw.  a/b/c/d -100 to +100.  (ok or error)

Is "speed" applicable here, or is that controlled by channel c up/down throttle?

Get Telemetry
* speed? - get current speed (1-100 cm/s)
* battery? - get battery percentage (0-100 %)
* time? - get flight time (???)
* height? - get height (0-3000 cm)
* temp? - get temperature (0-90 degrees Celcius)
* barometer? - get barometer value (n meters) 
* tof? - get distance value from TOF (30-1000 cm)
* attitude? - get IMU attitude data (pitch roll yaw in degrees)
* acceleration? - get IMU angular acceleration data (x y z in 0.001g).  

IMU = Inertial Measurement Unit.  An electronic device that measures and reports a body's specific force, angular rate, and sometimes the orientation of the body, using a combination of accelerometers, gyroscopes, and sometimes magnetometers.

TOF = Time of Flight.  Probably refers to the IR sensors.

Three measures of altitude:  barometer?, tof?, height?

## State
A string received over port 8890.

Format: "pitch:%d;roll:%d;yaw:%d;vgx:%d;vgy%d;vgz:%d;templ:%d;temph:%d;tof:%d;h:%d;bat:%d;baro:%.2f; time:%d;agx:%.2f;agy:%.2f;agz:%.2f;\r\n”

where:
* pitch: Attitude pitch, degree
* roll: Attitude roll, degree
* yaw: Attitude yaw, degree
* vgx: Speed x,
* vgy: Speed y,
* vgz: Speed z,
* templ: Lowest temperature, celcius degree
* temph: Highest temperature, celcius degree
* tof: TOF distance, cm
* h: Height, cm
* bat: Current battery percentage, %
* baro: Barometer measurement, cm
* time: Motors on time,
* agx: Acceleration x,
* agy: Acceleration y,
* agz: Acceleration z,

## Third-party Sample code
* [github:dji-sdk/Tello-Python](https://github.com/dji-sdk/Tello-Python), python 2.7
  * Single_Tello_Test 
  * Tello_Video
  * Tello_Video_With_Pose_Recognition

* [github:Virodroid/easyTello](https://github.com/Virodroid/easyTello), python 3, port of Tello_Video from dji-sdk above

* [github:microlinux/tello](https://github.com/microlinux/tello), class Tello, wrapper written by a guy reading the SDK, without even owning a drone.  Sends commands only, no video.

* [Murtazahassan: Programming Drone to Follow Object](https://www.murtazahassan.com/programming-drone-to-follow-object/)

* search: openCV python videocapture

* [Gobot Hacking of Tello](https://gobot.io/blog/2018/04/20/hello-tello-hacking-drones-with-go/), hacking the tello evidently revealing an alternative lower-level API, April 2018

# Socket Programming
## TCP vs UDP
Transmission Control Protocol (TCP)
* Used by http
* Two-way communication with return code

User Datagram Protocol (UDP)
* one-way broadcast, no return code

## Python2 vs Python3

## Client vs Server
import socket,sys

### Client
instantiate socket object
``sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

connect, send, close
`sock.connect ((sys.argv[1], 10000))`
sock.send (buffer.encode())
sock.close

## Threading

## text vs video
capture


