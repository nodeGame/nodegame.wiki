# Timer API

- status: incomplete
- version: 0.9.x

## Overview

The Timer API is used to create new game timers, register a time
event, measure the time passed between two events, etc.

## Using the Timer API

The object `node.timer` contains all the method of the API.

`node.timer.createTimer()` creates a new instance of `GameTimer`,
which is a configurable object to measure time lapses, time
differences, and to fire events at a specific moment in time.

All registered timers have a reference under `node.game.timer.timers`.

### Automatic Timestamps

Some timestamps are automatically created. For example, the know the
time passed since the last step was loaded you can use the following:

```javascript
node.game.timer.getTimeStamp('stepping');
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
