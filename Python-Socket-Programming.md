# Socket Programming

## Inter-Process Communication (IPC)
* sockets
* pipes
* shared memory

Sockets is the only mechanism for cross-platform IPC.

## Python implementation
`import socket`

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

## openCV Video from camera
    import opencv as cv
    cap = cv.VideoCapture(0) # capture from attached camera number 0
    while True:
        ret, frame = cap.read() # read one frame
        cv.imshow('frame',frame) # display one frame
        if cv.waitKey(1) & 0xFF == ord('q'): # delay 1ms allows human eye to see continuous video
            break                            # note: waitKey(0) blocks

## text vs video
capture

## Resources
Python3 Sockets Tutorial
https://pythonprogramming.net/sockets-tutorial-python-3/

documentation
https://docs.python.org/3/library/socket.html

Why put the receive command in a while loop? To support any length of input.

Why put the receive command loop in a thread, separate from the send command? In a UDP system we are not guaranteed that either the send or the receive will complete correctly.  Therefore we must not do blocking on either the send or the receive.

UDP sample
https://pymotw.com/2/socket/udp.html

UDP video
https://answers.opencv.org/question/69123/sending-opencv-frames-through-udp-socket-python/

UDP video
https://stackoverflow.com/questions/46912475/python-webcam-stream-over-udp-socket

TCP Chat App Tutorial
* [Server](https://pythonprogramming.net/server-chatroom-sockets-tutorial-python-3/)
* [Client](https://pythonprogramming.net/client-chatroom-sockets-tutorial-python-3/?completed=/server-chatroom-sockets-tutorial-python-3/)

## Miscellaneous Python
### Triple quotes
'''triple quote multiline strings and enclose both single and double quoted'''

### String Formating
print(f'string with {expression} enclosed in curly braces')
https://docs.python.org/3/tutorial/inputoutput.html

###  grabcut
openCV grabCut creates a mask for separating a foreground figure from it's background.

