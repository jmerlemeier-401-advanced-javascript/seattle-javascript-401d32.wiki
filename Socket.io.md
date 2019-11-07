### Web Socket
[link](https://en.wikipedia.org/wiki/WebSocket)
- WebSocket is distinct from HTTP, though they exist in the same layer in the OSI model.
- Compatible with the HTTP protocol.
- "WebSocket handshake uses the HTTP Upgrade header[1] to change from the HTTP protocol to the WebSocket protocol."
- Allows 2-way connection btwn web browser and web server over TCP port 80.

***

### Socket.io
[link](https://www.tutorialspoint.com/socket.io/)
- real-time bidirectional event-based communication.
- Socket.IO is a library
- Built on top of the WebSockets API (Client side) and Node.js.
- Communication between web clients and servers.
- Sometimes uses web sockets
- Uses ExpressJS
- `npm install --save express socket.io`

#### What does it allow us to do??
- Used a lot with chat applications
- Allows us to emit messages to any connected clients.
- Create our own custom events
- Namespaces: similar to endpoints in HTTPs REST. 
- Hey, I have a socket at port:3001 or I have an namespace at /people or /room.
- No more buffers. Socket.io encodes data.

```js
var app = require('express')();
var http = require('http').Server(app);
var io = require('socket.io')(http);

app.get('/', function(req, res) {
   res.sendfile('index.html');
});

//Whenever someone connects this gets executed
io.on('connection', function(socket) {
   console.log('A user connected');

   //Whenever someone disconnects this piece of code executed
   socket.on('disconnect', function () {
      console.log('A user disconnected');
   });
});

http.listen(3000, function() {
   console.log('listening on *:3000');
});
```

```html
<!DOCTYPE html>
<html>
   <head>
      <title>Hello world</title>
   </head>
   <script src = "/socket.io/socket.io.js"></script>
   
   <script>
      var socket = io();
   </script>
   <body>Hello world</body>
</html>
```

