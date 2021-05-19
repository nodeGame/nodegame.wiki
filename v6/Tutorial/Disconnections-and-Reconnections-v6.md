- status: complete
- version: 6.x
- follows from: [Automated Players](Automated-Players-v6)

## Available Methods for Handling Disconnections

In every online experiment, deciding how to handle disconnections
(i.e., dropouts) is a key. nodeGame offers a standard solution and many customization options.

<a name="channel"></a>
### Channel Reconnection Options

Reconnections can be enabled/disabled in file
`channel/channel.settings.js`, by changing the following options:

* **enabledReconnections**: If TRUE, reconnections are enabled
    (default TRUE).

* **sameStepReconnectionOnly**: If TRUE, reconnections are enabled
    only within the same game step (default: FALSE).

* **disposeFailedReconnections**: If TRUE, clients that tried to
    reconnect but failed are disposed. If FALSE, failed reconnections
    are treated as new connections (default FALSE).  A reconnection
    can fail for any reason, but in particular, if:
    - parameter `enabledReconnections` is FALSE.
    - parameter `sameStepReconnectionOnly` is TRUE, and the
    client's stage and the logic's stage are different.
    - the room in which the client was before the
      disconnection is no longer existing.

### Size-Handlers

A more precise way to handle dropouts is to setup a size-handler as a
[step property](https://github.com/nodeGame/nodegame/wiki/Client-Types-v6#step-properties). Size-handlers
are fired when a change in the size of the
[player-list](PlayerList-v6) takes place. There are three types of
size-handlers:

* **minPlayers**: fired when a player disconnects.

* **maxPlayers**: fired when a player connects or reconnects.

* **exactPlayers**: fired when a player
  connects/disconnects/reconnects. _Important_: it cannot be defined
  if either `minPlayers` or `maxPlayers` is set.

All the size-handlers follow the same syntax. Their value can be a
number (_threshold_), or an array containing up to three elements
ordered as follows:

1. _threshold_: the desired value of min/max/exact connected players.

2. _threshold\_cb_: a callback executed when the specified the number of connected players is larger or smaller than the threshold (e.g., less than minPlayers, or more than maxPlayers, or different from exactPlayers).

3. _recovery\_cb_: a callback executed after that _threshold\_cb_ was fired once and the number of connected players is correct again.

```js
    // In logic.js

    // Size-handler for all steps.
    stager.setDefaultProperty('minPlayers', [
        // Game must have at least 4 players.
        4, 
        
        // If less than 4 player after timeout, to the questionnaire step.
        function() {
            node.game.gotoStep('questionnaire'); 
        },
        
        // If the game was temporarily less than 4 players and
        // then it returned to 4 players before the timeout expired.
        function() { 
            // Do something.
        } 
    ]);
```

#### Default behavior when a size handler is set.

When a min|max|exact threshold is hit, the following steps are taken:

1. The game is paused (default: for 30 seconds).

2. A message is displayed informing all connected clients of the
situation.

3. If the correct number of players is not restored in time, the game
is resumed normally.

4. Otherwise, if a _threshold\_cb_ was defined, it is executed. Here,
the game developer could terminate the game, replace the player with a
bot or do nothing.

5. If the correct number of connected players is restored after
_threshold\_cb_ is executed once, then the _recovery\_cb_ is executed
(if one is defined).

It is possible to customize the default waiting time, and text
displayed while the game is paused in file `game/game.settings.js` by
defining  the following variables:

* **WAIT\_TIME**: The amount of seconds to wait for a player to
reconnect. Default 30.

* **WAIT\_TIME\_TEXT**: The text to display when on screen to the
    other players.

<a name="reconnect"></a>
### The Reconnect Callback

The _reconnect_ callback is a fine-grained recovery method for
bringing reconnecting clients back into the game. For instance, it may send back any message missed while disconnected or execute a custom function on the reconnecting clients to re-init the game before resuming.

The _reconnect_ callback is specified as a
[step property](https://github.com/nodeGame/nodegame/wiki/Client-Types-v6#step-properties) of the logic and may accept the following values.

#### Default callback

The default callback is enabled by setting this option to `true`, and it will resend all messages sent in the current step.

#### Custom callback

It is a user-defined function that receives two input parameters:

* _player_: the object representation of the player that just
  reconnected,
* _reconOptions_: a pre-initialized object containing the reconnection
  options to be sent to the reconnecting client.

The _reconnect_ callback must decorate the _reconOptions_ object with
the properties necessary to resume the game properly. The
following properties have a special meaning:

* **plot**: an object whose properties will replace the step
    properties of current step. It is prefilled with the following properties:
    - "timer": the time left in current step,
    - "role": the role of the client in current step (if any),
    - "partner": the partner of the client in current step (if any).

* **cb**: a function called in the reconnecting client to prepare it for  
    resuming the game. It receives the _reconOptions_ object
    as input parameter.

* **targetStep**: this option is preset by the server, and should not
    be modified. The step of reconnection for the client. Default: the
    step in which the client disconnected, or the step at which the
    logic currently is, if more advanced.

* **willBeDone**: this option is preset by the server, and should not
    be modified. If TRUE, the client calls `node.done()` immediately
    after resuming. However, the `done` handler is not invoked, and no
    "set" message is sent to the server (supposedly, the client
    disconnected while being DONE in current step and this information
    has already been sent to the server).

* **beDone**: this option is preset by the server, and should not be
    modified. If TRUE, it makes game done immediately when entering a step (no
    frame loaded, no callback executed like in `willBeDone`).

Finally, if the _reconnect_ callback returns FALSE, then the
reconnection procedure is ended immediately and the client is disposed.

##### Example

If the reconnecting client is expecting to access a value stored in a previous step (e.g., `node.game.counter`), the reconnect callback would decorate the _reconOptions_ object as follows:


```js
stager.extendStep('game', {
    reconnect: function(player, reconOpts) {
        reconOpts.counter = 100;
        reconOpts.cb: function(reconOpts) {
            node.game.counter = reconOpts.counter;
        };
    }
});
```

## Simulating Reconnections

To test the if your reconnections are working correctly, you can simulate disconnections and reconnections inserting the following code in any step of `player.js`. 

```js
node.socket.disconnect();
node.game.stop();
node.timer.random(2000, 4000).exec(function() {
    node.socket.reconnect();
});
```
To conditionally execute disconnections, see how to create [probabilistic events](Timer-API-v6#probabilistic-events) with the Timer API.

## What Happens When a Client Attempts to Reconnect

When a client reconnects after a disconnection the following steps are
taken:

1. The game room in which the player was at the moment of
disconnection is looked-up. If no longer existing, the client is
either disposed or treated as a new connection, depending on the
[channel settings](#channel).

2. The stage in which the player disconnected and the current logic's
stage are compared. If `sameStepReconnectionOnly` is enabled in the
channel settings (default FALSE), then the client is disposed if the
stages are different.

3. The client is setup again (the `node.game` object is
recreated). Language settings are also sent, if different from
English.

4. The client is initialized, but the game is not started yet.

5. If a _[reconnect](#reconnect)_ step property is set in the logic,
it is executed. If it returns FALSE, the client is disposed.

6. The reconnection options, as prepared by the _reconnect_ callback
are sent to the client, including the current value of the step timer,
any modification to the plot object.

7. The client is advanced to the proper reconnecting step: either the
step of in which the disconnection had happened, or the current
logic's step, whichever is more ahead in the game sequence.

8. If any size-handler is defined, it is evaluated. If the number of
players is still not correct, the reconnecting client is immediately
paused.

## Replacing Disconnected Players with Bots.

To replace a disconnected player with a bot refer to the [Server
API](Server-API-v6).

## Next

* [PushManager](PushClients-v6)

## Go Back to

* [Home](Home)
