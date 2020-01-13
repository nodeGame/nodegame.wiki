- status: complete
- version: 5.x
- follows from: [Step Callback Functions](Step-Callback-Functions-v5)


The player list is a special object containing the list of all the
clients _currently connected_ to a game room. It is accessible as a
property of the `node.game` object.

```javascript
node.game.playerList;
node.game.pl; // Shorthand alias for playerList.
```

When a player disconnects it gets removed from the player list.

```javascript
node.game.pl.size(); // 5 players.
// One player disconnects.
node.game.pl.size(); // 4 players.
```

### Usage

To access the players in a two-player game:

```javascript
var player1 = node.game.pl.first();
var player2 = node.game.pl.last();
// Get the ids of the players.
var id1 = player1.id;
var id2 = player2.id;
```


If you have a multi-player game, you can get an array of all ids using
querying the `id` index

```js
var ids = node.game.pl.id.getAllKeys();
```


It is also possible to cycle through all connected players in a game,
for example to send a message to every player.

```javascript
node.game.pl.each(function(player) {
    node.say('hello!', player.id);
});
```

### Player Objects

The player list contains objects of type `Player`, which can be
accessed if the id is of the player is known.

```javascript
var player;
if (node.game.pl.exist('PID') {
    player = node.game.pl.get('PID');
    console.log(player);
    
    // Player {    
    //     id: "PID",
    //     sid: "ZmjmT_A6VQhTpY2CAAAA",
    //     clientType: null,
    //     stage: { stage: 1, step: 2, round: 1 },
    //     stageLevel: 50,
    //     stateLevel: 1,
    //     admin: false,
    //     clientType: 'player',
    //     count: 3,
    //     lang: { 
    //         name: "English",
    //         shortName: "en", 
    //         nativeName: "English",
    //         path: "en/"
    //     },
    //     disconnected: false,
    //     // Properties reserved for future use.
    //     group: null,
    //     ip: null,
    //     name: null,
    //     role: null,
    //     __proto__: Player
    // };
```

### NDDB

The player list object is an instance of the
[NDDB](https://github.com/nodeGame/NDDB) database, so all the NDDB
methods are available to the player list ast well.

### Player vs Logic

_Important_: for security reason, normally only the logic [client
types](Client-Types-v5) receive player list updates. So, the player
list object in player client types is usually empty. To change this
behavior edit the `notify` property inside the [channel configuration
file](Channel-Configuration-v5).

## Next

* [Memory Database](Memory-Database-v5)

## Sources

* [PlayerList.js](https://github.com/nodeGame/nodegame-client/blob/master/lib/core/PlayerList.js)
* [NDDB](https://github.com/nodeGame/NDDB)
