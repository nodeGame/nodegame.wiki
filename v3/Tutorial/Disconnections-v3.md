- status: incomplete
- version: 3.x
- follows from: [Authorization Rules](Authorization-Rules-v3)


**Ehm...sorry, this wiki page is under construction!**

## Overview

In every online experiment, deciding how to handle dropouts is
key. nodeGame offers a standard solution and a large array of
customization options.

### Size-Handlers

The easiest way to handle dropouts is to setup a size-handler as a
[step property](https://github.com/nodeGame/nodegame/wiki/Client-Types-v3#step-properties). Size-handlers
are fired when a change in the size of the player list takeThere
are three types of size-handlers:

* **minPlayers**: checked whenever a player disconnects.

* **maxPlayers**: checked whenever a new player connects or
    reconnects.

* **exactPlayers**: checked whenever a player disconnects or a new
  player connects. Important: it cannot be defined if `minPlayers` or
  `maxPlayers` are set.

All the size-handlers follow the same syntax. The value can be a
number (_threshold_), or an array containing up to three elements
ordered as follows:

1. _threshold_: the desired value of min/max/exact connected players.

2. _threshold\_cb_: a callback executed when the specified threshold
is passed.

3. _recovery\_cb_: a callback executed when the number of connected
players is correct again (viz. after _threshold\_cb_ was executed
once).

#### Default behavior when a size handler is set.

When a min|max|exact threshold is hit, the following steps are taken:

1. The game is paused for 30 seconds.

2. A message is displayed informing all connected clients of the
situation.

3. If the correct number of players is not restored in time, the game
is resumed normally.

4. Otherwise, if a _threshold_cb_ was defined, it is executed. Here,
the game developer could terminate the game, replace the player with a
bot or do nothing.

5. If the correct number of connected players is restored after
_threshold_cb_ is executed once, then the _recovery\_cb_ is executed
(if one is defined).

It is possible to customize the default waiting time, and text
displayed while the game is paused in file `game/game.settings.js` by
defining  the following variables:

* **WAIT\_TIME**: The amount of seconds to wait for a player to
reconnect. Default 30.

* **WAIT\_TIME\_TEXT**: The text to display when on screen to the
    other players. 
   
### Restoring the game state in reconnecting client

When a client reconnects after a disconnection the following steps are
taken:

1. The game room in which the player was at the moment of
disconnection is looked-up. If no longer existing, the client will
either disposed or treated as a new connections, depending on the
channel settings.

2. The stage in which the player disconnected and the current logic's
stage are compared. If `sameStepReconnectionOnly` is enabled (default
FALSE), then the client is disposed if the stages are different.

2. The client is setup again (the `node.game` object will be
replaced).

3. If a language different from English was set for the client, i

## Next

* [Learn about how to dynamically create pages and views](Views-v3)

## Go Back to 

* [Home](Home)
