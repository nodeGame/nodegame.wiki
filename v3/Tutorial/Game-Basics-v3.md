- status: complete
- version: 3.x
- follows from: [Getting Started](Getting-Started-v3)

## Create a New Game Directory

Inside your nodegame installation folder type

```
   cd bin
   node nodegame create-game gamename
```

This will create a new game folder named _gamename_ containing all the
necessary files that you can then modify to suit your needs.

Important! If your installation does not contain `bin/nodegame` file,
you can manually download the <a
href="https://github.com/nodeGame/nodegame-generator"
target="_blank">nodegame-generator</a> package. In a directory of your
choice type the following commands:

```
    git clone https://github.com/nodeGame/nodegame-generator.git
    cd nodegame-generator
    npm install
    cd bin
    node nodegame create-game gamename
```
<a name=directory_structure"></a>
## Directory Structure

When you create a new game with the nodegame-generator utility the
game folder will contain the following sub-folders and files:

Basics:

* **game/**
* **public/**
* **waitroom/**

Advanced:

* auth/
* channel/
* data/
* requirements/
* views/
* levels/
* package.json

In this basic guide we focus only on the items in bold. They are
enough to get you started. For information about the other folders and
files refers to the [Game Advanced](Game-Advanced-v3) page.

### game/ folder

The files in the `game` folder define the behavior of the game: the
default settings and available treatments, the sequence of game stages
and their implementation in different client types. The following
files are available:

* game.settings.js
* game.setup.js
* game.stages.js
* client_types/

#### game.settings.js

The `game.settings` file contains all the game variables. Examples of
game variables are: the number of coins that two players would divide
in an ultimatum game, or the exchange rate between experimental coins
and some real world currency.

It is possible to group together game variables under a common label
to define a _treatment_. Treatments are defined inside a special game
variable: the `treatments` object. Each treatment inherits all the
default game variables (defined outside the `treatments` object). In
addition, treatments can also define own game variables, or overwrite
default ones. 

#### game.setup.js

The `game.setup` file contains settings that are not directly related
to the game, but rather to the nodeGame engine. For example, if the
game should be executed in _debug_ mode or not, and the frequency of
update messages to exchange with the server.

#### game.stages.js

The `game.stages.js` file defines the _sequence_ of stages and steps
of the game. More details in the
[game sequence page](Game-Sequence-v3).

<a name="client_types"></a>
#### The client_types/ folder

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
page on [Client Types](Client-Types-v3).

### The public/ folder

The `public/` folder contains all the static files that will be served
by the game. At least one index file must be specified here.

If you wish to create HTML pages dynamically, for example customizing
the language of each page, you should use the `views/` folder. See the
[Views](Views-v3) page for help.

### The waitroom/ folder

The `waitroom/` folder contains the waitroom and the waitroom
settings.

The `waitingroom.settings.js` file controls the behavior of the
waiting room. The full list of options is described in the
[Waiting Room](Waiting-Room-v3) page.

    
## Next Topics

* Next:
  [Learn how to define game variables and treatments](Settings-and-Treatments-v3)
