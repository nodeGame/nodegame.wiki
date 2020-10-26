- status: complete
- version: 5.x

## Overview

The _Timer API_ is a subset of the [Client API](Client-API-v5) and it
is used to create new game timers, measure the time passed between two events, randomly fire events, etc.

## Using the Timer API

### Creating Timers

The object `node.timer` is automatically instantiated whenever a
nodegame-client object is created. It contains all the methods of the
Timer API, and allows one to instantiate new GameTimer objects.

A GameTimer is a configurable object to measure time lapses, time
differences, and to fire events at a specific moment in
time.

GameTimers pause automatically whenever the game is paused, and
resume automatically when the game is resumed.

To create a new GameTimer use the method `createTimer` or its alias `create`.

#### Examples

Create a timer that will fire "TIMEUP" event after 10 seconds.

```js
var timer = node.timer.create(10000);
// Timers do not start automatically.
timer.start();

// Anywhere in the game code you can listen to the "TIMEUP" event.
node.on("TIMEUP", function() {
    alert("Time is up!");
});
```

You can specify a recurrent timer that fires at periodic intervals specifying the `update` parameter.


```js
var timer = node.timer.create({

    // Timer expires after 10 seconds.
    milliseconds: 10000,

    // Every second the hooks are executed/fired.
    update: 1000,

    // An array of events or functions.
    hooks: [

        // Update functions receive the number of milliseconds left and a
        // reference to the game timer itself as input parameters.
        function(timeLeft, timer) {
            console.log((timeLeft/1000) + " seconds to go.");
        },

        // It is possible to specify the context of execution of a hook.
        {
            hook: function(timeLeft, timer) {
                console.log("Hello " + this.name + "! You have " +
                            (timeLeft/1000) + " seconds left.")
            },
            ctx: {
                name: 'Mickey'
            }
        },

        // This event is fired every second.
        'ONE_SECOND_PASSED',
    ]
});
// Timers do not start automatically.
timer.start();

// Anywhere in the game code you can listen to the "TIMEUP" event.
node.on("ONE_SECOND_PASSED", function(timeLeft, timer) {
    console.log((timeLeft/1000) + " seconds to go.");
});
```

To change the behavior of the timer when it expires use the `timeup` property.

```js
node.timer.create({
    milliseconds: 10000,
    timeup: 'TIMER_DONE' // Functions are accepted as well.
})
.start();
```

Finally, you can specify a name for a timer for your reference.

```js
var timer = node.timer.create({

    name: 'myName',

    milliseconds: 10000
})

timer.name; // myName
```

You can force a timeup early on with the method `doTimeUp`.

```js
var timer = node.timer.create(10000);
// Timers do not start automatically.
timer.start();
timer.doTimeUp();
```

#### Other Timer operations

- **stop**: stops and clear timer (resuming not possible, restart required),
- **pause**: pauses timer (resuming possible),
- **resume**: resumes a paused timer,
- **init**: inits a stopped timer (without starting it),
- **restart**: restarts a stopped timer (inits and starts it).

### setTimeout

The setTimeout is a shortcut to create and start a game timer with the same syntax of the JavaScript setTimeout method.

```js
node.timer.setTimeout(function() {
    console.log("Time expired!")
}, 10000);
```

Using the method from the Timer API instead of the native JS setTimeout brings about two advantages:

- the timeout is automatically paused and resumed when the game is paused and resumed,
- the timeout is tied to the step in which it is created and automatically disposed if the step is terminated earlier.


### Timer validity

Timers are valid only within the step in which they are created. This means that, regardless of whether the timer expired or not, the timer will be disposed when entering the next step.

To change the default behavior and extend the life of a timer across steps use the `validity flag`. For instance:

```js
node.timer.create({

    milliseconds: 10000,
    // Keeps the timer alive through all the steps of the current stage.
    validity: 'stage'
})
.start();

// With the setTimeout syntax.
node.timer.setTimeout(function() {
    console.log("Time expired!")
}, 10000, 'stage');
```

Accepted values for validity are:

- **ng**: as long as nodeGame is running (across games)
- **game**: the entire game (across stages)
- **stage**: the entire stage (across steps)
- **step**: current step (default).


### Setting Timestamps and Measuring Time Differences

GameTimers can be retrieved using the method `getTimer` and the name
of the timer, or directly by reference under `node.game.timer.timers`.

To destroy timers that are not needed anymore, use `destroyTimer` or
`destroyAllTimers` methods.

### Timestamps and Time Differences

It is possible to mark the time of specific event using the command
`setTimestamp` and a name of the timestamp.

```javascript
node.timer.setTimestamp('mytimestamp');
```

The command optionally takes a second parameter to set the timestamp
to a specific time, rather than `(new Date()).getTime()`.

To retrieve a timestamp later, use the command `getTimestamp` with the
name of chosen timestamp, or `getAllTimestamps` to get them all in an
object.

```javascript
node.timer.getTimestamp('mytimestamp');
```

To measure the time differences the following methods are available:

```javascript
// Time passed since a timestamp was defined.
node.timer.getTimeSince('mytimestamp');

// Time interval between two timestamps.
node.timer.getTimeDiff('mytimestamp', 'mysecondtimestamp');
```

#### Automatic Timestamps

The following timestamps are automatically created:

* **start**: time since the game has been started
* **paused**: time since the game has been paused for the last time
* **resumed**: time since the game has been resumed for the last time
* **stage** time since the game entered in the current stage  
* **step**: time since the the game entered in the current step

The timestamps above are overwritten every time the same event happens
while the game is executed. For instance, the 'step' timestamp is
overwritten at every new step.

However, the timestamp related to each specific 'step' are kept under
the name or the id of the step. That is, the timestamp related to the
beginning of step 1.1.1 is stored under '1.1.1'.

### Random Events

To fire an event or execute a callback randomly within a certain time
interval you can use the `randomEmit` and `randomExec` methods.

```javascript
// Fire an event randomly in the next 20 seconds.
node.timer.randomEmit('MYEVENT', 20000);

// Executes a callback function in the next 15 seconds.
node.timer.randomExec(myCallback, 20000);
```

## API

### Timer methods

* `createTimer`
* `destroyTimer`
* `destroyAllTimers`
* `setTimestamp`
* `getTimestamp`
* `getAllTimestamps`
* `getTimeSince`
* `getTimeDiff`
* `getTimer`
* `randomEmit`
* `randomExec`

### GameTimer Class

* `init`
* `fire`
* `start`
* `addHook`
* `removeHook`
* `pause`
* `resume`
* `stop`
* `restart`
* `isRunning`
* `isStopped`
* `isPaused`


## See Also

* [Timer class](https://github.com/nodeGame/nodegame-client/blob/master/lib/core/Timer.js)
