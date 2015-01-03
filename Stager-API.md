# Stager API

- status: complete
- version: 0.9

## Description

The Stager API is used to define the sequence of different stages of a
game. 

A *stage* is a self-contained set of pages, step-rules,
event-listeners, and libraries loaded at a given moment of the game.

Stages can be further seperated into *steps*, and they can executed
several times in a loop.

### Standard vs Flexible Execution Mode

Normally, the sequence of all the stages is completely defined before
the game starts. This is called the *standard* execution mode.

However, it is also possible to decide the next stage of the game
dynamically at run-time, making the actual sequence dependent on
players's actions. This is called the *flexible* execution mode.

Both in *standard* and *flexible* execution mode, all the stages needs
to be defined before they can be used.

## Create a Stager Object

* `Stager(stateObj)`: This is the constructor where `stateObj`
   represents an optional Stager state instance. If provided this is
   used to create a copy of an already existing Stager. Otherwise, the
   Stager will be set to default values by calling the `clear()`
   function.
   

## API


### Flexible Mode

* `registerGeneralNext(func)`: Sets general callback for next stage decision.
   Available only when nodegame is executed in *flexible* mode.
   The callback given here is used to determine the next stage.
* `registerNext(id, func)`: Registers a step-decider callback for a specific
   stage. The function overrides the general callback for the specific stage,
   and determines the next stage. Available only when nodegame is executed in
   *flexible* mode.

### Standard Mode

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
   
   
   
* `clear()`: Resets the Stager object to its inital state.

### Define the sequence

* `init()`: Resets sequence.
* `gameover()`: Adds gameover block to sequence.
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



* `setDefaultStepRule(stepRule)`: Sets the default step-rule function.
* `getDefaultStepRule()`: Returns the default step-rule function.
* `setDefaultGlobals(defaultGlobals)`: Sets the default globals.
* `getDefaultGlobals()`: Returns the default globals.
* `setDefaultProperty(name, value)`: Sets a default property.
* `setDefaultProperties(defaultProperties)`: Sets the default properties.
* `getDefaultProperties()`: Returns the default properties.




* `getSequence(format)`:  Returns the sequence of stages. `format` can take the
   following values:
   * `'hstages'` for an array of human-readable stage descriptions
   * `'hsteps'` for an array of human-readable step descriptions
   *  `'o'` for the internal JavaScript object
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


## API (original)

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
* `init()`: Resets sequence.
* `gameover()`: Adds gameover block to sequence.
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



### Step

A `step` object at the very minimum needs to have a unique identifier
`id` as well as a callback function `cb` that gets executed during the
step.

### Stage

A `stage` object also needs to have a unique (with respect to the
other stages) identifier `id` and a non-empty array of step
identifiers `steps` that have to reference existing steps. In addition
stages can have aliases which is useful when the same logic needs to
executed several times and the nodegame runs in *simple* mode.

### Sequence

In case the nodegame is executed in *simple* mode, Stager keeps track
of a sequence array, where each object defines a step in the execution
and needs to specify the following properties:

* `id`: a valid stage identifier referencing an exisiting stage
* `type`: the type of the sequence which can assume the following values:

  * `'plain'`: Indicates a regular execution step and is evaluated once
  * `'repeat'`: Indicates that the current stage shall be executed `num` times
  * `'loop'`: Indicates that the current stage shall be executed while `cb`
              returns true
  * `'doLoop'`: Indicates that the current stage must be executed at least once.
                After the first execution the current stage continues while `cb`
                returns true
  * `'gameover'`: Indicates that the game has ended

Depending on the given type it might be necessary to specifiy the properties
`num` and `cb` as well.

### Next Functions

In case the nodegame is executed in *flexible* mode, the order of the sequence
container is ignored and the Stager makes use of *next functions* instead.
It is possible to specify a `generalNextFunction` that is called after every
step and returns the id of the next step to be executed.
Furthermore this logic can be overwritten on a per stage basis, using
`nextFunctions`. They are indexed by stage ids and return the id of the next
stage to be executed or `'NODEGAME_GAMEOVER'` in case the game is over.

### Default Options

Every stager has the following default settings:

* `defaultStepRule`: This function decides whether it is possible to proceed to
the next step/stage. If a step/stage object defines a `steprule` property,
then that function is used instead.
* `defaultGlobals`: This map holds the default values of global variables.
These values are overridable by more specific version in step and stage objects.
* `defaultProperties`: This map holds the default values of properties. These
values are overridable by more specific version in step and stage objects.

### onInit, onGameover

Finally the Stager object allows for set-up and tear-down functions that are
executed at the very beginning respectively end of the game:

* `onInit`: This function is called as soon as the game is instantiated, i.e. at
stage 0.0.0. Event listeners defined here stay valid throughout the whole game,
unlike event listeners defined inside a function of the gamePlot, which are
valid only within the specific function.

* `onGameover`: This function is called after the last stage of the gamePlot is
terminated.

### State

A Stager can be completely defined by its state consisting of the all the
properties that have been mentioned above:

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

Using the state of the Stager it is possible to easily create an exact copy of
a given Stager object.


## Examples

