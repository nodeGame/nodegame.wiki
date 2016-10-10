- status: complete
- version: 3.x
- follows from: [Game Advanced](Game-Advanced-v3)

The waiting room is the component responsible for dispatching new
games when certain criteria are met. It is highly configurable, and
its settings are stored in file `waitroom/waitroom.js`.

### List of options

* EXECUTION\_MODE: (string) The execution mode of the waiting
room. Each mode requires different settings, and might interpret the
same option in a different way. Available modes:

   - ´WAIT_FOR_N_PLAYERS´: the game starts as soon as the desired
        number of players is connected.
   - ´TIMEOUT´: a date and a time in the future is scheduled. At that
        moment in time, the waiting room checks whether enough players
        are connected to start the game.

* POOL\_SIZE: (integer) Waits for at least POOL_SIZE players before
  starting a new game.

* GROUP\_SIZE: (integer) When enough players are connected, GROUP_SIZE
  players will be moved inside the new game room. GROUP_SIZE must be
  smaller or equal to POOL_SIZE, and multiple game rooms will be
  created at the same time if POOL_SIZE is a multiple of
  GROUP\_SIZE. If POOL_SIZE is larger than GROUP_SIZE, but not a
  multiple, the players that will be moved inside the game room will
  be selected randomly, and the remaining will continue waiting until
  conditions for creating new game rooms are met again.

* CHOSEN\_TREATMENT: (string|undefined) The name of the treatment that
  will be chosen for the game rooms. If undefined, a random treatment
  will be chosen. If equal to `treatment_rotate`, treatments will be
  assigned sequentially to new game rooms.

* MAX\_WAI\T_TIME: (integer|undefined) The maximum number of
  milliseconds a player is allowed to wait in the waiting room. If
  set, the player will be disconnected if the timer expires.

* ON\_TIMEOUT: (function) If set, this function will be executed on the
  clients when the MAX\_WAIT\_TIME timer expires.

* ON\_TIMEOUT\_SERVER (function) If set, this function will be
  executed on the server the the MAX\_WAIT\_TIME timer expires. The
  context of execution is `WaitingRoom`.
    
* START\_DATE: (string|object) Overrides `MAX_WAIT_TIME`. Accepted
values are any valid argument to `Date` constructor, for example:
`December 24, 2016 23:59:59`, or `new Date().getTime() + 30000`,

* DISPATCH\_TO\_SAME\_ROOM: (boolean) If TRUE, every new group will be
  added to the same game room -- the one created first. Default,
  FALSE. Notice the game must support adding players while it is
  running.
  
* logicPath: (string) If set, a custom implementation of the wait room
  will be used.


## Next

* [Requirements Checkings](Requirements-Checkings-v3)

## Sources

 * [Waiting Room](https://github.com/nodeGame/nodegame-game-template/blob/master/waitroom/waitroom.js)
 * [Waiting Room Server](https://github.com/nodeGame/nodegame-server/blob/master/lib/rooms/WaitingRoom.js)

## Go Back to 

* [Home](Home)
