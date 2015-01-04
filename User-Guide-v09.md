# nodeGame User Guide

- status: complete
- version: 0.9.x

## Who should read this

This user guide covers the basic functionalities of the framework, and
offers a broad picture of nodeGame to the beginner.

## Introduction

nodeGame is a free, open source, event-driven Javascript framework for
online, multiplayer games in the browser.

It can run any type of game, however it is specially designed to run
[social experiments](http://en.wikipedia.org/wiki/Experimental_analysis_of_behavior),
for studying both individual choices and collective behavior.

### Targeted audience

nodeGame requires average programming skills to create and run
multiplayer games.

nodeGame is written in Javascript, the programming language of the
browser. For beginner guides about Javascript you can look into:

- [A beginner tutorial](http://www.w3schools.com/js/)
- [A complete tutorial with exercises](http://javascript.info/)
- [An advanced (non-free) book](http://www.amazon.com/JavaScript-Good-Parts-Douglas-Crockford/dp/0596517742)

## Installation and Quick start

- Download the latest version of [node.js](http://nodejs.org) for your
  platform
- Download the latest version of [git](http://www.git-scm.com) for
  your platform
- Download and run the install scripts for
  [Mac/Linux](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.stable.sh)
  or
  [Windows](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.stable.cmd)
- Open a terminal and browse to the `nodegame/` folder
- Start the server with the command: `node launcher.js`
- Open two or more browser tabs pointing to `localhost:8080/ultimatum`
- Open a browser tab pointing to
  `localhost:8080/ultimatum/monitor.htm`

## Overview

The install script described in the previous paragraph, will download
and install all nodeGame modules, namely:

  * [nodegame-client](https://github.com/nodeGame/nodegame-client):
    handles the game-flow and the connection with the server.
  * [nodegame-window](https://github.com/nodeGame/nodegame-window):
    controls the browser window.
  * [nodegame-widgets](https://github.com/nodeGame/nodegame-widgets):
    collection of plugins to load at run-time in a game.
  * [nodegame-server](https://github.com/nodeGame/nodegame-server):
    hosts channels and game-rooms; serves static files; routes game
    messages.

Other relevant packages for nodeGame are:

 * [JSUS](https://github.com/nodeGame/JSUS): functional programming
   library used by nodeGame.
 * [NDDB](https://github.com/nodeGame/NDDB): default lightweight
   database.
 * [shelf.js](https://github.com/nodeGame/shelf.js): Persistence
   library to store client data in the browser
 * [nodegame-db](https://github.com/nodeGame/nodegame-db): Abstract
   wrapper for database connections.
 * [nodegame-mongodb](https://github.com/nodeGame/nodegame-mongodb):
   Implements a connection to a [Mongo](http://www.mongodb.org)
   database.
 * [descil-mturk](https://github.com/nodeGame/descil-mturk): Connector
   to the Amazon Mechanical Turk recruitment and payment service
   offered by ETH Zurich Decision Science Laboratory
   ([DeSciL](http://www.descil.ethz.ch/)). Requires a secret key
   issued by DeSciL.

## Compatibility

nodeGame client run smoothly on all major browsers.

nodeGame v. 0.9 is a major rewrite of the API, therefore is backward
incompatible with all previous versions.

## Run your first nodeGame game

After you have installed nodeGame using the install script, you can:

  1. [Set up and start the server](#setting-up-the-server)
  2. [Create your game](https://github.com/nodeGame/nodegame/wiki/User-Guide#creating-a-game)
  3. [Connect to the server](#connecting-to-the-server)

### Set up and start the server

To start the server you need to create a launcher file, or use the
predefined one in the nodegame
[directory](http://github.com/nodeGame/nodeGame/blob/master/launcher.js).

In the launcher file, an instance of `ServerNode` needs to be
created. One or more `channels` with a `waiting-room` can be defined
already in the launcher file. If not, they can be defined directly by
the games.

The `ServerNode` instance starts the HTTP server, creates the loggers,
and listens for connections. Configuration options can be passed
directly to the constructor, or specified in configuration files, as
described in the
[nodeGame server configuration guide](https://github.com/nodeGame/nodegame/wiki/configure-nodegame-server).

After the `ServerNode` instance has been created, it is possible to
add `channels` and `waiting-rooms`.

A `channel` consists in a unique endpoint for players, and a separate
endpoint for administration, and a set of options.

The `waiting-room` handles all incoming connections. It decides when
and how to start a new game-room, and which clients will take part in
the new game. The
[Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-api)
assignes and removes clients to and from game-rooms.

Multiple channels, and multiple game-rooms are allowed to run at the
same time, but only one waiting room is allowed per channel.

After the launcher file is completed, you can start your nodeGame
server typing in the terminal: `node path/to/launcher.js`.

#### Example of Launcher file

```javascript
// Requires the ServerNode class.
var ServerNode = require('nodegame-server').ServerNode;

// Create an instance of ServerNode. 
// Additional options can be specified as input parameter.
var sn = new ServerNode();

// The nodeGame server is created and listening for connections
// on the default port 8080. For example: http://localhost:8080/

// Create the channel.
var myChannel = sn.addChannel({
    name: 'mychannel',
    player: 'mychannel',
    admin: 'mychannel/admin'
});

// A channel is created listening for connection on:
// - http://localhost:8080/mychannel/
// - http://localhost:8080/mychannel/admin/

// Newly connecting clients will be handled by the waiting-room.
var gameRoom = myChannel.createWaitingRoom({
    logicPath: 'path/to/wait-room.js',
    name: 'myGameRoom'
});
```

### Create your game

In order to create a new game you need to create a new directory
inside one of the `games` folders, as defined in the
[configuration](https://github.com/nodeGame/nodegame/wiki/configure-nodegame-server)
of your nodeGame server.

The game folder will contain all the necessary files to run your game,
including code that will be executed in the server, and code that will
be executed in the client.

- **SERVER**:

  - **Configuration files**:
  
    - **Package**: contains metadata such as the name of the game,
      or requirements.
    - **Settings**: specifies the main settings, treatments, paths
      to files, etc.
    - **Channels**: (optional) defines channels and waiting-rooms.
    - **Authorizaton**: (optional) defines authorization rules.

  - **Nodes files**:
  
    - **Waiting-room node**: dispatches clients to new game-rooms.
    - **Game-room node**: (optional) controls a newly created
      game-rooms. For example, matches players into groups, and saves the
      data to database.
    - **Bots nodes** (optional): simulate the activity of players on the
      server.
  
- **BROWSER**:

  - **Nodes files**:
  
    - **Player node**: runs on the browser of connected clients.
    - **Additional files**: HTML files, CSS, additional Javascript
      libraries, etc., that will served to the connected clients.

#### Configuration files

All configuration files are loaded by the `ServerNode` at
initialization time.

##### Package

It is named `package.json` and it must be found at the top of the game
root directory.

The file uses the same format of the node
[package manager](http://npmjs.org), and it includes all the game
metadata, such as name, general description, and requirements.


For a complete example refer to the
[package file of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/package.json).


##### Settings

It is named `game.settings.js` and it must be found inside the
`server/` directory of the game.

It contains all the settings of the game, and it will passed as an
input parameter to every game-room and browser-client export
function. Most of the options are game-dependent, however some are
pre-defined by nodeGame.

A nodeGame compulsary option is the `gamePaths` object. It contains
the paths to all the client-types available in the game:

```javascript
gamePaths: {
    logic:    "path/to/game.logic.js",
    player:   "path/to/game.player.js",
    bot:      "path/to/game.bot.js"
}
```

When a new client connects to the server a client-type is
automatically assigned to it. For example, clients connecting to che
player-endpoint of the channel are of type `player`, and clients
connecting to the admin-endpoint are of type `logic`. It is possible
to specify any number of of client-types, for example to emulate the
behavior of players with bots. See the
[Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-api),
for more information about how to connect bots to a waiting-room.

The settings file can optionally specify a `treatments` object,
defining new treaments. A treatment constitutes an independent set of
options that can assigned to a game-room upon creation. See the
[Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-api),
for more information about how to create new game-rooms with given
treatments.

```javascript
   // Global options ...
   
   GLOBAL_OPTION: "A",
   
   WAIT_TIME: 1000,
   
   treatments: {
        myTreat: {
            name: 'myTreat',
            fullName: 'My Treatment',
            description: 'Introduces extra options.',
            WAIT_TIME: 2000, // Overwrites default setting.
            EXTRA_OPTION: 'MY_OPTION' // Defines new setting.
        }
    }
```

For a complete example refer to the
[settings file of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/server/game.settings.js).

##### Channels (optional)

It is named `channels.js` and it must be found at the top of the game
root directory.

For a complete example refer to the
[channels file of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/channels.js).

##### Authorization (optional)

It is named `auth.js` and it must be found inside the `auth/`
directory of the game.

It defines the authorization rules of the channels owned by the game.

For extra documentation see the
[Authorization wiki-page](Authorization), and for a complete example
refer to the
[Authorization file of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/auth/auth.js).


#### Nodes files

Regardless to where they are executed (browser or server), all nodes
-- waiting-rooms, game-rooms, and players -- share the same API, so
called
[nodegame-client API](https://github.com/nodeGame/nodegame/wiki/nodegame-client-api).

##### Introduction to the nodegame-client API

In nodeGame, every node is a _client_ connected to the nodeGame
server. The waiting-room is a client, and the game-room is a
client. Obviously, browser connected remotely are also clients.

Typically, clients running on the server connect to the
administration-endpoint of a channel, while browsers connect to the
player-endpoint. Clients connected to the administration-endpoint are
called _logics_, and those connected to the player-endpoint are called
_players_.

Logics (waiting-rooms and game-rooms) run with higher privileges, and
have access to the
[Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-api)
to create new game-rooms.

For both logics and players, writing a game consists in: (i) defining
a sequences of game-stages, (ii) exchanging game-messages, within each
game-stage.

###### Defining Game-Stages

Game stages are defined with a subset of the nodegame-client API,
called the
[Stager API](https://github.com/nodeGame/nodegame/wiki/Stager-API). A
minimalistic game definition follows.

```javascript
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
        // Code to exchange messages here.
        return true;
    }
});

// Define the game plot.
stager.init()
    .next('instructions')
    .repeat('ultimatum', 3)
    .gameover();
```

A sequence of game stages defines the _Game Plot_. Clients can be
forced to synchronize on the same game stage or let free to advance
through all the stages of the game. Moreover, synchronization rules
can apply only to certain stages, or to a subset of clients in the
game.

For detailed documentation refer to the
[Stager API](https://github.com/nodeGame/nodegame/wiki/Stager-API).

###### Exchanging Game-Messages

The nodegame-client Message API allows to create and send
game-messages. Messages can be exchanged between players, or between a
player and a logic.

Some game-messages have a pre-defined meaning, and once delivered to
its recipient, they can automatically trigger an event. For example, a
game-message can pause or resume a game.

Of course, it is possible to write custom game-messages and custom
event-listeners.

To create a new game message, you can use the method
`node.msg.create`. It fills automatically all defaults, and only a few
parameters need to be specified.

```javascript
// Create a new message.
var myMsg = node.msg.create({
    to: 'receiver',
    text: 'myData',
    data: [ 0, 1, 2, 3 ]
});

// Sending the message previously created to 'receiver'.
node.socket.send(myMsg);

// Or, simply:
node.say('myData', 'receiver', [ 0, 1, 2, 3 ]);
```

On the recepient-side, you can catch incoming messages using
`node.on`:

```javascript
// 'receiver' node instance handle the incoming _DATA_ message
node.on.data('myData', function(msg) {
   // Do something with the data.
   console.log(msg.data); // [ 0, 1, 2, 3 ]
});
```

For detailed documentation refer to the
[nodegame-client API](https://github.com/nodeGame/nodegame/wiki/nodegame-client-api).

##### Waiting-Room

The purpose of a waiting-room is to listen for incoming connections,
create groups of players, and start new games.

The logic of a waiting-room needs to be implemented inside an export
function. It takes 3 input parameters: a nodegame-client object, a
server channel object, and the waiting-room object.

```js
// My first waiting room.
module.exports = function(node, channel, room) {
    // Waiting room code goes here.
};
```

The first task of a waiting room is to intercept whenever a player
connects or disconnects.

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

The waiting-room itself is a game and must be defined via the
nodegame-client API.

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
            // Code to spawn new game-rooms.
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
            version: '1.0.0'
        },
        plot: stager.getState()
    };
};
```

For a complete example of a waiting-room logic for nodeGame refer to the
[Waiting-room logic of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/server/game.room.js).

##### Game-room

The purpose of a game room is to handle the game-flow of a sub-group
of players currently connected to the nodeGame server. 

Typical tasks performed by a game-room logic are: player matching,
data processing, and saving the results of the game file system or
database.

The logic of a game-room is implemented exactly in the same way of the
logic of a waiting-room.

Notice that it is not necessary to create game-rooms, if the game is
played by a unique group, and it can it be handled completed by the
waiting-room.

For a complete example a game-room logic for nodeGame refer to the
[Game-room logic of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/server/game.logic.js).


##### Browser-clients (players)

Players connect with their browser to one channel of the nodeGame
server. If authorized, their connection is intercepted by the
waiting-room, and they start a new game immediately or wait for more
players to connect.

Typical tasks performed by a browser-client are: loading different
game frames, responding to the actions of the users during the game,
and sending back information to the server.

The control-logic of a browser-client is implemented in a very similar
way way of the logic of a waiting-room, but with some differences as well.

For a complete example of a browser-client for nodeGame refer to the
[Browser-client of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/server/game.client.js).


##### Additional files for the browser

A game usually includes additional files such as: an index page, other
HTML files defining the game screens, or external libraries, such as
jQuery. All such files should be placed inside the `public/` directory
of the game.


### Connecting to the server

Now that the server you have created a new game, and started the
server, you need to point the browser to the game home-page, usually
the `index.htm` page inside the `public/` folder.

#### Index.htm example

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

## License

Copyright (C) 2014 Stefano Balietti

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
