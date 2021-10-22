# Stager API

- status: complete
- version: 7.x


### Step Properties

When a step is executed it exposes a set of properties to its callback function
and to other nodeGame components. All step properties are optional.


#### Step callback functions

The step property callback (`cb`) is a function that handles user interaction in the step. It can be specified in
three ways: _before_, _after_, or at the time of _insertion_ into the games
sequence, as shown in the examples below.

* Extending the step _after_ it was inserted:


```javascript
stager.extendStep('stage 1', {
   cb: function() { console.log('Hello! I am the step contained in stage 1!'); }
});

stager.extendStep('step2_1', {
   cb: function() { console.log('Hi! I am step2_1'); }
});
```

* Specifying the step object _at the time_ of insertion into the sequence:

```javascript
stager.stage({
    id: 'stage 2',
    cb: function() { console.log('Hi! I am the first step of stage 2'); }
});

stager.step({
    id: 'step2_2',
    cb: function() { console.log('Hi! I am step2_2'); }
});
```

* Specifying the step object _before_ inserting it into the sequence:

```javascript
stager.createStage({
    id: 'stage 2',
    cb: function() { console.log('Hi! I am the first step of stage 2!'); }
});

stager.createStep({
    id: 'step2_2',
    cb: function() { console.log('Hi! I am step2_2'); }
});

// Must follow something like:
// stager.stage('stage 2').step('step 2.2');
```

#### Other step properties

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

* `init`: function <br>
   Defines an initialization function executed before each stage /
   step. Listeners registered here are available throughout the stage
   / step.

* `exit`: function <br>
   Defines an exit function executed before after the stage / step
   was completed, and before the next one begins. Listeners registered
   here are deleted immediately.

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

* `frame`: string|object <br> An HTML resource to load in the
   frame. Available only if nodeGame client is executed in the
   browser. See the `loadFrame` method of the
   [Window API](Window-API-v7).

* `stepRule`: function|string <br>
   Defines the condition for the client to enter into the next step / stage.
   If the function returns `TRUE`, the next stage in the game-sequence will
   be executed.

#### Step properties inheritance

If a step property is defined at the level of the stage, it is
automatically inherited by all steps contained within the stage

If a property is defined at the level of the game, it will be valid
for all stages and steps (unless overwritten locally).

For example:

```javascript

// Methods that define step properties valid throughout a whole game:

// Sets the default step-rule function that never steps forward (wait rule).
stager.setDefaultStepRule(function() { return false; } );

// Sets the default globals.
stager.setDefaultGlobals({
   a: 1,
   b: 2
});

// Sets a default property (see also stager.setDefaultProperties).
stager.setDefaultProperty('timer', 30000);

// Stage defining a minPlayer property valid for all nested steps.
stager.createStage({
    id: 'stage1',
    cb: [ 'step_1', 'step_2', 'step_3' ],
    minPlayers: [ 4, function() { console.log('Not enough players!') } ]
});

// Step overwriting the timer and minPlayers properties with own values.
stager.step({
    id: 'step_3',
    cb: function() { console.log('I am step_3'); },
    minPlayers: undefined,
    timer: 3000
});
```

defines a stage with 3 nested steps.


### Init and Gameover

It is possible to specify an init and clean-up function executed when
the stager is entering the `init` and `gameover` state of the
sequence.

* `setOnInit(func)`: Sets the init function. The function will be
called as soon as the game is instantiated, i.e. at stage 0.0.0. Event
listeners defined here stay valid throughout the whole game, unlike
event listeners defined inside a stage / step, which are valid only
within the specific stage / step.

* `setOnGameover(func)`: Sets the gameover function. This function is
called after the last stage of the game-sequence is terminated.
