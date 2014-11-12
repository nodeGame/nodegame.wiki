# Game Server API

- status: incomplete
- version: 0.9.x

## Server Messages

The nodeGame servers can be controlled and queried via messages.

Some of the commands accepted by the AdminServer include:

- `SERVERCOMMAND_ROOMCOMMAND`<br>
  Instructs clients in a room to be setup, started, paused, resumed or stopped.
- `SERVERCOMMAND_INFO`<br>
  Queries the server for information about channels, rooms, clients or games.
- `SERVERCOMMAND_STARTBOT`<br>
  Starts a PhantomJS instance connected to the server, using clientType
  'autoplay'.

For more information, refer to the implementation of [AdminServer](
https://github.com/nodeGame/nodegame-server/blob/master/lib/servers/).

Examples:

```javascript
// Pause all players in a given room.
node.socket.send(node.msg.create({
    target: 'SERVERCOMMAND',
    text:   'ROOMCOMMAND',
    data: {
        type:    'PAUSE',
        roomId:  roomId,  // roomId must be defined
        doLogic: false,
        clients: 'players',
        force:   false
    }
}));

// Start a PhantomJS bot.
node.socket.send(node.msg.create({
    target: 'SERVERCOMMAND',
    text:   'STARTBOT'
}));

// Get a list of channels.
node.socket.send(node.msg.create({
    target: 'SERVERCOMMAND',
    text:   'INFO',
    data: {
        type:      'CHANNELS',
        extraInfo: true
    }
}));
// Listen for the response.
node.on.data('INFO_CHANNELS', function(msg) {
    Object.keys(msg.data).forEach(function(channel) {
        console.log(msg.data[channel].name);
    });
});
```

## Bots

TODO
