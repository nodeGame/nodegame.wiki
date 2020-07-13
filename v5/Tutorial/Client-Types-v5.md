- status: complete
- version: 5.x
- follows from: [Game-Sequence](Game-Sequence-v5)

## Overview

Client types are particular implementations of a
[game sequence](Game-Sequence), and each one can be radically
different depending on what its purpose is. Two client types are
mandatory: _player_ and _logic_.

The _player_ type is assigned to participants connecting to the
experiment with a browser. It has the purpose to load the pages of the
game, to handle users' interaction with the screen (e.g. the movement
of the mouse, or the click on a button) and to exchange messages with
the server.

The _logic_ type is executed on the server and controls the flow of
operations of a game room, such as creating sub-groups, accessing
external datasets, handling player disconnections, etc. Its
implementation obviously varies depending on the experimental design.

Other optional client types can be defined, for example to create
automated players (bots), used to interact with human participants, or
to test the correct functioning of the experiment.

## Implementation

Each client type is defined in a separate file inside the
`game/client_types/` directory. So, for example:

- the _player_ client type is defined in: `game/client_types/player.js`,
- the _logic_ client type is defined in: `game/client_types/logic.js`.

Client types are constructed by adding properties to the "empty"
stages and steps created in the game sequence, and available through
the [stager object](Stager-API-v5).

### Defining a client type

Each client type begins with a function definition:

```javascript
module.exports = function(treatmentName, settings, stager, setup, gameRoom) {
```

where the input parameters mean:

* **treatmentName**: the name of the treatment (chosen by the waiting room)
* **settings**: the game variables associated with the chosen
treatment (as in `game.settings.js`)
* **stager**: a stager object initialized with the sequence from
    `game.stages`,
* **setup**: the nodeGame setup (as in `game.setup.js`)
* **gameRoom**: a reference to the game room object.

The task of the game developer here is to add/extend the properties of
each step (as defined in the game sequence) using the api
`stager.extendStep`.

```javascript
stager.extendStep('instructions', {
    // Injecting a game variable into the instructions step.
    coins: settings.COINS
});
```

### Step Properties

Game developers can define their step properties (as many as needed), but some names are reserved by the nodeGame engine for special purposes. The most important reserved properties are:

 * **frame**: url of the page to load, or an object containing options, or a callback returning an object or an url.
 * **cb**: the callback (cb) function to be executed after the frame
 is loaded, but before the player can interact with it.
 * **done**: callback function executed after `node.done` (example below).
 * **timer**: duration of current step (in milliseconds).
 * **timeup**: callback function executed when the timer expires.
 * **init**, **exit**: callback functions executed at the beginning and end of a step or stage (example below).

 #### Done callback

The done callback receives the same input parameters of `node.done` and can modify them or completely halt the procedure to terminate the current step if some conditions are not satisfied.

 ```javascript
 stager.extendStep('instructions', {
     cb: function() {
        // In this example, we just call node.done after 2 seconds.
        setTimeout(function() {
            // The value passed to node.done is evaluated by the done callback.
            node.done({ foo: 'bar' });
        }, 2000);
     },
     // The done callback evaluates if conditions for terminating the
     // current step are satisfied and/or modifies done parameters.
     done: function(results) {
         // results is equal to { foo: 'bar'}.         
         // If some conditions are not satisfied, the done callback can
         // block the execution by returning false.
         if (results.foo !== 'bar') return false;
         // The done callback can also modify the results that will sent
         // to the server.
         results.foo = 'bar2';
         return results;
         // Notice: for retro-compatibility returning true is ignored and
         // not sent to the server. If you need to send a truthy value,
         // consider sending 1, or [true].
     }
 });
 ```

#### Frame property validity.

By default, a frame is reloaded only between consecutive stages, or consecutive
rounds. This means that within the same stage, subsequent steps will continue
using the same frame loaded at step 1 of the stage.

#### Init and Exit callbacks

It is possible to execute callbacks just before and after a certain
step is executed. Just add the `init` and `exit` properties to the
step object. For example:

```javascript
stager.extendStep('instructions', {
    init: function() {
        // See the next section of the tutorial
        // to know more about the `node.on` command.
        node.on('myEvent', function() {
             console.log('I am valid only during this step');
        });
        console.log('I am executed before the step callback');
    },
    exit: function() {
        console.log('I come after the step is done, before new ones begins.');
    }
});
```

Likewise, it is possible to add `init` and `exit` callbacks to the
stage object as well.

### The inheritance chain

An inheritance chain is defined for global, stage and step
properties. That is, steps inherit all the properties defined by the
stage in which they are included; stages inherit all "default"
properties defined at the stager level. For example, if we define the
property coins as follows:


```javascript
stager.setDefaultProperty("coins", 100);
stager.extendStage("game", { coins: 200 });
stager.extendStep("decision", { coins: 50 });
```
**Noted:** Globals are properties defined with: stager.setDefaultProperty

Then, during the game, invoking `node.game.getProperty("coins")` would
return 50 in step "decision", 200 in steps "results" inside the "game"
stage, and 100 in any other step.

**Important!** Properties `init` and `exit` are not inherited.


#### Event listeners validity

Event listeners are functions that are executed when a given event takes place (for instance a mouse click). nodeGame event listeners are registered with the `node.on` api, you can check some examples [here](Data-Exchange-Examples).

Event listeners follow the same inheritance rule of step properties. That is, event listeners registered inside the init (or callback) function of a
stage / step are valid only for the duration of the stage / step. To
register an event listener valid throughout the game, set an
initialization function of the game.


```javascript
stager.setOnInit(function() {
    // When the event 'myEvent' is fired, this code is executed.
    node.on('myEvent', function() {
        console.log('I am valid throughout the whole game.');
    });
});
```

## Next

[Step Callback Functions](Step-Callback-Functions-v5)

## See Also

- The full [Stager API](Stager-API-v5)
