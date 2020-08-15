- status: complete
- version: 5.x
- follows from: [Getting Started](Getting-Started-v5)

## Create a New Game Directory

Inside your nodegame installation folder type

```
   cd bin
   node nodegame create-game gamename
```

This will create a new game folder named _gamename_ under the nodeGame installation folder in the `games/` folder and `games_available/` folder, containing all the necessary files that you can then modify to suit your needs (the former being a link to the latter).

**Note**: The difference between games/folder and games\_available/ folder is the following:

- Only the games in the `games/` folder are loaded by the server. When you have many games, but only some should be active (that is: playable), you should keep the games you don't want to be active in `games_available`. The terminology comes from the Apache server, it may be confusing for those not familiar with it. You may think of games as "games\_enabled".

Next you will learn about the game directory basic structure.

## Next

* [Game Basics ](Game-Basics-v5)
