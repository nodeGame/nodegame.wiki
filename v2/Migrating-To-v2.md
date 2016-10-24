- status: complete
- version: 2.x

## Migrating to nodeGame 2.x

nodeGame version 2.x introduced only minor changes that are backward
incompatible. They are listed here:

1. `node.game.timer` is now a default object, containing the default
timer of the game. If your game already defined an object under the
same name (e.g. the VisualTimer object), it should be renamed or the
game might not run properly.

2. `settings.TIMER` in file `game.settings.js` is now a default object
containing the `timer` property of all the steps of the game. If your
setting file is already using a property with the same, it should be
renamed or the game might not run properly.

3. `settings.WAIT_TIME` in file `game.settings.js` is now the default
waiting time in case of disconnection of a player (in
milliseconds). If your setting file is already using a property with
the same, it should be renamed or the game might not run properly.

4. The following step-properties are now used by nodeGame: `init`,
`exit`, `frame`, `widget`, `timeup`, `reconnect`, `pushClients`. If
your game had already an step-property with the same, it should be
renamed or the game might not run properly.

### Recommended adjustments

While your game will run by taking care of all the points in the list
above, some other adjustments are recommended. In fact, some functions
that were present in the game folder have now been standardized in the
server. These functions include the logic files for the waiting and
requirements rooms. If you have not customized any of the following
files, you should delete them, so that the server will use its
internal functions instead:

- requirements/requirements.js
- waitroom/waitroom.js

## Next Topics

Next: [Start the Tutorial v.2](Getting-Started-v2)
