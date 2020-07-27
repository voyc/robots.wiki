# Socket Programming
## TCP vs UDP
Transmission Control Protocol (TCP)
* Used by http
* Two-way communication with return code

User Datagram Protocol (UDP)
* one-way broadcast, no return code

## Python2 vs Python3
In Python2, string is a sequence of bytes.

In Python3, string and bytes are different.
Use encode() and decode() to convert between the two:
* `bytes = str.encode('utf-8')`
* `str = bytes.decode('utf-8')`

## Client vs Server
import socket,sys

### Client
instantiate socket object<br/>
`sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

connect, send, close<br/>
`sock.connect ((sys.argv[1], 10000))`<br/>
`sock.send (buffer.encode())`<br/>
`sock.close`<br/>

## Threading

## text vs video
capture


