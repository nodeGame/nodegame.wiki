# Stager API

- status: incomplete
- version: 0.9

## Description
The Stager object is used to define the stages a game goes through.
A game is split into *stages*, that are further seperated into single *steps*
possibly executed several times.
The sequence of stages the game goes through can be defined explicitly
or implicitly depending on whether the nodegame runs in *simple* or *flexible*
mode.

### Step
A `step` object at the very minimum needs to have a unique identifier `id` as
well as a callback function `cb` that gets executed during the step.

### Stage
A `stage` object also needs to have a unique (with respect to the other stages)
identifier `id` and a non-empty array of step identifiers `steps` that have to
reference existing steps. In addition stages can have aliases which is useful
when the same logic needs to executed several times and the nodegame runs in
*simple* mode.

### Sequence
In case the nodegame is executed in *simple* mode, Stager keeps track of a
sequence array, where each object defines a step in the execution and needs to
specify the following properties:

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
* `stages`
* `sequence`
* `generalNextFunction`
* `nextFunctions`
* `defaultStepRule`
* `defaultGlobals`
* `defaultProperties`
* `onInit`
* `onGameover`

Using the state of the Stager it is possible to easily create an exact copy of
a given Stager object.

## Usage
The Stager object exposes the following APIs:

*  `Stager(stateObj)`: This is the constructor where `stateObj` represents an
   optional Stager state instance. If provided this is used to create a copy
   of an already existing Stager. If absend, the Stager will be set to default
   values by calling the `clear()` function.

## Details


## Examples


## See also

