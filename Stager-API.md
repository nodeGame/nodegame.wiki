# Stager API

- status: complete
- version: 0.9.x

## Overview

The Stager API is used to define the steps and stages of a game, and
create the game sequence.

A *stage* defines the settings that are currently active in the game,
for example the pages are loaded, the step-rules, the event-listeners,
additional libraries, etc.

Stages are futher divided in *steps*, which correspond to the base
unit of execution of a game.

## Using the Stager API

### Create a Stager Object

Load the nodegame-client library and request a new stager instance.

```javascript
var ngc = require('nodegame-client');
var stager = ngc.getStager();
```

The method accepts an optional configuration object. This is useful to
extend an existing stager, for example, when a game-sequence has to be
adapted to the client-type (player, logic, or bot).

### Stages and Steps

A `step` is the base unit of execution of a game. It consists of a
unique identifier, and a callback function.

Steps are grouped together in stages. A `stage` consists of a unique
identifier and an array of steps. The order of the steps in the array
defines the order of execution of the steps within the stage.

Steps needs to be added to the stager before they can be included in a
stage.

```javascript
// Adds three steps to the stager (callback functions  already defined).
stager.addStep( { id: 'step1', cb: callback1 } );
stager.addStep( { id: 'step2', cb: callback2 } );
stager.addStep( { id: 'step3', cb: callback3 } );

// Add one stage to the stager.
stager.addStage({
    id: 'mystage',
    steps: [ 'step1', 'step2', 'step3' ]
});
```

### Defining the Game-Sequence

Once all stages have been added to the stager, the game-sequence can
be created using the game-workflow commands: `init`, `next`, `repeat`,
`loop`, `doLoop`, `gameover`.

The definition of the game-sequence must always starts with `init`,
end it can be optionally ended by `gameover`. In between, the unique
identifiers of the stages are incapsulated in game-workflow commands,
such as: `next`, `repeat`, `loop`, `doLoop`. All methods besides
`gameover` can be chained together, and the order in which they are
chained defines the game sequence. Explanations of available workflow
commands:

* `init()`: Starts / resets sequence.
* `gameover()`: Ends the sequence.
* `next(id)`: Adds a normal stage.
* `repeat(id, nRepeats)`: Adds a repeated stage.
* `loop(id, func)`: Adds looped stage. The given stage will be
   repeated as long as the `func` callback returns `TRUE`. If it
   returns `FALSE` on the first time, the stage is never executed. If
   no callback function is specified the loop is repeated
   indefinitely.
* `doLoop(id, func)`: Adds a looped stage block. Exactly as the `loop`
  command, but the loop is executed at least once.

Stages need to be added to the stager _before_ starting using them to
create the sequence. If the name of a stage is not found by the
stager, an empty stage containing only one step will be created with
the same name.


```javascript
stager.init()
      .next('mystage') // Adds a stage with three steps.
      .next('emptystage') // Creates and adds an empty stage.
      .gameover()
```

### Init and Gameover

It is possible to specify an init and clean-up function executed when
the stager is entering the `init` and `gameover` state of the sequence.

* `setOnInit(func)`: Sets the init function. The function will be
called as soon as the game is instantiated, i.e. at stage 0.0.0. Event
listeners defined here stay valid throughout the whole game, unlike
event listeners defined inside a stage / step, which are valid only
within the specific stage / step.

* `setOnGameover(func)`: Sets the gameover function. This function is
called after the last stage of the game-sequence is terminated.


### Properties

Stages and steps can contain additional properties that will be used
during the game. Such properties are all optional, and serve for
different purposes. 

Steps automatically inherit all the properties that are defined by the
stage in which they are included.

Here is the list of standard nodeGame properties and their explanation:

* `timer`: number|object <br>
   Configures the Visual Timer object, if any. If the parameter is a
   number, it specifies the duration of the timer in milliseconds. If
   object, it allows full configuration of the timer. For details, see
   [Visual Timer](VisualTimer-Widget).
   
* `done`: function <br>
   Performs a final checking before stepping. The function will be
   executed when `node.done()` is called, and if it returns `TRUE`,
   the step-rule will be invoked, otherwise the stepping process is halted.
   
* `stepRule`: function|string <br>
   Defines the condition for the client to enter into the next step / stage.
   If the function returns `TRUE`, the next stage in the game-sequence will
   be executed.
   
