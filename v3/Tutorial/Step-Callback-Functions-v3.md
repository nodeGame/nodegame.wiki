- status: complete
- version: 3.x
- follows from: [Client Types](Client-Types-v3)

## Overview

The step callback is defined in the `cb` (callback) step property
associated with a step. The step callback is executed after a step has
been initialized, and its frame -- if defined -- fully loaded. The
user cannot yet interact with the page until the execution of the step
callback is finished.

Step callbacks have two purposes:

- handle user interaction with the page
- call `node.done()` when the step is completed.

## Implementation

As any other step property, the step callback is defined by extending
a step of the game sequence using the [Stager API](Stager-API-v3).

```javascript
stager.extendStep('instructions', {
    cb: function() {
        console.log('I am the step callback.');
        console.log('I decide when terminate this step!');
        // ...
    }
});
```

### Terminate the step: the node.done() procedure

The step callback must also listen to the action or condition that
makes the step _done_. For example, a step is _done_ if the user
clicks a certain button on screen, or a specific game message is
received from the server, or a timeout expires, etc. When this happens
`node.done()` must be invoked. For example:

```javascript
stager.extendStep('instructions', {
    cb: function() {
        console.log('I am the step callback.');
        console.log('I decide when terminate this step!');
        // The user clicks a button when he/she finished
        // reading the instructions page.
        var button = W.getElementById('read');
        button.onclick = function() {
            node.done('ok!');
        };
    }
});
```

1. When `node.done()` is called the `done` callback is triggered (if
defined). The callback receives any parameter passed to `node.done()`
and evaluates them and any other condition necessary to finish the
game. In case a condition is not satisfied, and step should not be
terminated, the `done` callback can return false to abort the
`node.done()` procedure. 

2. In case everything is OK, the `done` callback can simply exit, and
in this case every parameter passed to `node.done()` will be sent to
the server, along with data about the duration of the step, and
whether a 'TIMEUP' event occurred. If multiple parameters are
specified, separate entries will be sent.

3. The `done` callback can also have its own return value to send to
server. If multiple values need to be sent, they must be encapsulated
in an array. Any value returned by the `done` callback will overwrite
the input parameters of `node.done()`.

4. The state of the client then marked as `DONE`, and no further
actions are possible in this step. 

5. Depending on the [synchronization rule](Synchronization-v3) of the
step, the game will enter into the next step or wait for all the
players to be done (default).

### Retrieving the value of a done message

The _done_ message is stored in the internal database of the logic,
together with any parameter that are passed along, and other important
information such as the player id, the time passed within the step,
and if a timeup event was registered. For example:


```javascript
// Client side (player.js).
node.done({ offer: 100 });

// Server side (logic.js).
// The message was saved into the memory and can be accessed.
node.game.memory.select('done').first();

//   {
//      "time": 10313,
//        "timeup": false,
//        "done": true,
//        "player": "f18a4b6560d145008e6f951154d74d86",
//         "stage": {
//            "stage": 1,
//            "step": 1,
//            "round": 1
//        },
//        "offer: 100,
//        "timestamp": 1440000935392
//    }
```


#### The Client API and the Window API

In a step callback the game developer should make use of the
[Window API](Window-API-v3) to handle the interaction with the page,
and of the [Client API](Client-API-v3) to communicate with the
server. Both are available through the `node` object.

`node` object which is available inside a step callback. When the step
callback is executed in the browser, additionally the `node.window`
object is available (aliased to the global `W` object), exposing
methods to manipulate the browser's window.

Common API operations here are:

* sending game messages: 

```javascript

    // node.say

    // Sends a message labeled 'Hello!' to the game room's logic.
    node.say('Hello!');
    // Send a message labeled 'offer' to a certain receiver,
    // with a data value equal to 100.
    node.say('offer', receiverId, 100);
    
```


* setting a timer:

```javascript
   // Creates a timer that will emit after 10 seconds
   // the local event 'TIMEUP'.
   var timer = node.timer.createTimer(10000);
   timer.start();
```

* registering event listeners:

```javascript
   // node.on.data
   
   // Listens to incoming message of type 'data'
   // For example, node.say sends messages of type 'data'.

   node.on.data('Hello!', function(msg) {
       console.log('Somebody says hello: ', msg.from);
   });   

   // node.on
   
   // Listens to local events
   
   node.on('TIMEUP', function() {
       console.log('The timer expired.');
   }); 
```

Important! An event listener registered inside the step callback
function will always catch all the events generated by incoming
messages in that step. In fact, messages arriving before the execution
of the step callback function is terminated (including asynchronous
loading of a frame) are buffered and emitted only afterward.

* accessing the game dataset (usually on the logic client type):

```javascript
   // Select all offers greater than 10.
   var db = node.game.memory.select('offer', '>' 10).fetch();
```

* accessing the list of connected (usually on the logic client type):

```javascript
   // Sends a message to all connected players.
   node.game.pl.each(function(p) {
       node.say('Hi!', p.id);
   });
```

### Default Callback

Notice that if the callback property (`cb`) of a step is not defined
nor extended, the default callback is applied. The default callback
just prints the name of the step, does nothing.

It is possible to overwrite the default callback with a custom one:

```javascript
stager.setDefaultCallback(function() {
    console.log('I am the new default callback!');
});
```

The default callback is inserted into all steps that did not define
one when the stager gets finalized, i.e. by calling
`stager.getState()`.

## Next Topics

* [Event Listener](Event Listener-v3)
