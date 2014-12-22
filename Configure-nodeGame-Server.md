- status: incomplete

nodeGame server can be configured in a number of different ways. 

## Configuration object

The easiest way is to pass a configuration object to the constructor in the launcher file. The following properties are important:

- **confDir**: the path to a directory containing the server configuration files. They will be loaded after the default configuration directory has been loaded.
- **servernode**: a function taking as input parameter the current instance of the ServerNode class
- **loggers**: a function taking as input parameter the [winston logger object](https://github.com/flatiron/winston/blob/master/README.md).
- **http**: a function taking as input parameter the [Express app](http://expressjs.com/guide.html).
- **sio**: a function taking as input parameter the [socket.io server](See https://github.com/LearnBoost/Socket.IO/wiki/Configuring-Socket.IO).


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
        loggers: function (loggers) {
          // Special configuration here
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

## Configuration files in the conf folder

Every nodeGame configuration folder will be scanned for the following files:

- loggers.js 
- servernode.js
- http.js 
- sio.js 

They must export a configure function. That will be called at initialization time with the appropriate input parameters, as described in the section above.


### Conf directory inside every game folder

By default, a game can override some of the current settings for nodeGame server. Just create a directory named `conf` inside the folder `./server/` in a game folder, and it will be treated as a nodeGame server configuration directory.

## ServerNode configuration options

Please refer to the noodegame-server configuration file for an [example](https://github.com/nodeGame/nodegame-server/blob/master/conf/servernode.js).

## node forever

If you want to make sure that your server stays always up you can read this great tutorial:

- http://blog.nodejitsu.com/keep-a-nodejs-server-up-with-forever