* `init`: function <br>
   Defines an initialization function for the stage / step.
   
* `minPlayers`: array [number, function] <br>
   Defines the minimum number of players that need to be connected
   simultaneously in order to continue the game. As soon as the
   requirement is not met the callback function is invoked.
   
* `maxPlayes`: array [number, function] <br>
   Defines the maximum number of players that need to be connected
   simultaneously in order to continue the game. As soon as the
   requirement is not met the callback function is invoked.
   
* `exactPlayers`: array [number, function] <br>
   Defines an exact number of players that need to be connected
   simultaneously in order to continue the game. As soon as the
   requirement is not met the callback function is invoked.
   
* `globals`: object <br>
   Defines properties that will be available at run-time under
   `node.game.globals`.
   
* `on`: object <br> 
   Maps events and callback functions for the stage / step.

In addition, it is possible to define default properties that will be
valid for all the game (unless overwritten by a stage or a step).

* `setDefaultStepRule(stepRule)`: Sets the default step-rule function.
* `setDefaultGlobals(defaultGlobals)`: Sets the default globals.
* `setDefaultProperty(name, value)`: Sets a default property.
* `setDefaultProperties(defaultProperties)`: Sets the default properties.


### Aliases

All stages in the sequence must have a **unique** identifier. If for
any reason the same stage needs to be inserted multiple times in the
sequence, an alias needs to be defined.

```javascript
stager.init()
      .next('mystage') // Adds a stage with three steps.
      .next('emptystage') // Creates and adds an empty stage.
      .next('mystage AS myalias') // Re-insert the same stage as an alias.
      .gameover()
```

### Flexible Execution Mode

In the *standard* execution mode, the sequence of all the stages of a
game must be completely defined before the game starts.

However, it is also possible to decide the next stage of the game
dynamically at run-time. This way the actual sequence played can
depend on players's actions. This is called the *flexible* execution
mode.

* `registerGeneralNext(func)`: Sets general callback for next stage decision.
   Available only when nodegame is executed in *flexible* mode.
   The callback given here is used to determine the next stage.
* `registerNext(id, func)`: Registers a step-decider callback for a specific
   stage. The function overrides the general callback for the specific stage,
   and determines the next stage. Available only when nodegame is executed in
   *flexible* mode.

`Next` functions must return the id of the next stage to be executed
or `'NODEGAME_GAMEOVER'` in case the game is over.

### Stager State

After all the stages have been added, and the sequence created, it is
possible to fetch the stager state with `stager.getState()`. It will
return an object containing the following properties:

