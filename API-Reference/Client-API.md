# nodeGame: game structure

- status: incomplete - porting from v0.5.x
- version: 0.9.x

## Brief API summary

By loading the _nodegame-client_ library you get access to the `node`
object. With the exception of the methods to access and write to the
file system, exactly the same methods are available in the browser and
in the server.

The `node` object exposes methods to exchange messages with other
remote `node` instances over the network. All the messages are routed
through the nodeGame server, and might be delivered or not depending
on the privileges of the sender.

The `node` object also contains 

## Exchanging Game Messages ocross the network

Every data exchange between `node` instances is made via [game messages](GameMessage). To create a new game message, you can use method  `node.msg.create`.
It fills automatically all defaults, and only a few parameters need to be specified.

```javascript

   // Creating a _DATA_ message.
   var myMsg = node.msg.create({
       to: 'receiver',
       text: 'myData',
       data: [ 0, 1, 2, 3 ]
   });
   
   // Show all default fields.
   console.log(myMsg);
   
   GameMsg {
        id: 735605,
        session: "2614842012990266", 
        action: "say",
        target: "DATA",
        to: "receiver",
        stage: GameStage {},
        action: "say",
        created: "8-11-2014 13:28:47 898",
        data: Array[4],
        forward: 0,
        from: "435250987065956",
        priority: 0,
        reliable: 1
   }
   
```

Once created, a message can be sent using the `node.socket.send` method, that takes the game message as input parameter.

```javascript

   // Sending the _DATA_ message previously created to 'receiver'.
   node.socket.send(myMsg);
   
```

When a remote `node` instance receive an incoming game message, the event "_in.[say|get|set].[target]_" is fired with the incoming message as input parameter.

```javascript

   // 'receiver' node instance handle the incoming _DATA_ message
   node.on.('in.say.DATA', function(msg) {
       if (msg.text === 'myData') {
           // Do something with the data.
           console.log(msg.data); // [ 0, 1, 2, 3 ]
       }
   });
```

Alternatively, it is possible to use the default shortcuts to send messages and handle them upon arrival. The code above can be simplied as follows:

```javascript

   // Sending the _DATA_ message previously created to 'receiver'.
   node.say('myData', 'receiver', [ 0, 1, 2, 3 ]);
   
   // 'receiver' node instance handle the incoming _DATA_ message
   node.on.data(, function(msg) {
       // Do something with the data.
       console.log(msg.data); // [ 0, 1, 2, 3 ]
   });
```

It is also possible to execute remote procedure calls on remote `node` instances. For example:

```javascript

   // On remote instance register an handler for "get.myData" events.
   node.on('get.myData', function(msg) {
        return [ 0, 1, 2, 3 ];
   });

   // Sending a  _get.DATA_ message to 'receiver'.
   node.get('myData', 'receiver', function(response) {
        // Do something with response.
        console.log(response); // [ 0, 1, 2, 3 ]
   });
   
```

## API Summary

### Connect to a server

| **Method**                         | **Meaning** |
| ---------------------------------- | --------------------------------------------------------------------------------------------------|
| `node.connect(<channel>, <conf>)`  | Connects to the specified channel endpoint. It accepts extra configuration options for the socket |


### Emitting and catching events locally

| **Method**                       | **Meaning** |
| -------------------------------- | ----------------------------------------------------------------------------|
| `node.emit('KEY', <params>)`     | Emits the event 'KEY' locally. Accepts any number of additional paramters. All registered event handlers on 'KEY' will be executed |
| `node.on('KEY', callback)`       | Registers an event handler callback that will be exectuted each time the event 'KEY' is triggered |
| `node.once('KEY', callback)`     | Registers an event handler callback that will be exectuted only the first time the event 'KEY' is triggered |
| `node.off('KEY', <callback>)`    | Removes all event handlers for event 'KEY', or just the specified callback    |


### Emitting and catching events over the network

| **Method**                         | **Meaning** |
| -----------------------------------| ----------------------------------------------------------------------------|
| `node.say('KEY', receiver, payload)`                   | Emits an event 'KEY' on a remote `node` object (receiver). Can send an optional paylod along with the event |
| `node.set('KEY', value, <to>)`                         | Saves a key-value pair into the memory of the `node` object of the logic of the game room. Optionally, the pair can saved into another `node` object |
| `node.get('KEY', callback, receiver, params, timeout)` | Emits the event 'KEY' on a remote `node` object (receiver); register a local event handler that will be executed when return value from the remote invocation is received |


### Aliases

| `node.alias('myalias', <event>, <modifier>)` | Creates a shortcut for registering event handlers for specific events. The alias will be available under `node.on.myalias`     |
| `node.on.data('KEY', callback)`       | Registers an event handler callback that will be exectuted when an incoming _DATA_ message is received.  |
| `node.on.data('KEY', callback)`       | Registers an event handler callback that will be exectuted when an incoming _DATA_ message is received.  |


Important! The `emit` method by itself does **NOT** send data to other players or the server. However, emitting particular types of events locally triggers other hooks which in turn send the data out. 


### Objects 

| **Objects**                    | **Meaning** |
| ------------------------------ | ----------------------------------------------------------------------------|
| node.game                      | The game currently loaded                                                   |
| node.game.memory               | The local database (see below for more details)                             |
| node.game.pl                   | The player list object of clients connected|
| node.msg                       | The msg generator object. Can create custom game messages |
| node.events                    | The event emitter object. Registers a executes function listeners |
| node.socket                    | The connection socket with the server |
| node.player                    | The player data for the client |

### nodegame-window and nodegame-widgets

In the browser the node-window object is also available under `window.W`.

| **Objects**                    | **Meaning** |
| ------------------------------ | ----------------------------------------------------------------------------|
| node.window                    | An helper object to interact with the browser window    |
| node.window.widgets            | A collection of reusable functions to             |

### Memory api

_node.game.memory_

| **Memory api**                 | **Meaning** |
| ------------------------------ | ----------------------------------------------------------------------------|
| .sort('payoff')          | Sort all entries by a property called _'payoff'_                            |
| .select('state', '>', '2.1')| Select only entries inserted after game state _'2.1'_ |
| .select('state', '=', this.previous()).join('player', 'player', 'CF', 'value') | Advanced operation |


The memory object is a special instance of the _NDDB_ database. 
For more information about the _node.game.memory_ API see the [NDDB home page](http://nodegame.github.com/NDDB/).

### JSUS

`node.JSUS` contains a collection of helper functions for diverse purpose, from randomization and sorting, to creation of a latin square. 
See the [JSUS home page](http://nodegame.github.com/JSUS/) for the full API.  
