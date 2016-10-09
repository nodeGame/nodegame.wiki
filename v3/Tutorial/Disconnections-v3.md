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

* **maxPlayers**: checked whenever a new player connects (notice
  re-connections must be handled separately)

* **exactPlayers**: checked whenever a player disconnects or a new
  player connects (notice re-connections must be handled
  separately). Important: it cannot be defined if `minPlayers` or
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



In file `game/game.settings.js` the following options control what
action to take when a player disconnects.


* **WAIT\_TIME**: The amount of seconds to wait for a player to
reconnect. Default 30.

* **WAIT\_TIME\_TEXT**: The text to display when on screen to the
    other players. Default: `One or more players disconnected. If they
    ' + 'do not reconnect within <span id="ng\_pause\_timer">' +
    waitTime + '</span> seconds the game will be terminated.`
    
## Next

* [Learn about how to dynamically create pages and views](Views-v3)

## Go Back to 

* [Home](Home)
