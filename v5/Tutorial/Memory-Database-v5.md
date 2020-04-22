- status: complete
- version: 5.x
- follows from: [PlayerList](PlayerList-v5)

The memory database is available as a property if the `node.game`
object.

```javascript
node.game.memory;
```

By default, all `node.set` messages and all the parameters passed to
`node.done` at the end of a step are saved in the memory database of
the logic [client type](Client-Types-v5) of the room.


```javascript
// Client A (stage: 1.1.1).
node.set({ foo: "bar" });
// Logic.
node.game.memory.size(); // 1

// Client B. (stage: 1.1.2).
node.done({ foo: "bar1"}, { foo1: "bar2" });
// Logic.
node.game.memory.size(); // 3 -> 1 item from A, 2 items from B.
```

There are two predefined sub-databases inside the memory database:
`player` and `stage`.

```javascript
// Items indexed by the player id.
node.game.memory.player.A.size(); // 1
node.game.memory.player.B.size(); // 2

// Items indexed by the stage in which they have been created.
node.game.memory.stage['1.1.1'].size(); // 1
node.game.memory.stage['1.1.2'].size(); // 2
node.game.memory.stage[new GameStage('1')].size(); // 1
node.game.memory.stage[node.game.getPreviousStep()).size(); // 1;
```

It is also possible to perform custom searches in the database.

```javascript
node.game.memory
        .select('foo', '=', 'bar')
        .and('player', '=', 'A')
        .fetch();

        // [ {
        //    foo: "bar",
        //    player: "A",
        //    stage: { stage: 1, step: 1, round : 1 },
        //    timestamp: 1476113729710
        // } ]
```

However, it often more efficient to define a new hash table in the
init function of the game:

```javascript
// In the init function.
node.game.memory.hash('fooa', function(item) {
    if (item.player === 'A' && item.foo ==='bar') {
        return item;
    }
});

// During the game.
node.game.memory.fooa.size(); // 1
```

### Saving to file

You can save the content of the memory (or any subset of it) with:

```js
node.game.memory.save('data.json');
```

The data will be saved under the `data/roomXXX`, where XXX is the room number.

#### CSV Files

If you prefer to save a CSV (comma separated value) file, you can simply give
the extension `.csv`.

```js
node.game.memory.save('data.csv');
```

If your data contain objects, their first-level properties are written under the column `propertyname.level1property`. For instance, assuming you have just one object to the memory database (here added manually), and save it to file:
```js
node.game.memory.add({
    player: 'A',
    stage: { stage: 1, step: 1, round: 1 },
    data: "A",
    nestedData: { decision: "GO", time: 1234 }
});
// Save it:
node.game.memory.save('data.csv');
```
you will get:

```csv
"player","stage.stage","stage.step","stage.round","data","nestedData.decision","nestedData.time","timestamp"
"A",1,1,1,"A","GO",1234,"level1","Hello World",1587540763230
```

However, if you also have objects containing deeper nested objects, you will
need to write an adapter.


```js
node.game.memory.add({
    player: 'A',
    stage: { stage: 1, step: 1, round: 1 },
    data: "A",
    nestedData: { decision: "GO", time: 1234 },
    doubleNestedData: {
        level1var: "level1",
        level1: {
            level2var: "level2",
            level2: {
                level3: "Hello World"
            }
        },
    }
});

// Not all objects may have the double nested structure.
node.game.memory.add({
    player: 'A',
    stage: { stage: 2, step: 1, round: 1 },
    data: 'B'
})

node.game.memory.save('data.csv', { adapter: {
    'doubleNestedData.level1': function(x) {
        if (!x.doubleNestedData) return 'NA';
        return x.doubleNestedData.level1.level2.level3;
    }
}});
```

you will get:

```csv
"player","stage.stage","stage.step","stage.round","data","nestedData.decision","nestedData.time","doubleNestedData.level1var","doubleNestedData.level1","timestamp"
"A",1,1,1,"A","GO",1234,"level1","Hello World",1587540763230
"A",2,1,1,"B","NA","NA","NA","NA",1587540763231
```

### Learn more about the Memory Database

Finally, the memory database is an instance of the
[NDDB](https://github.com/nodeGame/NDDB) database, and inherits all
its methods.


## Next

* [Learn when and how to define event listeners](Event-Listeners-v5)

## Sources

* [GameDB](https://github.com/nodeGame/nodegame-client/blob/master/lib/core/GameDB.js)
* [NDDB](https://github.com/nodeGame/NDDB)
