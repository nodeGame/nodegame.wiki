- status: complete
- version: 3.x

Each `node` instance must connect to a channel of a nodeGame server in
order to communicate with other `node` instances.  This is slightly
different depending on the type of socket used.  Two types of sockets
are available:

- **SocketIO**: Connects to the server via HTTP, using the library
  [Socket.IO](http://socket.io).
  It used for example for the connection from a browser.
- **SocketDirect**: Connects to the server via a shared object in the server.
  It is used for example by a logic, or a bot to connect to a game room.

To connect via SocketIO the following steps are needed.

```javascript
// Connecting using SocketIO.

node.setup('host', 'myhost.com');

// Type plus other options.
node.setup('socket', {
    type: 'SocketIo',
    reconnect: false
});

node.connect('/mychannel');
```

To connect via SocketDirect the following steps are needed.

```javascript
// Connecting using SocketDirect.

node.socket.setSocketType('SocketDirect', {
    socket: channelSocketObject
});

node.connect();
```

The method `node.connect` accepts an optional second parameter that contains
options for the socket object.
Among other settings, it is possible to specify the [client type](Client-Types-v3)
and the starting room for the connection.
Such parameters should be disabled in the [configuration](Server-Configuration)
of a nodeGame server used in production.

```javascript
// SocketIO options.
var ioOptions = {
    query: 'clientType=player&startingRoom=myRoom'
};

node.connect('/mychannel', directOptions);

// SocketDirect options.
var directOptions = {
    clientType: 'player',
    startingRoom: 'myRoom'
};

node.connect(null, directOptions);
```
