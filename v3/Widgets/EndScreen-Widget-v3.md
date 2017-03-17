 - status : in progress
 - version : 3.x

## Illustration

<figure>
  <img src="" alt="Illustration of the EndScreen widget">
</figure>

## Introduction

EndScreen is a widget that displays standard information for the end of a game, as well as several user forms, generally to be used in a *Widget Step*.

The email form and feedback form have client side data validation built in.

## Main Options

- **headerMessage**: A string to display as the heading of the end screen. Default: `'Thank You for Participating!'`
- **message**: A string for the body of the end screen. Default: `'You have now completed this task and your data has been saved. Please go back to the Amazon Mechanical Turk web site and submit the HIT.'`

### Additional Options

- **showEmailForm**: A boolean that, when set to true, enables the email form. Default: `true`
- **showFeedbackForm**: A boolean that, when set to true, enables the feedback form. Default: `true`
- **showTotalWin**: A boolean that, when set to true, displays the total money won during the game. Default: `true`
- **showExitCode**: A boolean that, when set to true, displays the exit code received from the game. Default: `true`
- **maxFeedbackLength**: An integer that denotes the max character length the client should submit for feedback. This is used in the feedback input validation, to prevent excessive submissions, but should also be checked in the logic. Default: `800`

## Main methods

No public methods to call.

## Listeners

- **WIN**: Expects an object with the `total` and `exit` attributes, denoting the total amount won and the end code, respectively.

## Events

When this widget is used and the email forms and feedback forms are enabled (on by default), the logic is expected to handle the corresponding events to save the input.

- **feedback**: Sends the user feedback as a string.
- **email**: Sends the user email as a string.

## Usecase

Example adapted from the Ultimatum game.

Keep in mind that to receive email and feedback, the logic is required to handle the "feedback" and "email" events sent from the client, and save those values.

*Inside player.js:*
```js
// this uses the EndScreen in a Widget Step at the end of the game
stager.extendStep('endgame', {
    donebutton: false,
    widget: {
        name: 'EndScreen',
        root: "body",
        options: {
            title: false,
            headerMessage: 'End of Ultimatum Game',
            showEmailForm: false,
            showFeedbackForm: false
        }
    }
});
```

*Inside logic.js:*
```js

stager.extendStep('endgame', {
    cb: function() {
        var code, exitcode, accesscode;
        var filename, bonusFile, bonus;
        var EXCHANGE_RATE;

        EXCHANGE_RATE = settings.EXCHANGE_RATE_INSTRUCTIONS / settings.COINS;;

        console.log('FINAL PAYOFF PER PLAYER');
        console.log('***********************');

        // get exit code and win amounts for each client
        bonus = node.game.pl.map(function(p) {

            code = channel.registry.getClient(p.id);
            if (!code) {
                console.log('ERROR: no code in endgame:', p.id);
                return ['NA', 'NA'];
            }

            accesscode = code.AccessCode;
            exitcode = code.ExitCode;

            if (node.env('treatment') === 'pp' && node.game.gameTerminated) {
                code.win = 0;
            }
            else {
                code.win = Number((code.win || 0) * (EXCHANGE_RATE)).toFixed(2);
                code.win = parseFloat(code.win, 10);
            }
            channel.registry.checkOut(p.id);

            // send exit and win amounts to clients
            node.say('WIN', p.id, {
                win: code.win,
                exit: code.ExitCode
            });

            console.log(p.id, ': ',  code.win, code.ExitCode);
            return [p.id, code.ExitCode || 'na', code.win,
                    node.game.gameTerminated];
        });

        console.log('***********************');
        console.log('Game ended');

        // Write down bonus file.
        filename = DUMP_DIR + 'bonus.csv';
        bonusFile = fs.createWriteStream(filename);
        bonusFile.on('error', function(err) {
            console.log('Error while saving bonus file: ', err);
        });
        bonusFile.write(["access", "exit", "bonus", "terminated"].join(', ') + '\n');
        bonus.forEach(function(v) {
            bonusFile.write(v.join(', ') + '\n');
        });
        bonusFile.end();

        // Dump all memory.
        node.game.memory.save(DUMP_DIR + 'memory_all.json');

        // finish
        node.done();
    }
});

```

## Links

- [List of Widgets](Widgets-API-v3)
