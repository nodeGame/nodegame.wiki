- status: complete
- version: 4.x

## Migrating to nodeGame 4.0

- Removed W.getScreenInfo(). Just use window.screen!
- `#W.getEventButton()` and `#W.addEventButton()` changed input parameters (following changes W.get).


- Removed `init()` method from all widget's contructor (it is called automatically by API).


- Removed widgets css/ folder, now in nodegame-server.


15. node.emit('STEPPING', curStep, nextStep); old and new stage

- `LanguageSelector` sets Window URI prefix and notify server of language selections, according to options.


## Next Topics

Next: [Start the Tutorial v.3](Getting-Started-v4)
