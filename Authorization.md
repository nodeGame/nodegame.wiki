# Game Authorization

- status: complete
- version: 0.9.x

## Authorization file

The authorization file is named `auth.js` and it must be found inside
the `auth/` directory of the game.

The authorization file can specify:

  - how the unique client-ids are generated,
  - whether a new connection to the channel is authorized.

Both methods receive two input parameters:

  - **channel**: the current channel object
  - **info**: an object containing the following additional information:

For the authorization function the info object contains:

  - headers: The headers of the connection
  - cookies: The cookies of the client,
  - startingRoom: The name of the room to which the client wants to
    connect,
  - clientType: The type of the client, typically 'player', if
    connecting to the player-endpoint of the channel.


For the client-id generator function the info object contains:

  - headers: The headers of the connection
  - cookies: The cookies of the client,
  - validSessionCookie: True, if the sesssion-cookie is valid,
  - socketObj: A socket object to send messages to the client
  - room: The name of the room to which the client wants to connect,

The authorization function must return true, if the client is
authorize to connect, false otherwise.

The client-id generator function must return the id of the newly
connected client. The id must be a unique string, otherwise an error
is raised.

If the authorization function returns false, the client-id generator
function is not invoked.

If no authorization function is specified, all clients are authorized.

If no client-id generator function is specified, ids are randomly
assigned to clients.

### Auth file example

The file must implement an export function that receives an `auth`
object as input parameter.

The `auth` object exposes two methods to authorize the clients and
assigning ids: `authorization`, and `clientIdGenerator`. Both methods
accept a variable number of input parameters, in the following order.

   - The name of a channel owned by the game (optional)
   - The name of the endpoint, 'admin' or 'player' (optional)
   - The callback function

If only the callback function is specified, then it is applied to all
channels created by the game. If the channel is specified, it is
applied to both admin- and player-endpoint. If all parameters are
specified, the callback is applied to the specific endpoint of the
spefic channel.


```javascript
module.exports = function(auth) {

    function authPlayers(channel, info) {
       // My Authorization code.
    }

    function idGen(channel, info) {
       // My Id-Generation code.
    }

    auth.authorization('ultimatum', 'player', authPlayers);
    auth.clientIdGenerator('ultimatum', 'player', idGen);
};
```

For a complete example refer to the
[Authorization file of the Ultimatum game](https://github.com/nodeGame/ultimatum/blob/master/auth/auth.js).


## Channel Authorization functions.

Optionally, a game-room can define the authorization and client id
generation handlers. This option is deprecated, and might be removed
in future versions of nodeGame.

```javascript
// My first waiting room.
module.exports = function(node, channel, room) {
    // Verify client credentials.
    channel.player.authorization(function(channel, info) {
        return true; // Client authorized.
    });
    // Manual assignment of client id.
    channel.player.clientIdGenerator(function(channel, info) {
        return 'PLAYER_ID';
    });
```