* [`steps`](#step)
* [`stages`](#stage)
* [`sequence`](#sequence)
* [`generalNextFunction`](#next-functions)
* [`nextFunctions`](#next-functions)
* [`defaultStepRule`](#default-options)
* [`defaultGlobals`](#default-options)
* [`defaultProperties`](#default-options)
* [`onInit`](#oninit-ongameonver)
* [`onGameover`](#oninit-ongameonver)

The state can be passed directly to the constructor of a new `Stager`
object, to create a copy that can be extended.

### Extending the Stager

A new stager object can be initialized with the state of an existing stager.

All already defined stages and steps can be easily extended with the
commands: `extendStage`, `extendStep`.

```javascript
var state = stager.getState();

// Variable state contains the stages, the steps,
// and the sequence, as previously defined.

var stager2 = ngc.getStager(state);

stager2.extendStage('emptystage', {
    cb: function() { 
        console.log('I am not empty any more.');
        node.done();
    },
    timer: 2000
});
```

## Setting the Game Plot on Clients

The stager's state can be directly used to setup local or remote
clients. When the game-sequence is passed onto clients is named
_Game Plot_.

```javascript
var state2 = stager2.getState();

// Setups locally the game-plot.
node.setup('plot', state2);

// Setups remotely the game-plot on client 'client'.
node.remoteSetup('plot', 'client', state2);
```

The game-plot will be used at run-time to execute the game as defined
by the stager.

The setup of the game-plot can be done automatically when a client
enters a new game room if the plot is exported by one of the
game-paths defined in the `game.settings.js` file. For details, refer
to the [User Guide](User-Guide-v09#settings).


## API

* `Stager(stateObj)`: This is the constructor where `stateObj`
   represents an optional Stager state instance. If provided this is
   used to create a copy of an already existing Stager. Otherwise, the
   Stager will be set to default values by calling the `clear()`
   function.
   
* `clear()`: Resets the Stager object to its inital state.

* `registerGeneralNext(func)`: Sets general callback for next stage decision.
   Available only when nodegame is executed in *flexible* mode.
   The callback given here is used to determine the next stage.

* `registerNext(id, func)`: Registers a step-decider callback for a specific
   stage. The function overrides the general callback for the specific stage,
   and determines the next stage. Available only when nodegame is executed in
   *flexible* mode.

* `setDefaultStepRule(stepRule)`: Sets the default step-rule function.

* `getDefaultStepRule()`: Returns the default step-rule function.

* `setDefaultGlobals(defaultGlobals)`: Sets the default globals.

* `getDefaultGlobals()`: Returns the default globals.

* `setDefaultProperty(name, value)`: Sets a default property.

* `setDefaultProperties(defaultProperties)`: Sets the default properties.

* `getDefaultProperties()`: Returns the default properties.

* `setOnInit(func)`: Sets onInit function.

* `getOnInit(func)`: Gets onInit function.

* `setOnGameover(func)`: Sets onGameover function.

* `getOnGameover(func)`: Gets onGameover function.

* `addStep(step)`: Registers a new game step object. This must have at least the
   following fields:
     * `id (string)`: The step's name
     * `cb (function)`: The step's callback function

* `addStage(stage)`: Registers a new game stage object. The object must have an
   `id` field:
     * `id (string)`: The stage's name

   and either of the fields:

  * `steps (array of strings)`: The names of the steps that belong to this
     stage. These must have been added with the `addStep` method before
     this call.
  * `cb (function)`: Then a step with the same name will be created

* `extendStep(stepId, update)`: Extends an existing game step object. The
   extension object must have at least an `id` field that matches an already
   existing step.

   If a valid object is provided, the fields of the new object are merged
   into the existing object (done via `JSUS.mixin`). Note that this overwrites
   already existing fields if the new object redefines them.

* `extendStage(stageId, update)`: Extends an existing game stage object. The
   updating object cannot have an `id` property, and if `cb` property is set, it
   must be function.
   If a valid object is provided, the fields of the new object are merged
   into the existing object (done via `JSUS.mixin`). Note that this overwrites
   already existing fields if the new object redefines them.

* `init()`: Starts / Resets sequence.

* `gameover()`: Ends the sequence.

* `next(id)`: Adds stage block to sequence.
   The `id` parameter must have the form `'stageID'` or `'stageID AS alias'`.
   `'stageID'` must be a valid stage and it (or alias if given) must be unique
   in the sequence.

* `repeat(id, nRepeats)`: Adds repeated stage block to sequence.

* `loop(id, func)`: Adds looped stage block to sequence.
   The given stage will be repeated as long as the `func` callback returns
   `TRUE`. If it returns `FALSE` on the first time, the stage is never executed.
   If no callback function is specified the loop is repeated indefinitely.

* `doLoop(id, func)`: Adds alternatively looped stage block to sequence
   The given stage will be repeated once plus as many times as the `func`
   callback returns `TRUE`.

* `getSequence(format)`:  Returns the sequence of stages. `format` can take the
   following values:
   * `'hstages'` for an array of human-readable stage descriptions
   * `'hsteps'` for an array of human-readable step descriptions
   *  `'o'` for the internal JavaScript object

* `skip(id)`: Removes the given stage from the sequence. The stage
  remains defined, and can be extended without throwing errors.

* `getStepsFromStage(id)`: Returns the steps of a stage.

* `setState(stateObj, updateRule)`: Sets the internal state of the Stager.
   The passed state object can have the following fields:
   `steps`,  `stages`, `sequence`, `generalNextFunction`, `nextFunctions`,
   `defaultStepRule`, `defaultGlobals`, `defaultProperties`, `onInit`,
   `onGameover`.
   All fields are optional.
   This function calls the corresponding functions to set these fields, and
   performs error checking.
   If `updateRule` is `'replace'`, the Stager is cleared before applying the
   state.

* `getState()`: Returns a copy of the internal state of the Stager. The fields
   of the returned object are the same as potentially set by `setStage`.

* `extractStage(ids, useSeq)`: Returns a minimal state package containing one
   or more stages.
   The returned package consists of a `setState`-compatible object with the
   `steps` and `stages` properties set to include the given stages.
   The `sequence` is optionally set to a single `next` block for the stage.
