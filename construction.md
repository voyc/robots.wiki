

UART - a port, similar to USB port on a laptop

The flight controller has multiple UARTs.  The pins of a UART can be a jack, or solder pads, or both.

We use the UARTs to connect the GPS module, the radio receiver, and other components.

The UART is a serial port.  It has 5 pins: 
* power, 
* GND - ground, 
*  ?, 
* TX - transmit
* RX - receive

TX on the periperal connects to RX on the host, and vice-versa.
