# Socket Programming

## Inter-Process Communication (IPC)
* sockets
* pipes
* shared memory

Sockets is the only mechanism for cross-platform IPC.

## Python implementation
`import sockets,sys`

## TCP vs UDP
Transmission Control Protocol (TCP)
* Used by http
* Two-way communication with return code

User Datagram Protocol (UDP)
* one-way broadcast, no return code
* time-sensitive applications often use UDP because dropping packets is preferable to waiting for packets delayed due to retransmission, which may not be an option in a real-time system.

## Python2 vs Python3
In Python2, string is a sequence of bytes.

In Python3, string and bytes are different.
Use encode() and decode() to convert between the two:
* `bytes = str.encode('utf-8')`
* `str = bytes.decode('utf-8')`

## Client vs Server
A server socket does NOT send and receive data.
It creates a client socket in response to a connect request.



import socket,sys
o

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


