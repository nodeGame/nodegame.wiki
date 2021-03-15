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
console.log('This is round: ' + node.game.getRound());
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

```js
if (node.game.isStage('instructions')) {
    console.log('You are in the instructions.');
}

if (node.game.isStep('instructions_part1')) {
    console.log('You are in the first page of the instructions.');
}
```

#### Numeric comparisons 

The methods `isStage` and `isStep` accept additional parameters

```js
if (node.game.isStage(1)) {
    console.log('You are in the first stage of the game.');
}

if (node.game.isStep(2)) {
    console.log('You are in the second step of the current stage.');
}

if (node.game.isRound(1)) {
    console.log('You are in the first round of the current stage.');
}
```


### Previous and Next Step

You can get the GameStage object of a previous step:
```js
var previousStep = node.game.getPreviousStep();
var twoStepsAgo =  node.game.getPreviousStep(2);
```

or the next step:
```js
var nextStep = node.game.getNextStep();
```

### Going to a specific step

You can force the game to go to any step in the game sequence:

```js
// Go the a stage with id "endgame" (for instance if another player disconnected).
node.game.gotoStep('endgame');

// Go to a step named "step2" within stage "questionnaire".
node.game.gotoStep('questionnaire.step2');
// Equivalent notation, assuming "questionnaire is stage number 4.
node.game.gotoSteo('4.2.1');
```



## Next

* [Memory Database](Memory-Database-v6)