- status: complete
- version: 6.x
- follows from: [Player IDs](Player-IDs-v6)

**PAGE UNDER CONSTRUCTIONS**

Here is a short primer about the main methods to navigate the game sequence. Here is the [full API](Game-API-v6)

### Info about Current Step

#### GameStage object
```js
var gameStage = node.game.getCurrentGameStage(); 
// GameStage{
    stage: 1,
    step: 1,
    round: 1
}
```

From the a game 
console.log('This is round: ' + gameStage.round);

// Or the shorthand version:
console.log('This is round: ' + gameStage.getRound());
```
### ID of stage and step

```js
var stageId = node.game.getStageId();
var stepId = node.game.getStepId();

if (stageId === 'instructions') {
    console.log('You are in the instructions.');
}

if (stepId === 'instructions_part1') {
    console.log('You are in the first page of the instructions.');
}
```
Can be written more compact:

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
node.game.isRound();
```



### Previous Step
getPreviousStep();
getNextStep()

###

gotoStep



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