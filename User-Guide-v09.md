# nodeGame User Guide

- status: porting from v. 0.5 incomplete
- version: 0.9.x

## Who should read this

This user guide covers the basic functionalities of the framework, and
offers a broad picture of nodeGame to the beginner.

## Introduction

nodeGame is a free, open source, event-driven Javascript framework for
on line, multiplayer games in the browser. 

It can run any type of game, however it is specially designed to run
_social experiments_, for studying both individual choices and
collective behavior.


### Targeted audience

nodeGame is designed to be as user-friendly as possible, but not
more. This means that with little programming skills is already
possible to create complex multiplayer games. On the other hand,
minimal programming skills are indeed required. This obviously entails
also some knowledge of Javascript, the programming language of the
browser. For beginner guides about Javascript you can look into:

- [A beginner tutorial](http://www.w3schools.com/js/)
- [A complete tutorial with exercises](http://javascript.info/)
- [An advanced (non-free) book](http://www.amazon.com/JavaScript-Good-Parts-Douglas-Crockford/dp/0596517742)

If you are familiar enough with Javascript you can proceed to the next
section, and learn how to setup the nodeGame server, how clients can
connect to it, and how to write games for nodeGame.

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

## The big picture

nodeGame is a modular framework composed by the following packages:

  * [nodegame-client](https://github.com/nodeGame/nodegame-client)
    handles the game-flow and the connection with the server.
  * [nodegame-window](https://github.com/nodeGame/nodegame-window)
    controls the browser window.
  * [nodegame-widgets](https://github.com/nodeGame/nodegame-widgets)
    collection of plugins to load at run-time in a game.
  * [nodegame-server](https://github.com/nodeGame/nodegame-server)
    hosts channels and game-rooms; serves static files; routes game
    messages.

Other relevant packages for nodeGame are:

 * [JSUS](https://github.com/nodeGame/JSUS) functional programming
   library used by nodeGame.
 * [NDDB](https://github.com/nodeGame/NDDB) default lightweight
   database.
 * [shelf.js](https://github.com/nodeGame/shelf.js) Persistence
   library to store client data in the browser
 * [descil-mturk](https://github.com/nodeGame/descil-mturk) Connector
   to the Amazon Mechanical Turk recruitment and payment service
   offered by ETH Zurich Decision Science Laboratory
   ([DeSciL](http://www.descil.ethz.ch/)). Requires a secret key
   issued by DeSciL.

## Compatibility

nodeGame client run smoothly on all major browsers.

nodeGame v. 0.9 is a major rewrite of the API, therefore is backward
incompatible with all previous versions.

## Run your first nodeGame game

  1. [Set up and start the server](#setting-up-the-server)
  2. [Create your game](https://github.com/nodeGame/nodegame/wiki/User-Guide#creating-a-game)
  3. [Connect to the server](#connecting-to-the-server)

### Set up and start the server

To start the server you need to create a launcher file, or use the
predefined one in the nodegame
[directory](http://github.com/nodeGame/nodeGame/launcher.js).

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

A `channel` consists in a unique endpoint for connecting clients, and
a separate endpoint for administration.

The `waiting-room` handles all incoming connections. It decides when
and how to start a new game-room, and which clients will take part in
the new game. The
[Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-channel-api)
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

In order to create a new game you need to write code that will be
executed in the server, and code that will be executed in the client.

- **SERVER**:

  - **Settings file**: specifies the main settings, treatments, paths
      to files, etc.
  - **Waiting-room node**: dispatches clients to new game-rooms.
  - **Game-room node**: (optional) controls a newly created
  game-rooms. For example, matches players into groups, and saves the
  data to database.
  - **Channels file**: (optional) defines channels and waiting-rooms.
  - **Authorizaton file**: (optional) defines authorization rules.
  - **Bots nodes** (optional): simulate the activity of players on the
      server.
  
- **Browser**:

  - **Player node**: runs on the browser of connected clients.
  - **Additional files**: HTML files, CSS, additional Javascript
  libraries, etc., that will served to the connected clients.

Regardless to where they are executed (browser or server), all nodes
-- waiting-rooms, game-rooms, and players -- share the same API, so
called
[nodegame-client API](https://github.com/nodeGame/nodegame/wiki/nodegame-client-api).

#### Introduction to the nodegame-client API

In nodeGame, every node is a _client_ connected to the nodeGame
server. The waiting-room is a client, and the game-room is a
client. Obviously, browser connected remotely are also clients.

Typically, clients running on the server connect to the administration
endpoint of a channel, while browsers connect to the player
endpoint. Clients connected to the administration endpoint are called _logics_,
and those connected to the player endpoint are called _players_.

Logics (waiting-rooms and game-rooms) run with higher privileges, and
have access to the
[Server Channel API](https://github.com/nodeGame/nodegame/wiki/server-channel-api)
to create new game-rooms.

For both logics and players, writing a game consists in: (i) defining
a sequences of game-stages, (ii) exchanging game-messages, within each
game-stage.

##### Defining Game-Stages

Game stages are defined with a subset of the nodegame-client API,
called the `Stager` API. A minimalistic game definition follows.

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

A sequence of game stages defines the `Game Plot`. Clients can be
forced to synchronize on the same game stage or let free to advance
through all the stages of the game. Moreover, synchronization rules
can apply only to certain stages, or to a subset of clients in the
game.

For detailed documentation refer to the
[nodegame-client API](https://github.com/nodeGame/nodegame/wiki/nodegame-client-api).

##### Exchanging Game-Messages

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

On the recepient-side, you can catch incoming messages unsing the 

```javascript
// 'receiver' node instance handle the incoming _DATA_ message
node.on.data('myData', function(msg) {
   // Do something with the data.
   console.log(msg.data); // [ 0, 1, 2, 3 ]
});
```

For detailed documentation refer to the
[nodegame-client API](https://github.com/nodeGame/nodegame/wiki/nodegame-client-api).

#### Waiting Room

A waiting room is unique for a channel, and can also be shared among
different games. For the purpose of this tutorial we will assume that
there is only one game associated with the waiting room.

The waiting room is defined inside an export function. It takes 3
input parameters: a nodegame-client object, a server channel object,
and the game room object.

```js
// My first waiting room.
module.exports = function(node, channel, room) {
    // Game room code goes here.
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
        plot: stager.getState()
    };
};
```

Optionally, the game room can define the authorization and client id
generation handlers.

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

For a complete example of waiting room see the Ultimatum game
[game.room.js](https://github.com/nodeGame/ultimatum/blob/master/server/game.room.js)
file.

#### Player and Logic code

**THE REST OF THIS GUIDE STILL NEEDS UPDATE**

Create a new directory inside one of the `games` folders, as defined
in the configuration of your nodeGame server. See
[nodeGame server configuration guide](https://github.com/nodeGame/nodegame/wiki/configure-nodegame-server)
if you are unsure how to setup a `games` folder. This folder will
contain all the necessary files to run your game.

The structure of the game directory varies depending on the game
design. However, it will usually contain:

  - [the package.json file](#package.json)
  - [the client logic](#client-logic)
  - [the server logic](#server-logic)
  - [additional files](#additional-files) (e.g. images and HTML files)

### Package.json

This file contains contains all the game metadata, such as name,
general description, dependencies and requirements. If this file is
missing, nodeGame server will be unable to load the game.

An example
[package.json](https://github.com/nodeGame/ultimatum/blob/master/package.json)
file is available in the Ultimatum game folder.

#### Client logic

This is the Javascript file that takes care of loading the different
game screens, and registering the actions of the players during the
game, and sending back information to the server.


#### Server logic

This is the Javascript file responsible for all the backend
processing. Here you can implement player matching, data processing,
and save the results of the game to an output file.  Notice that this
file is not strictly necessary, specially for single player games.

#### Additional files

A game usually includes additional files such as: an index page, other
HTML files defining the game screens, or external libraries, such as
jQuery.  Files that should not be accessible, such as the server
logic, should be placed in a directory named `server` inside the game
directory. The content of this directory is private and will not be
served by the HTTP server.

#### The game object

Both server and and client logic files are instances of game
objects. **TODO: UPDATE HERE**

Detailed documentation available about the game object and its
[structure](https://github.com/nodeGame/nodegame/wiki/game-structure).

For complete, extensively commented examples see the following files
in the "Ultimatum Game" repo:

  - [Game Client](https://github.com/nodeGame/ultimatum/blob/master/server/includes/game.client.js)
  - [Game Logic](https://github.com/nodeGame/ultimatum/blob/master/server/includes/game.logic.js)

### Connecting to the server

Now that the server is running, and that a new game folder was
created, we need to point our browsers to the our game page, usually
called `index.html`.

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

The above example shows a piece of HTML code containing four
Javascript scripts. However, it is not necessary to call the _connect_
method if a single game is loaded locally.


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
