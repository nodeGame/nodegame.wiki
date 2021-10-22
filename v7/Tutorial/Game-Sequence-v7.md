- status: complete
- version: 7.x
- follows from: [Settings and Treatments](Settings-and-Treatments-v7)


The _Game Sequence_ is the sequence of the stages and steps of a game:

- step: the basic unit of execution of a game, at least including an
  HTML page, and some code to handle user interaction with the page
  and with the server;
- stage: a collection of steps, which could contain any number of steps, from 1 to ... a very large number.

### Defining a Game Sequence

1. _instructions_ are shown to the participants
1. a _verification quiz_ is performed;
1. a _game_ is repeated for 3 rounds where participants make one _decision_ simultaneously, then the _results_ are displayed.

The game sequence is defined in file `game/game.stages.js`:

```javascript
// First stage (contains one default step).
stager.stage('instructions');

// Second stage (contains one default step).
stager.stage('verification_quiz');

// Third stage repeats its steps 3 times in the order they are added.
stager.repeatStage('game', 3);
stager.step('decision');
stager.step('results');
```

To learn more read the full [Stager-API](Stager-API-v7).

### Implementing the Game Sequence

At this point, the game sequence is still empty and it must be
implemented in a [client type](Client-Types-v7).


## Next Topics

* Next: [Learn how to implement client types](Client-Types-v7)
