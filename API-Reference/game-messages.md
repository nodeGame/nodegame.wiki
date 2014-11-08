# Game Message

- status: complete
- version: 0.9.x

## Game Message

A game message is the fundamental data unit exchanges over the network
by `node` instances.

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
    to: "ALL", "ROOM", ["ID1", "ID2" ], "ID"
    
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
