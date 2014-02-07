# nodeGame User Guide

- status: porting from v. 0.5 incomplete
- version: 0.9

## Disclaimer

The following documentation refers to nodeGame v. 0.9, that is **not** yet officially released.

nodeGame v. 0.9 is a major rewrite of both the engine and the API. Therefore is backward incompatible with previous version v. 0.4 and 0.5.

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

See [README](https://github.com/nodeGame/nodegame/blob/master/README.md) at the top of the nodeGame repository root directory. 

## Understanding nodeGame

This guide will walk you through all the steps necessary to run a nodeGame game:

  1. [Create a launcher file](#setting-up-the-server)
  2. [Create a game](https://github.com/nodeGame/nodegame/wiki/User-Guide#creating-a-game)
  3. [Connect to the server](#connecting-to-the-server)
  4. [Analyze the results](#analyzing-the-results)


### Setting up the server

In order to run the server you will need to write a small launcher file.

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
        logicPath: 'path/to/gameroom/logic.js,
        name: 'gameRoom'
    });
```

In the above example:

- the `require` directive import the nodegame-server module;
- a `ServerNode` object with a given name is created listening on port 8080 (by default) 
- a _channel_ is added to the server; a channel binds a route to a specific game. It contains two end-points: for users and administrators.

The `ServerNode` object accepts a configuration object as input parameter. Moreover, it is possible to write separate configuration files for different features of the server.
Detailed documentation available: [nodeGame server configuration guide](https://github.com/nodeGame/nodegame/wiki/configure-nodegame-server).

### Creating a game

Create a new directory in one of the `games` folder, as defined in the configuration of your nodeGame server. This folder will contain all the necessary files to run your game.

The structure of the game directory varies depending on the game design. However, it will usually contain: 

  - [the package.json file](#package.json)
  - [the client logic](#client-logic)
  - [the server logic](#server-logic)
  - [additional files](#additional-files) (e.g. images and HTML files)

### Package.json

This file contains contains all the game metadata, such as name, general description, dependencies and requirements. If this file is missing, nodeGame server will be unable to load the game. 

An example [package.json](https://github.com/nodeGame/nodegame/blob/master/games/ultimatum/package.json) file is available in the Ultimatum game folder. 

#### Client logic

This is the Javascript file that takes care of loading the different game screens, and registering the actions of the players during the game, and sending back information to the server.
This file will be included in an HTML page, and loaded automatically.

#### Server logic

This is the Javascript file responsible for all the backend processing. Here you can implement player matching, data processing, and save the results of the game to an output file.  
As an alternative, you can embed the server logic in one of the client files, and in this case you do not need to write a separate file. However, this is discouraged for security reason.   
Notice also that this file is not strictly necessary for single player games. 

#### Additional files

A game usually includes additional files such as: an index page, other HTML files defining the game screens, or external libraries, such as jQuery. 
Files that should not be accessible, such as the server logic, can be placed in a directory named `server` inside the game directory. The content of this directory is private and will not be served by the HTTP server.

#### The game object

Both server and and client logic files are instances of game objects. A game object defines a sequence of game _states_. Each state defines a set of local variables, the screens that will be shown, and the rules that will apply to user actions.

States can be repeated for a certain number of rounds, and divided in sub-states, called _steps_. It is possible to associate properties to each game state, however they may depend on the additional modules installed with nodeGame. Common extensions are the `timer`, or `done`.

Detailed documentation available about the game object and its [structure](https://github.com/nodeGame/nodegame/wiki/game-structure).

For complete, extensively commented examples see:

  - the [Ultimatum client](https://github.com/nodeGame/nodegame/blob/master/games/ultimatum/Ultimatum.js) file in the `games` folder.
  - the [Ultimatum logic](https://github.com/nodeGame/nodegame/blob/master/games/ultimatum/server/logic.js) file in the `games/server` folder.

### Connecting to the server

Now that the server is running, and that a new game folder was created, we need to point our browsers to the our game page, usually called `index.html`.

```html
    <!doctype html>
    <title>nodeClient Example</title>
    <body>
    <script src="/socket.io/socket.io.js"></script> 
    <script src="/javascript/nodegame-full.js" charset="utf-8"></script>
    <script src="Ultimatum.js" charset="utf-8"></script>
    <script>
      window.onload = function(){
        var conf = {
          player: {
            name: 'Player_1',
          }
          url: '/ultimatum'
        };
        node.play(conf, new Ultimatum());
      }
   </script>
   </body>
```

The above example shows a piece of HTML code containing four Javascript scripts. They are all necessary for the correct loading of the game.


Clients do not necessarily need to connect with the browser, or to be human. In fact, the server logic is just a bot-player connected to right end point of the server (notice the '/admin' in the url option). 

```js
    var UltiBot = require('ultimatum-bot'); // path/to/ultimatum-bot
    var node = require('nodegame-client'); 

    var conf = {
      player: {
        name: 'Player_Bot',
      },
      url: 'http://localhost:8080/ultimatum/admin'
    };
    node.play(conf, new UltiBot());
```

As you could see, both files are rather similar, and the main difference concerns how to import the nodeGame library.

### Analzying results

When nodeGame is executed on the server as a Node.js process it can access the file system. This makes possible to save the results of a game as a JSON or csv file. The following commands are useful:

```javascript
// saves the memory as a beautified JSON object
node.game.memory.save('myresults.nddb'); 

// saves the game database as csv file 
node.memory.dump('myresults.nddb');

// saves all the keys in database in separated csv files (by state, by player, by key)
// inside directory ./out/
node.memory.dumpAllIndexes('./out/');
```

Saved results can be loaded later in a new game database with the following commands

```javascript
// Node.js enviroment
// load nodegame-client
var nodegame-client = require('nodegame-client');
var GameDB = nodegame.client.GameDB;

var db = new GameDB();
db.load('myresults.nddb');

// Find top 10 items with key 'foo' greater than 100
db.select('foo', '>', 100).limit(10);

// Select only entries created during game state '3.1.1'
// Join entried from the same player
// Inject a new property called 'joined', containing only key named 'key'
// Fetch the results
db.select('state', '=', '3.1.1')
  .join('player', 'player', 'joined', 'key')
  .fetch();
```
More on the database API available on the (NDDB.js)[http://nodegame.github.com/NDDB/docs/nddb.js.html] website.



## Further reading



This little guide is far from being complete. 
You can find additional information in the [wiki](https://github.com/nodeGame/nodegame/wiki) of this repository. 

## Other packages

Two additional packages - already shipped with the default installation of nodegame - extend the capabilities of _nodegame-client_:

  * [nodegame-window](https://github.com/nodeGame/nodegame-window) 
  * [nodegame-widgets](https://github.com/nodeGame/nodegame-widgets)



## License

Copyright (C) 2014 Stefano Balietti

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
