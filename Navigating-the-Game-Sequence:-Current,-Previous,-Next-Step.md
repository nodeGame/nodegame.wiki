- status: complete
- version: 6.x
- follows from: [Player IDs](Player-IDs-v6)

**PAGE UNDER CONSTRUCTION**

Here is a short primer about the main methods of the [Game API](Game-API-v6) to navigate the game sequence.

### Info about Current Step

#### GameStage object

The GameStage object is a wrapper class containing _numeric_ info about stage, step, and round.

```js
var gameStage = node.game.getCurrentGameStage(); 
// Example output:
// GameStage {
//    stage: 1,
//    step:  1,
//    round: 1
// }

console.log('This is round: ' + gameStage.round);

// Or the shorthand version:
console.log('This is round: ' + gameStage.getRound());
```
### ID of stage and step

The human-readable name of a step or a stage can be easily be obtained:
```js
var stageId = node.game.getStageId(); // Example output: 'instructions'
var stepId = node.game.getStepId();   // Example output: 'instructions_part1'
```
It is possible to write conditional code based on the id of the stage/step.

```js
if (stageId === 'instructions') {
    console.log('You are in the instructions.');
}

if (stepId === 'instructions_part1') {
    console.log('You are in the first page of the instructions.');
}
```
Or more compact:

```
if (node.game.isStage('instructions')) {
    console.log('You are in the instructions.');
}

if (node.game.isStep('instructions_part1')) {
    console.log('You are in the first page of the instructions.');
}
```

A similar command exists for the round:

```js
if (node.game.isRound(1)) {
    console.log('You are in the round of the game.');
}
```

#### Additional use 

The methods `isStage` and `isStep` accept additional parameters
```
if (node.game.isStage(1)) {
    console.log('You are in the first stage of the game.');
}

if (node.game.isStep(2)) {
    console.log('You are in the second step of current stage.');
}
```

### Previous Step
getPreviousStep();
getNextStep()

### Going to a step


```
node.game.gotoStep(
```


A configuration object accepting
     *   the following options:
     *
     *      - acrossStages: if FALSE, if the previous step belongs to another
     *          stage, it returns NULL. Default: TRUE.
     *      - acrossRounds: if FALSE, if the previous step belongs to another
     *          round, it returns NULL. Default: TRUE.
     *      - noZeroStep: if TRUE, replaces return value 0.0.0 with NULL.
     *          Default: FALSE.
     *      - execLoops If TRUE, loop and doLoop conditional functions are
     *          executed to determine the previous step. If FALSE, if a loop
     *          or doLoop is found, it returns NULL. Note! This option is
     *          evaluated only if no step is found in the cache. Default: TRUE

compareCurrentStep


## Next

* [Memory Database](Memory-Database-v6)