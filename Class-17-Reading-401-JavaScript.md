# # # # # # TCP Server

## 1. What do the layers in the OSI and TCP/IP models represent?

OSI model is a generic model that is based upon functionalities of each layer. TCP/IP model is a protocol-oriented standard. … OSI model gives guidelines on how communication needs to be done, while TCP/IP protocols layout standards on which the Internet was developed.

## 2. What is the benefit of transforming data into packets?

Packets are one kilobyte in size,easy to send over the internet.

## 3. UDP is often referrered to as a connectionless protocol. Why is this?

UDP are not secured as TCP. Transferring data it doesn’t establish a strong secure connection between the sending server and the receiving server.

## 4. Can a socket server application have multiple socket connections? Can a socket connection application be connected to multiple socket servers? Can an application be both a socket server and a socket connection?

On the TCP level the tuple (source ip, source port, destination ip, destination port) must be unique for each simultaneous connection. That means a single client cannot open more than 65535 simultaneous connections to a server. But a server can (theoretically) server 65535 simultaneous connections per client.

resource:
https://www.geeksforgeeks.org/tcp-server-client-implementation-in-c/
