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
- Uses ExpressJS
- `npm install --save express socket.io`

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

