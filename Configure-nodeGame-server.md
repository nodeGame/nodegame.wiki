- status: incomplete

nodeGame server can be configured in different way. 

### Configuration object

The easiest way is to pass a configuration object to the constructor in the launcher file. Here

- **confDir**: the path to a directory containing the server configuration files. They will be loaded after the default configuration directory has been loaded.
- **servernode**: a function taking as input parameter the current instance of the ServerNode class
- **loggers**: a function taking as input parameter the winston logger object
- **http**: a function taking as input parameter the Express app.
- **sio**: a function taking as input parameter the socket.io server.


### An example

```javascript
    var ServerNode = require('nodegame-server').ServerNode;
    
    var options = {
        confDir: './conf',
        servernode: function (servernode) {
          servernode.verbosity = 10;
          servernode.gamesDirs.push('./games');
          return true;
        },
        http: function (http) {
          // Special configuration here
          return true;
        },
        sio: function (sio) {
          // Special configuration here
          return true;
        },
    }
    // Start the server
    
    // Input parameter is optional
    var sn = new ServerNode(options);
```

### Configuration files



- **logger.js**:
- **servernode.js**:
- **http.js**:
- **sio.js: 

### Conf directory inside the game folder


### Launcher file


    

### node forever

If you want to make sure that your server stays always up you can read this great tutorial:

- http://blog.nodejitsu.com/keep-a-nodejs-server-up-with-forever