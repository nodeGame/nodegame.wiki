- status: **In Progress** 
- version: 3.x
- follows from: [Step Callbacks](Step-Callbacks-Functions-v3)


Here we show a few full examples about how to exchange data between
players and server. As explained in the
[client types page](Client-Types-v3), the client-side code should go
in file `player.js`, and the server-side code should go in file
`logic.js`.


The use case is the following:

- a player makes a decision by typing a numeric value into an input
form 
- the value is validated, and sent to the server
- the server manipulates the value, and stores it to compute the final
  payoff of the player
- the server sends the final payoffs to all players


### Example 1: General exchange of data between player and server

**Client-Side (player.js).**

1. Get the input from user and validate it.

```javascript
// Assuming a user typed a numeric value into an input form.
var value = W.getElementById('myFormId').value;
// Parse the input and validate its range, say 0-10.
var parsedValue = JSUS.isInt(value, 0, 10); // See also JSUS.isNumber.
if (false === parsedValue) {
    alert('Invalid value: ' + value);
    return;
}
```

2. Send the input to the server.

```javascript
// Send the value to the server.
node.say('USER_INPUT', 'SERVER', parsedValue);
```

**Server-Side (logic.js).**

3. Declare an event-listener on incoming data "USER_INPUT", and save
the data into the channel's registry.

```javascript
node.on.data('USER_INPUT', function(msg) {
      var parsedValue = msg.data;
      // Important! Re-validate the incoming data if sensitive (for example,
      // it is used to compute payoffs).
      // Manipulate the input (e.g. exchange from input to a monetary value).
      parsedValue *= 1.5;
      // Store the value in the registry under the ID of the player (msg.from).
      var userData = channel.registry.getClient(msg.from);
      // Update/create the win variable.
      userData.win = userData.win ? (userData.win + parsedValue) : parsedValue;
});
```

4. At the end of the game, you want to notify all connected players of
their total win.

```javascript
// Loop through all connected players.
node.game.pl.each(function(player) {
    // Get the value saved in the registry, and send it.
    var cumulativeWin = channel.registry.getClient(player.id).win;
    node.say('WIN', player.id, cumulativeWin);
});
```

**Client-Side (player.js).**

5. Display the total amount won by the user.

```javascript
// Listen to the WIN message.
node.on.data('WIN', function(msg) {
    // Write inside the element with ID 'win' the amount of money won.
    W.setInnerHTML('win', 'You won: ' + msg.data);
});
```

### Example 2: Submit data at the end of a step

Let us assume, that after the user typed the numeric value in the
input form, the step ends.

If you want to submit one value per step (no more actions in the same
step).  If you want to save the payoff of the user at the end of each
step. This solution has the advantage of storing the data in the
memory database with timestamps and durations (see point 6).

Replace step 2. of Example 1. with:

```javascript.
node.done({ USER_INPUT: value});
```

Replace step 3. of Example 1. with:

```javascript
node.game.memory.on('insert', function(item) {
    if ('string' === typeof item.USER_INPUT) {
        // Save data to registry, the same as in Example 1.        
    }
});
```

6. Saves all results in the `data/` folder of the game.

```javascript
node.game.memory.save('myresults.json');
```

## Next Topics

* [Matches players and assign them roles](Matching-Roles-Partners-v3) 
