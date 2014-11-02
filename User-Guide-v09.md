# nodeGame User Guide

- status: porting from v. 0.5 incomplete
- version: 0.9

## Disclaimer

The following documentation refers to nodeGame v. 0.9, that is **not** yet officially released. You can however already try it using the install scripts provided in the `bin/` folder of the [nodegame repository](https://github.com/nodeGame/nodegame/tree/master/bin).

nodeGame v. 0.9 is a major rewrite of both the API, therefore is backward incompatible with previous versions.

nodeGame is under active development and new features are constantly added. It may happen that the software still behave slightly differently than what herein documented. We apologize for this, and kindly ask you to report any gap between this documentation and the actual software behavior.

## Who should read this

This user guide covers the basic functionalities of the framework, and offers a broad picture of nodeGame to the beginner.  

## Introduction

nodeGame is a free, open source, event-driven Javascript framework for on line, multiplayer games in the browser. It is general enough to run any type of game, however it is specially designed to run _social experiments_, for studying both individual choices and collective behavior.  

### Targeted audience

nodeGame is designed to be as user-friendly as possible, but not more. This means that with little programming skills is already possible to create complex multiplayer games. On the other hand, minimal programming skills are indeed required. This obviously entails also some knowledge of Javascript, the programming language of the browser. For beginner guides about Javascript you can look into:

- [A beginner tutorial](http://www.w3schools.com/js/)
- [A complete tutorial with exercises](http://javascript.info/)
- [An advanced (non-free) book](http://www.amazon.com/JavaScript-Good-Parts-Douglas-Crockford/dp/0596517742)

If you are familiar enough with Javascript you can proceed to the next section, and learn how to setup the nodeGame server, how clients can connect to it, and how to write games for nodeGame.

## Installation and Quick start

- Download the latest version of [node.js](http://nodejs.org) for your platform
- Download the latest version of [git](http://www.git-scm.com) for your platform
- Download and run the install scripts for [Mac/Linux](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.stable.sh) or [Windows](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.stable.cmd)
- Open a terminal and browse to the `nodegame/` folder
- Start the server with the command: `node start/ultimatum-server`
- Open two or more browser tabs pointing to `localhost:8080/ultimatum`
- Open a browser tab pointing to `localhost:8080/ultimatum/monitor.htm`

See the [README](https://github.com/nodeGame/nodegame/blob/master/README.md) file at the top of the nodeGame repository root directory for further instructions.

## The big picture

nodeGame is a modular framework composed by the following packages:

  * [nodegame-server](https://github.com/nodeGame/nodegame-server) hosts different channels and game rooms. Serves static files, and passes game messages.
  * [nodegame-client](https://github.com/nodeGame/nodegame-client) handles the game flow and the connection with the nodegame-server.
  * [nodegame-window](https://github.com/nodeGame/nodegame-window) controls the browser window.
  * [nodegame-widgets](https://github.com/nodeGame/nodegame-widgets) is a collection of plug-ins that can be inserted at run time in a nodeGame game.

Other relevant packages for nodeGame are:

 * [JSUS](https://github.com/nodeGame/JSUS) collection of functional programming libraries that are used by nodeGame and can be useful to game developers too.
 * [NDDB](https://github.com/nodeGame/NDDB) default lightweight n-dimensional database for clients and game rooms.
 * [shelf.js](https://github.com/nodeGame/shelf.js) Persistence library to save client data as a cookie or in the browser local storage
 * [descil-mturk](https://github.com/nodeGame/descil-mturk) Connector to the Amazon Mechanical Turk recruitment and payment service offered by ETH Zurich Decision Science Laboratory ([DeSciL](http://www.descil.ethz.ch/)). The module require a secret key issued by DeSciL in order to work.

## Compatibility

nodeGame client run smoothly on all major recent browsers with web sockets support. Older browsers are still supported, but due to AJAX communication performance will be compromised.

## Run your first nodeGame experiment

This guide will walk you through all the steps necessary to run a your first nodeGame game:

  1. [Setting up the server](#setting-up-the-server)
  2. [Creating a game](https://github.com/nodeGame/nodegame/wiki/User-Guide#creating-a-game)
  3. [Connecting to the server](#connecting-to-the-server)

### Setting up the server

In order to run the server one or more `channels` and `game rooms` must be defined. A channel consists in a unique endpoint (address) for connecting clients, and a separate endpoint for administration. Game rooms are uniquely associated with a channel, and can handle different tasks. For example, the `waiting room` will handle all incoming connections, and decide when and how to start a new game room, and which clients will take part in the new game. Multiple channels, and multiple game rooms are allowed to run at the same time, but only one waiting room is allowed per channel. Clients can be moved around game rooms via API. To know more about the topic check the [Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-channel-api).

Channel and game rooms can be specified in a small launcher file, as shown below.

```js
    var ServerNode = require('nodegame-server').ServerNode;
    
    // Options can be specified as input parameter
    var sn = new ServerNode();
    
    var myChannel = sn.addChannel({
        name: 'Ultimatum',
        admin: 'ultimatum/admin',
        player: 'ultimatum',
        game: 'ultimatum',          
    });

    // Newly connecting clients will be handled by the waitingroom
    var gameRoom = myChannel.createWaitingRoom({
        logicPath: 'path/to/gameroom/logic.js',
        name: 'gameRoom'
    });
```

In the above example:

- the `require` directive import the nodegame-server module;
- a `ServerNode` object with a given name is created listening on port 8080 (by default) 
- a _channel_ is added to the server; a channel binds a route to a specific game. It contains two end-points: for users and administrators.

The `ServerNode` constructor accepts a configuration object as input parameter, where it is possible to specify options such as verbosity level, and the paths to the games and log folders. As an alternative, sever configuration can be specified in separated initialization files, as described in the [nodeGame server configuration guide](https://github.com/nodeGame/nodegame/wiki/configure-nodegame-server).

### Creating a game

A game should define the following:

  1. **Waiting room**: will dispatch connecting clients to a new game room.
  2. **Player code**: will run on the browser of the connected clients.
  3. **Logic code**: will respond to clients messages, match clients in subgroups and save the data to file system or database.
  4. **Additional files**: HTML files, CSS, additional Javascript libraries and so on.

Items 1, 2, 3 from the list above share the same API, so called [nodegame-client API](https://github.com/nodeGame/nodegame/wiki/nodegame-client-api). We will review the basic concepts here.

#### Introduction to the nodegame-client API

Why is code running on the server using the client API ? 

Because every game room is a _client_ connecting to the nodeGame server. They in fact connect to the administration endpoint of a server channel, and therefore run with higher privileges than clients connected to the player endpoint. Moreover, game rooms have access to the [Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-channel-api) to create new game rooms.

Clients connected to the administration endpoint are called _logics_, and those connected to the player endpoint will be called _players_. The communication between players and logics (or just between players) happen via message passing. The nodegame-client API allows to create, and send such messages, and to catch them once they have arrived to the recipient. Once a game message arrives it can automatically triggers other events, for example loading a new screen, pausing or resuming a game. For development of a game you will have to write your own custom _event listeners_ that will react to user input and exchange information with the rest of the clients in the game room. 

Event listeners can be grouped in a unit of game called `Game Stage`. A sequence of game stages defines the `Game Plot`. Clients can be forced to synchronize on the same game stage or let free to advance through all the stages of the game. Moreover, synchronization rules can apply only to certain stages, or to a subset of clients in the game. Game stages are defined with a subset of the nodegame-client API, called the `Stager` API. A minimalistic game definition follows.

```js
// Objects stager and stepRules previously created.

// The client will wait before going to the next stage.
stager.setDefaultStepRule(stepRules.WAIT);

// Add an instruction stage.
stager.addStage({
    id: 'instructions',
    cb: function() {
        // Show instructions.
        return true;
    }
});

// Add a game stage.
stager.addStage({
    id: 'ultimatum',
    cb: function() {
        // Catch the event 'offer_received' and reply to accept it.
        node.on('offer_received', function(offer, from) {
            var to = from;
            node.say('reply_to_offer', to, 'ACCEPT');
        });
        return true;
    }
});

// Define the game plot.
stager.init()
    .next('instructions')
    .repeat('ultimatum', 3)
    .gameover();
```

For a detailed documentation about how to create a game refer to the [nodegame-client API](https://github.com/nodeGame/nodegame/wiki/nodegame-client-api).

#### Waiting Room

A waiting room is unique for a channel, and can also be shared among different games. For the purpose of this tutorial we will assume that there is only one game associated with the waiting room.

The waiting room is defined inside an export function. It takes 3 input parameters: a nodegame-client object, a server channel object, and the game room object.

```js
// My first waiting room.
module.exports = function(node, channel, room) {
    // Game room code goes here. 
};
```

The first task of a waiting room is to intercept whenever a player connects or disconnects.

```js
// My first waiting room.
module.exports = function(node, channel, room) {
    // A new player connects.
    node.on.pconnect(function(player) {
        // Send him the player files.
        // If enough players are connected start the game.
    });

    // A player disconnects.
    node.on.pdisconnect(function(player) {
        // Register the disconnection. Maybe notify other players.
    });

    // A previously disconnected player re-connects.
    node.on.preconnect(function(player) {
        // Register the re-connection. Maybe notify other players.
    });
};
```

The waiting room itself is a game and must be defined via the nodegame-client API.

```js
// My first waiting room.
module.exports = function(node, channel, room) {

    // Load the nodegame-client object.
    var ngc = require('nodegame-client');

    // Creates a Stager object. 
    var stager = new node.Stager();

    // Creating a unique game stage that will handle all incoming connections. 
    stager.addStage({
        id: 'waiting',
        cb: function() {
            // Returning true in a stage callback means execution ok.
            return true;
        }
    });

    stager.init()
        .loop('waiting');

    // Returns all the information about this waiting room.
    return {
        nodename: 'wroom',
        game_metadata: {
            name: 'wroom',
        version: '0.2.0'
        },
        game_settings: {
            publishLevel: 0
        },
        plot: stager.getState(),
        // If debug is true, the ErrorManager will throw errors also for the sub-rooms.
        debug: true,
        verbosity: 0,
        publishLevel: 2
    };
};
```

Optionally, the game room can define the authorization and client id generation handlers.

```js
// My first waiting room.
module.exports = function(node, channel, room) {
    // Verify client credentials.
    channel.player.authorization(function(header, cookies, reconnectingRoom) {
        return true; // Client authorized.
    });
    // Manual assignment of client id.
    channel.player.clientIdGenerator(function(headers, cookies, validCookie, ids, info) {                
        return 'PLAYER_ID';
    });
```

For a complete example of waiting room see the Ultimatum game [game.room.js](https://github.com/nodeGame/ultimatum/blob/master/server/game.room.js) file.

#### Player and Logic code

**THE REST OF THIS GUIDE STILL NEEDS UPDATE**

Create a new directory inside one of the `games` folders, as defined in the configuration of your nodeGame server. See [nodeGame server configuration guide](https://github.com/nodeGame/nodegame/wiki/configure-nodegame-server) if you are unsure how to setup a `games` folder. This folder will contain all the necessary files to run your game.

The structure of the game directory varies depending on the game design. However, it will usually contain: 

  - [the package.json file](#package.json)
  - [the client logic](#client-logic)
  - [the server logic](#server-logic)
  - [additional files](#additional-files) (e.g. images and HTML files)

### Package.json

This file contains contains all the game metadata, such as name, general description, dependencies and requirements. If this file is missing, nodeGame server will be unable to load the game. 

An example [package.json](https://github.com/nodeGame/ultimatum/blob/master/package.json) file is available in the Ultimatum game folder. 

#### Client logic

This is the Javascript file that takes care of loading the different game screens, and registering the actions of the players during the game, and sending back information to the server.


#### Server logic

This is the Javascript file responsible for all the backend processing. Here you can implement player matching, data processing, and save the results of the game to an output file.   
Notice that this file is not strictly necessary, specially for single player games.

#### Additional files

A game usually includes additional files such as: an index page, other HTML files defining the game screens, or external libraries, such as jQuery. 
Files that should not be accessible, such as the server logic, should be placed in a directory named `server` inside the game directory. The content of this directory is private and will not be served by the HTTP server.

#### The game object

Both server and and client logic files are instances of game objects. **TODO: UPDATE HERE**

Detailed documentation available about the game object and its [structure](https://github.com/nodeGame/nodegame/wiki/game-structure).

For complete, extensively commented examples see the following files in the "Ultimatum Game" repo:

  - [Game Client](https://github.com/nodeGame/ultimatum/blob/master/server/includes/game.client.js)
  - [Game Logic](https://github.com/nodeGame/ultimatum/blob/master/server/includes/game.logic.js)

### Connecting to the server

Now that the server is running, and that a new game folder was created, we need to point our browsers to the our game page, usually called `index.html`.

```html
    <!doctype html>
    <title>nodeClient Example</title>
    <body>
    <script src="/socket.io/socket.io.js"></script> 
    <script src="/javascript/nodegame-full.js" charset="utf-8"></script>
    <script>
        window.onload = function() {
        
            // Example of a configuration object.
            var myOptions = {	  
                verbosity: 10,
                debug: false,
	        env: {
	            auto: false,
	            treatment: "A"
	        },	  
	        socket: {
	            type: 'SocketIo',
	            reconnect: false
	       }
            };

            // Configuring nodegame.
            node.setup('nodegame', myOptions);

            // Connecting to the remote server.
            node.connect('/mygame');
       }
   </script>
   </body>
```

The above example shows a piece of HTML code containing four Javascript scripts. However, it is not necessary to call the _connect_ method if a single game is loaded locally.


## Further reading

You can find additional information in the [wiki](https://github.com/nodeGame/nodegame/wiki) of this repository. 

## License

Copyright (C) 2014 Stefano Balietti

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
