# Game Message

- status: incomplete
- version: 0.9.x

## Game Message

A game message is the fundamental data unit exchanged by `node`
instances.

It is is composed of the following fields:

```javascript

    // A random generated unique id.
    id: 735605,
    
    // The session id as communicated by the server
    // upon connection. Messages with a wrong session
    // id will not be delivered.
    session: "2614842012990266",
    
    // The id of the client were the message was generated.
    from: "435250987065956",
    
    // The action field: "say", "set", or "get".
    action: "say",
    
    // The target field (see below for all accepted values).
    target: "DATA",
    
    // The client id of the recipient of the message.
    to: "ID"
    
    // The game stage during which the message was created.
    stage: GameStage {
         stage: 1,
         step: 1,
         round: 1
    },

    // An optional field containing
    data: Array[4],
    
    // The timestamp of the creation.
    created: "8-11-2014 13:28:47 898",

    // A flag indicating whether this messages was forwarded.
    forward: 0,

    // The priority of the message. High priority
    // messages are fired also when te game is paused.
    priority: 0,
    
    // A flag indicating whether an acknowledgment of
    // the reception is requested. (NOT USED AT THE MOMENT).
    reliable: 1
```

### The TO field

The **TO** field is a string with the client id or client id alias of the receiver.
It can also accept the following special values:

 - `ALL`: delivers to all clients in all channels,
 - `CHANNEL`: delivers to all clients connected to the same channel as
   the sender,
 - `ROOM`: delivers to all clients connected to the same room as the
   sender
 - `CHANNEL_channel_name`: delivers to all clients in the channel
   with name `channel_name`
 - `ROOM_room_id`: delivers to all clients in the room with id
   `room_id`
   
The TO field can be modified by the server if the sender does not have
the permissions to send a message to a particular recipient or set of recipients.
   
### The TARGET field

The **TARGET** field specify the semantic meaning of the message. It can contain the following values:

 - `HI`: welcome message by the server upon successful connection,
 - `DATA`: generic data message,
 - `REDIRECT`: message will redirect the client to a new url
 - `ALERT`: an alert message will be displayed in the client window
 - `PLAYER_UPDATE`: message containing an update from a player
   (e.g. change of state or stage levels)
 - `LANG`: message will set the default language of the client
 - `SETUP`: message will setup one or more features of the client
 - `GAMECOMMAND`: message will execute a game command: "start",
   "stop", etc.
 - `SERVERCOMMAND`: a client is invoking a server command 
 - `PCONNECT`: a new player connected in the same room
 - `PDISCONNECT`: a player disconnected from the same room
 - `PRECONNECT`: a previously disconnected player reconnected
 - `MCONNECT`: an administrator client (monitor) connected in the same
   room,
 - `MDISCONNECT`: an administrator client (monitor) disconnected from
   the same room,
 - `PRECONNECT`: a previously disconnected administrator (monitor)
   reconnected
 - `PLIST`: message containing an updated player list
 - `MLIST`: message containing an updated admin (monitor) list
 
The server will ignore the message if the client does not have the
permission for a specific target. By default, players can send only
`DATA`, and `PLAYER_UPDATE` messages.
