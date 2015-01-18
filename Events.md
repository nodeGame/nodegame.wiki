# Events

- status: incomplete (missing descriptors)
- version: 0.9.x

## Introduction

NodeGame is an asynchronous
[event-driven](http://en.wikipedia.org/wiki/Event-driven_programming)
framework, meaning that the flow of execution is determined by events
such as user actions (mouse clicks, key presses), and / or incoming
messages from the server.

Events are emitted using `node.emit()` and caught using `node.on()`.

It is possible to define any custom event, but some already reserved
by the nodeGame engine. The complete list follows.

## Alphabetical List

TODO: Add event descriptions.

Important! Some events can be disabled / enabled by the server and
client configuration options.

### Incoming Messages

The following events are fired whenever an incoming message is received.

- **in.say.ALERT**

- **in.say.DATA**

- **in.say.HI**

- **in.say.GAMECOMMAND**

- **in.say.LANG**

- **in.say.MCONNECT**

- **in.say.MDISCONNECT**

- **in.say.MLIST**

- **in.say.MRECONNECT**

- **in.say.PCONNECT**

- **in.say.PDISCONNECT**

- **in.say.PLAYER_UPDATE**

- **in.say.PLIST**

- **in.say.PRECONNECT**

- **in.say.REDIRECT**

- **in.say.SERVERCOMMAND**

- **in.say.SETUP**

- **in.say.STAGE**

- **in.say.STAGE_LEVEL**


### Internal Events

The following events are emitted when something happens internally (no
trigger from the server). Examples are: a callback function has been
executed, a new stage has been loaded, the game has been paused, etc.

- **BEFORE_PLAYING**:

- **BEFORE_GAMECOMMAND**

- **DONE**: the current step / stage is done, and the game _should_
    continue to the next one. If a `done` handler is registered in the
    stager, the function will be executed. If the `done` handler
    returns TRUE, the `STAGE_LEVEL` will be set to 100 (DONE), and the
    `REALLY_DONE` event will be emitted. See `REALLY_DONE`.

- **INIT**: the initialization function is about to be executed. See
    `game.start()`.

- **GAME_ALMOST_OVER**

- **GAME_OVER**

- **LANGUAGE_SET**

- **LOADED**

- **NODEGAME_GAMECOMMAND_start**

- **NODEGAME_GAMECOMMAND_resume**

- **NODEGAME_GAMECOMMAND_stop**

- **NODEGAME_GAMECOMMAND_restart**

- **NODEGAME_GAMECOMMAND_step**

- **NODEGAME_GAMECOMMAND_goto_step**

- **NODEGAME_GAMECOMMAND_clear_buffer**

- **NODEGAME_GAMECOMMAND_erase_buffer**

- **NODEGAME_READY**: the client has received a `HI` message from the
    server, and it is ready to create the session. This handler is
    executed _before_ the session and the player are actually created
    (unless diversely initialized).

- **PAUSING**

- **PAUSED**

- **PLAYER_CREATED**: The player was created in `node.player`. From
    now on, messages can be sent to server. See `node.createPlayer`
    and `node.startSession`.

- **PLAYING**

- **REALLY_DONE**: The stage / step was terminated, and the `done`
    handler returned TRUE. The game will now determine if it _should_
    continue immediately with the next step, or wait for other clients
    to be done as well.

- **RESUMING**

- **RESUMED**

- **STEPPING**

- **STEP_CALLBACK_EXECUTED**

- **SOCKET_CONNECT**

- **SOCKET_DISCONNECT**

- **UPDATED_PLIST**


### Outgoing Messages

All outgoing messages will fire an event of the type
_.[say|get|set].[target]_ in debug mode. (Note: this might become a
configuration option `emitOutMsg` in the future.)
