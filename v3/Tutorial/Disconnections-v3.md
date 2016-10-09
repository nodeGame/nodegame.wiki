- status: incomplete
- version: 3.x
- follows from: [Authorization Rules](Authorization-Rules-v3)


**Ehm...sorry, this wiki page is under construction!**

## Overview

In every online experiment, deciding how to handle dropouts is
key. nodeGame offers a standard solution, and a large array of
customization options.

### Size-Handlers

The easiest way to handle dropouts is to setup a size-handler as a
[step property](https://github.com/nodeGame/nodegame/wiki/Client-Types-v3#step-properties).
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
