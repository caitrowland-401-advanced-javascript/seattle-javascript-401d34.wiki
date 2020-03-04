### Web Sockets
* A communication Protocol which provides bidirectional communication between the Client and the Server over a TCP connection, WebSocket remains open all the time so they allow the real-time data transfer.

### Socket.io
* A library which enables real-time and full duplex communication between the Client and the Web servers
* Divided into two parts 
  - Client Side: it is the library that runs inside the browser
  - Server Side: It is the library for Node.js

### Connections
* With Socket.io you connect to a server over HTTP 
* Session kept alive through its internal WebSocket Protocol  

### Messaging 
* Through a mediator (server), clients connect, emit events, and respond to events from the server
Client connects to running Socket.io server --> client emits an event called speak to the server --> server has an on*'speak', (data) => {}) which hears event --> server can then broadcast() or emit() where messages can be sent to individual clients, groups or sub groups ---> other clients that are connected have a listener that can hear the incoming message which can then console.log the message for clients to see 
