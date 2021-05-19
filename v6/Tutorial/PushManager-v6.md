- status: complete
- version: 6.x
- follows from: [Disconnections and Reconnections](Disconnections-and-Reconnections-v6)

## How to Enable the Push Manager

The push manager "pushes" clients that are lagging behind in the game
sequence to go to the next step.

To enable this feature, in the logic client type, add the property `pushClients`
to the steps and stages that require this feature, like in the example below:

```javascript
// In logic.js

// Enable pushClients with default settings.
stager.extendStep('step_with_default_push', {
    pushClients: true,
});

// Or with custom settings.
stager.extendStep('step_with_custom_push', {
    pushClients: {
        offset: 20000, // Default: 5000
        reply:   5000, // Default: 2000
        check:   2000  // Default: 2000
});
```

_Note:_ Make sure that the steps with `pushClient` enabled have a timer set either in the
`TIMER` object in [game.settings.js](Settings-and-Treatments-v6) or directly as a step property.

### How does it work

1. When the step timer expires, if there are still clients that have
not yet finished the current step (stageLevel equals to DONE), then the
push manager will start a timer of duration `offset`.

2. At the end of this timer, clients that are not yet DONE (or that
have not stepped forward) will be pinged.

3. Upon receiving the ping, the client will try to call the step
timeup function, and then try to step forward.

4. The reply to the ping must arrive to the logic before
`reply` milliseconds, otherwise the client will be
disconnected.

5. If a reply is received in time, then another timer is started of
duration `checkPush`, after which it will be checked if the
client has successfully stepped forward. If not, the client will be
disconnected.

## Next

* [Learn about how to dynamically create pages and views](Views-v6)

## Sources

* [PushManager Class](https://github.com/nodeGame/nodegame-client/blob/master/lib/core/PushManager.js)
* [Listener for Push Events](https://github.com/nodeGame/nodegame-client/blob/master/listeners/internal.js)
* [Listener for Timeup](https://github.com/nodeGame/nodegame-server/blob/master/lib/rooms/GameRoom.js)

## Go Back to

* [Go Live](Go-Live-v6)
* [Home](Home)
