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

- **BEFORE_PLAYING**

- **BEFORE_GAMECOMMAND**

- **DONE**

- **INIT**

- **LANGUAGE_SET**

- **LOADED**

- **GAME_ALMOST_OVER**

- **GAME_OVER**

- **NODEGAME_GAMECOMMAND_start**

- **NODEGAME_GAMECOMMAND_resume**

- **NODEGAME_GAMECOMMAND_stop**

- **NODEGAME_GAMECOMMAND_restart**

- **NODEGAME_GAMECOMMAND_step**

- **NODEGAME_GAMECOMMAND_goto_step**

- **NODEGAME_GAMECOMMAND_clear_buffer**

- **NODEGAME_GAMECOMMAND_erase_buffer**

- **NODEGAME_READY**

- **PAUSING**

- **PAUSED**

- **PLAYER_CREATED**

- **PLAYING**

- **REALLY_DONE**

- **RESUMING**

- **RESUMED**

- **STEPPING**

- **STEP_CALLBACK_EXECUTED**

- **SOCKET_CONNECT**

- **SOCKET_DISCONNECT**

- **UPDATED_PLIST**
