# nodeGame: Game Structure

- status: incomplete

## Brief API summary

By loading the _nodegame-client_ library you get access to the `node` object.

### Connecting to a server

- `node.connect(conf, game)`<br/>
  Connect to the url given in conf and start the game.
- `node.play(conf, game)`<br/>
  _Deprecated_ The same as node.connect.


### Emitting and catching events

- `node.emit('KEY')`<br/>
  Generic hook for emitting an event locally.
- `node.set('KEY', value)`<br/>
  Saves a key value pair to the server memory object.
- `node.say(value, 'KEY', player)`<br/>
  A generic piece of information is sent out to the players or to the server.
- `node.get('KEY', callback)`<br/>
  Request something to the server, and then executes the callback.
- `node.on('KEY', callback)`<br/>
  Execute function whenever an event 'KEY' is triggered.


Important! The `emit` method by itself does **NOT** send data to other players
or the server. However, emitting particular types of events locally triggers
other hooks which in turn send the data out.


### Objects

- `node.game`<br/>
  The game currently loaded.
- `node.game.memory`<br/>
  The local database (see below for more details).
- `node.game.pl`<br/>
  The player list object of clients connected.
- `node.msg`<br/>
  The msg generator object. Can create custom game messages.
- `node.events`<br/>
  The event emitter. Registers and executes function listeners.
- `node.socket`<br/>
  The connection socket with the server.
- `node.player`<br/>
  The player data for the client.

### nodegame-window and nodegame-widgets

In the browser the nodegame-window object is also available as `window.W`.

- `node.window`<br/>
  A helper object to interact with the browser window.
- `node.window.widgets`<br/>
  A collection of widgets.

### Memory API

`node.game.memory`

- `.sort('payoff')`<br/>
  Sort all entries by a property called _'payoff'_.
- `.select('state', '>', '2.1')`<br/>
  Select only entries inserted after game state _'2.1'_.
- `.select('state', '=', this.previous()).join('player', 'player', 'CF', 'value')`<br/>
  Advanced operation.


The memory object is a special instance of the _NDDB_ database.
For more information about the _node.game.memory_ API see the
[NDDB home page](http://nodegame.github.com/NDDB/).

### JSUS

`node.JSUS` contains a collection of helper functions for diverse purpose, from
randomization and sorting, to creation of a latin square.
See the [JSUS home page](http://nodegame.github.com/JSUS/) for the full API.
