# Stager API

- status: complete
- version: 7.x

## Step properties inheritance

Generally, properties defined at higher levels are available to all lower levels:

- If a property is defined at the level of the game, it is inherited by
all stages and steps.

- If a property is defined at the level of a stage, it is
inherited by all steps contained within that stage.

- If a property is defined at the level of a step, it is valid only within that step.

A lower level can, however, overwrite higher-level properties.

### Examples

#### Game-Level Properties.

```js

// Methods that define step properties valid throughout a whole game:

// Sets the default step-rule function that never steps forward (wait rule).
stager.setDefaultStepRule(function() { return false; } );

// Sets a default property (see also stager.setDefaultProperties).
stager.setDefaultProperty('timer', 30000);
```

#### Stage-Level Properties

```js
// Stage with id stage2 overwrite the 'timer' property and defines
// a new 'minPlayer' property for all nested steps.
stager.extendStage('stage2', {
    // Steps in stage2 have double the time.
    timer: 6000,
    // New property.
    minPlayers: [ 4, function() { console.log('Not enough players!') } ]
});
```

#### Step-Level Properties

```js
// Step with id step_3 belongs to stage stage2.
// It overwrites both and minPlayers properties with other values.
stager.extendStep('step_3'{
    cb: function() { console.log('I am the third step of stage2.'); },
    minPlayers: undefined,
    timer: 3000
});
```

### Special cases: init and exit
