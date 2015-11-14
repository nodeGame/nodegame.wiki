# Game (basics)

- status: complete
- version: 1.x

## Create a new game with nodegame-generator

Inside your nodegame installation folder type

```
   cd generator
   node nodegame-generator gamename yourname youremail
```

that will create a new game folder containing all the necessary files
that you can then modify to suit your needs.

## Directory Structure

When you create a new game with the nodegame-generator utility the
game folder will contain the following sub-folders:

* **game/**
* **public/**
* **waitroom/**
* auth/
* channel/
* data/
* requirements/
* views/

You can focus on the ones in bold. 

### game/ folder

The files in the `game` folder define the behavior of the game: the
default settings and available treatments, the sequence of game stages
and their implementation in different client types.

* game.settings.js
* game.setup.js
* game.stages.js
* client_types/

#### game.settings.js

The `game.settings` file contains all the game variables. Examples of
game variables are: the number of coins that two players would divide
in an ultimatum game, or the exchange rate between experimental coins
and some real world currency.

It is possible to group together settings under a common label to
define _treatments_. Treatments inherit all the default game
variables, which can overwritten, but they can also define own game
variables. An example of game.settings would be:

```javascript

{
  // Default game variables are specified here.

  COINS: 100,
  
  EXCHANGE_RATE: 0.0001,
  
  // The treatments object is a special default variable
  // which contains treatments objects.
  treatments: {
  
      // Name of the treatment.
      'rich_treatment': {
      
          // Overwrites the default variable COINS,
          // but still inherits EXCHANGE_RATE.
          COINS: 1000,
          
          // Defines a new variable named TIMER.
          TIMER: 5000
          
      },
      
      // Other treatments would follow.
      
  }
}
```

The waiting room selects one treatment and assigns it to a game
room. The current game settings are sent automatically to every
connected client, and are also available during the definition of
client types.

#### game.setup.js

The `game.setup` file contains settings that are not directly related
to the game, but rather to the nodeGame engine. For example, if the
game should be executed in _debug_ mode or not, and the frequency of
update messages to exchange with the server.

#### game.stages.js

Here you define the _sequence_ of stages and steps of the game.

An example of game sequence would be: first stage _instructions_,
second stage a _verification quiz_, third stage _game_ with two nested
steps _decision_ and _results_ repeated 3 times each. Here is how it
would be implemented in code:

```javascript
stager.stage('instructions');
stager.stage('verification_quiz');
stager.repeatStage('game', 3);
stager.step('decision');
stager.step('results');
```

For a complete guide about how to define game sequences refer to the
[Stager API](Stager-API-v1).

#### The client_types folder

The folder contains the implementation of the sequence in different
client types. Each client type goes through the same sequence, but can
execute completely different code.

You can have as many client types as you wish for, but at least two
are mandatory: the `player` client type and the `logic` client type.

The `player` client type is what is going to be sent to the players
connecting with their browser to the game server.

The `logic` client type is executed on the server and handles
operation like matching of players, computing the bonus, etc.

Each client type must be saved in its own file that determines also
the name of the client type, that is the `player` client type is saved
in the `player.js` file. 

For a complete guide about how to implement client types refer to the
page on [Client Types](Client-Types-v1).

### public/ folder

The `public/` folder contains all the static files that will be served
by the game. 

This is usually at least one index file where node

If you wish to create HTML pages dynamically, for example customizing
the language of each page, you should use the `views/` folder. See the
[Views](Views-v1) page for help.

### waitroom/ folder

The `waitroom/` folder contains the waitroom and the waitroom
settings. In the simplest version the waitroom creates a new game room
when enough players are connected.


## Next Topics

Next: [Learn how to implement client types for your game](Game-basics-v1)
Next: [Learn more about the nodeGame game folder](Game-basics-v1)
