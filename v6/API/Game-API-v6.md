- status: complete
- version: 6.x

The _Game API_ controls the flow of the game. It is a subset of the
[Client API](Client-API-v6) and it is accessible through the object
`node.game`. The most common methods and properties are described
below.

## Game properties

- `memory`<br>
   Where the game results are saved. It is a special
   instance of the _NDDB_ database. For more information see the
   [Memory-Database page](Memory-Database-v6) or the
   [NDDB home page](http://nodegame.github.com/NDDB/).
- `playerList` | `pl`<br>
   The list of players currently connected. For more information see
   [Player-List page](PlayerList-v6).
- `timer`<br>
   The default game timer containing how much time is left in current step.
- `settings`<br>
   The object containing the current treatment's settings (in remote clients).
- `plot`<br>
   The object containing the game sequence.
- `pushManager`<br>
   The object responsible for making the game keep up with its
   timer. For more information see the [push-manager page](Push-Manager-v6)
- `sizeManager`<br>
   The object responsible for taking actions when the number of
   connected players changes. For more information see the page on
   [how to handle disconnections](Handling-Disconnections-v6).

## Game methods

### Fetching properties of the game sequence

- **Game.getProperty(name)**: Returns the requested step property from
    the game plot
- **Game.getCurrentStepObj()**: Returns the current step object from
    the game plot.
- **Game.getRound()** Returns the current round

### Get current/previous/next game-stage

- **Game.getCurrentGameStage()**: Return the GameStage that is
    currently being executed.
- **Game.getPreviousStep(delta)**: Returns the game-stage that was
    played delta steps ago
- **Game.getNextStep(delta)**: Returns the game-stage that will be
    played in delta steps
- **Game.compareCurrentStep(gameStage)**: compare the given game stage
    against current game stage.

### Identify game steps/stages

- **Game.getStageId(stage)**

    Returns the id of current stage, or of another user-specified stage.

     - `stage` {_object_} Optional. A GameStage object. Default: current game stage.

    Returns _string|null_ The id of (current) stage, or NULL if not found

- **Game.getStepId(stage)**

    Returns the id of current step in current stage, or in another user-specified stage.

    - PARAM `stage` {_object_} Optional. A GameStage object. Default: current game stage.

    - Returns _string|null_ The id of (current) step, or NULL if not found


- **Game.isStage(stage, compareStage)**

    Returns TRUE if current stage matches input parameter (steps and rounds are not considered).

    - `stage` {_string|GameStage|number_} The name of the stage, its ordinal position in the game sequence, or its object representation. If string, the object is resolved with `GamePlot.normalizeGameStage`.

    - `compareStage` {_GameStage_}: Optional. The stage to compare against. Default: current game stage.

    - Returns {_boolean_} TRUE if stage matches input parameter

    Example:

    ```js
    // Check if current stage is the 'ultimatum' stage.
    node.game.isStage('ultimatum');
    // Check if a given stage is the 'ultimatum' stage.
    node.game.isStage('ultimatum', { stage: 2, step: 1, round: 3 });
    ```

- **Game.isStep(step, compareStage)**

    Returns TRUE if current step matches input parameter (rounds are not considered).

    - `step` {_string|GameStage|number_} The name of the stage, its ordinal position in the game sequence, or its object representation. If string, the object is resolved with `GamePlot.normalizeGameStage`.

    - `compareStage` {_GameStage_} Optional. The stage to compare against. Default: current game stage.

    - Returns {_boolean_} TRUE if stage matches input parameter

    Example:

    ```js
    // Check if current step in current stage is the 'results' step.
    node.game.isStep('results');
    // Check if a given stage is the 'results' step.
    node.game.isStep('results', { stage: 2, step: 1, round: 3 });
    ```

- **Game.isRound(round)**

    Returns TRUE if current step matches input parameter.

    - `round` {_GameStage|number_} The round number or its object representation. If object, it is resolved with `GamePlot.normalizeGameStage`.

    - Returns _boolean_ TRUE if stage matches input parameter

    Example:

    ```js
    // Check if game is currently in round 3.
    node.game.isRound(3);
    // Check if game is currently in round 3.
    node.game.isRound({ stage: 2, step: 1, round: 3 });
    ```

- **Game.isWidgetStep()**

    Returns TRUE if current step is a widget step.


### Altering the game flow

- **Game.pause()**: Pauses the game.
- **Game.resume()**: Resumes the game.
- **Game.stop()**: Stops the game.

### Checking the state of the game

- **Game.isReady()**: Returns TRUE, if game is fully initialized.
- **Game.isPaused()**: Returns TRUE, if game is paused.
- **Game.isGameover()**: Returns TRUE, if game over has been called.
- **Game.isStoppable()**: Returns TRUE, if game can be stopped.
- **Game.isPausable()**: Returns TRUE, if game can be paused.
- **Game.isResumable()**: Returns TRUE, if game can be resumed.
- **Game.isSteppable()**: Returns TRUE, if game can be stopped.


## Sources

* [Game.js](https://github.com/nodeGame/nodegame-client/blob/master/lib/core/Game.js)
