# Game Authorization

- status: incomplete
- version: 0.9.x

## Channel Authorization functions.

Optionally, a game-room can define the authorization and client id
generation handlers.

```js
// My first waiting room.
module.exports = function(node, channel, room) {
    // Verify client credentials.
    channel.player.authorization(function(header, cookies, reconnectingRoom) {
        return true; // Client authorized.
    });
    // Manual assignment of client id.
    channel.player.clientIdGenerator(function(headers, cookies, validCookie, ids, info) {
        return 'PLAYER_ID';
    });
```
