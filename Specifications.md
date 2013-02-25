## Vision

The nodeGame 1.0 framework is designed to deal with problems related to running large social experiments over the Internet. We are developing our code with the understanding that things can and do go wrong when using Internet infrastructure. When failure occurs in any module, it should happen gracefully, without major consequences for the system. A well-designed experimental framework should permit the experimenter to “rewind” an experiment to the last moment before failure. A well-designed system should also enable the experimenter to make changes on-the-fly, to adapt the session to unexpected circumstances. 

## Delegation

Our framework uses a chain-of-command system where the experimenter has full control at the crucial moments of the experimental run. Outside of such crucial moments, subordinate systems are allowed to take over, although their execution can be terminated at any point in case the experimenter observes failure or undefined behavior.

In any decision the final word rests with the experimental server, or “choreographer”, but this idea should be used sparingly. The analogy here is the following: you don't go ask your boss's boss to approve every single thing you do as an employee – or said big-shot gets upset, and for good reason. The experimenter should be queried about important decisions, other decisions should be made at the appropriate level of delegation. While the experimenter should not be overloaded with needless decisions (e.g. "allow user A to exchange X with B?"), the experimenter should be allowed to override subordinate's pre-defined decisions. 

In some rare cases, or for testing purposes, the experimenter may indeed desire to control the session very closely, authorizing and inspecting each step of the experiment. Most of the time this should not be required however. Modules using simple games (e.g. a repeated ultimatum game) should be able to run without much external input from the experimenter. Alternatively, for more complex games the waiting room should take care of most of the tasks. Having a continuum of experimental automation available to the researcher is crucial given the varying needs of experimenter. It is fine to control a trial experimental run with two subjects closely, but waiting for the experimenter to have the last world could become very costly when running an experiment with a massive number of players (e.g. thousands or more).

## System Components

**Experimental Server ("Choreographer"):**
* In charge of high-level aspects of the session, which the experimentalist can manipulate
* Decides what games to run, with how many players, what kinds of players (generally any kind, but could pair up players of different genders, geographic locations, languages, etc.)
* Has ultimate control over the session
* Makes decisions about the starting of each game-stage. A stage could be 10 rounds, or just one round for a game where the experimenter wants to maintain control.
* Does NOT keep state, only checks for conditions being fulfilled (or not) in the register
* Decides what to do if something goes wrong with a game

**Register:**
* All messages between the Experimental Server and other components pass through here
* Keeps the “official state” of the experiment
* Provide an abstraction layer to a database, or persistent storage.
* Main function: receives commands, computes them according to state table, passes results to the relevant recipient (if any).
* Secondary function: outputs a stream of current messages, in the order in which they are processed in the state table. Storage engines use this stream to capture meaningful data about the experimental run.

**Storage Engine:**
* Has archival function, to provide experimental results
* Separate process that “listens” on the registers output and filters relevant information for storage.
* Could be as simple as a raw log file, or it could be a set of MySQL triggers, or even very complex systems for extremely large experiments.

**Waiting Room:**
* In charge of actual network connections with clients
* Start and shuts down processes on the clients' systems (i.e., “game clients”)
* Runs server-side
* Starts game logic, either server-side or client-side
* Ensures hand-shake between game logic and game clients
* Listens on the register for new commands
* Does not keep state on experimental run, only queries the register to check for conditions
* Does keep state regarding actual network connections, notifies experimental server in case something goes wrong
* Enforces chain-of-command: E.g.: if a client is already connected to a game logic, and a new start-game message arrives regarding the client's player, shuts down the client's current game process and the game logic.

**Game Logic:**
* Tracks current progress of the game
* Sole communication between game clients
* May or may not keep state, depending on specific needs
* E.g.: if no state is kept and something fails, the last valid step could be sent back to the register and the experimentalist could decide what to do with it. If state is kept, this may be difficult to do, and the whole game might need to be restarted.
* Started by waiting room, but writes results to register
* Persists after it has written results to register, so it can be queried again by experimental server (via waiting room), if no reply back in a certain period of time.
* Shut down by waiting room upon starting a new game logic.

**Game Client:**
* Client-specific GUI for the current game, created by the waiting room. 
* Alternatively, simulated agent, created by waiting room.
* Can be shut down by waiting room.

## Example run:

0. Players connect to waiting room, waiting room writes their addresses in register, experimental server listens on register and decides when game is ready to begin. Experimentalist is allowed to start the run when pre-conditions are met.
1. Experimental Server issues command to start game, recorded in register
  * Start-game command should have:
    * players
    * roles
    * game-specific parameters
2. Client waiting room listens on register and picks up start-game command
  * creates game-specific client instances
  * creates game logic (currently server-side, client-side t.b.i.)
  * connects the client instances with the game logic
3. Game logic takes care of gameplay, when it's done, it reports back to the register
4. Experimental server listens on the register, and decides what to do next, based on gameplay results, writes it back to register
5. Client waiting room listens on register, picks up start-game command
If any logic concerns players in the new start-game command, ask it to shut down and pass back control


Streamlined Example (in the middle there is always the register)


* Coreographer C opens waiting room A
* C sends waiting room rules to A

* Players comes to A
* Enough players are in A

* A opens enough Game Rooms for the players and sends them to the waiting room if A has been instructed so in the rules OR just send the signal back to C. C then sends further instructions to A about how to split the players into the Game rooms G

* G keep a local state and keep track of players actions.
* When G is done inform C

* More games OR experiment is over

