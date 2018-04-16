- status: in progress
- version: 4.x

## Introduction

The _InfoPanel API_ is a subset of the [Window](Window-API-v4) API. The Info
Panel is configurable extra panel at the top of the screen, normally placed
between header and main frame.

TODO IN PROGRESS!!

### Generate the Info Panel

- **W.generateInfoPanel()**

#### API methods

- **InfoPanel.clear()**

- **InfoPanel.destroy()

- **InfoPanel.toggle()
  
#### Examples:

```javascript
// Pre-load some pages.
W.preCache(['page1.html', 'page2.html'], function() {
    startMyGame();
});

// Add a new page to the cache.
W.loadFrame('page3.html', undefined, {
    storeMode: 'onLoad'
});

// Force the download of a cached page from the server.
W.loadFrame('page1.html', undefined, {
    loadMode: 'reload'
});
```  


## Sources

- [Full source and documentation](http://nodegame.github.io/nodegame-window/docs/lib/GameWindow.js.html)
- [Ultimatum Game Example](https://github.com/nodeGame/ultimatum/blob/master/game/client_types/includes/player.callbacks.js
)
