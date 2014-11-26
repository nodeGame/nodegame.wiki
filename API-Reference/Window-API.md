# Window API

- status: incomplete
- version: 0.6.x

## Introduction

GameWindow provides a handy API to interface nodeGame with the browser window.

Creates a custom root element inside the HTML page, and insert an iframe element
inside it.

Dynamic content can be loaded inside the iframe without losing the javascript
state inside the page.

Loads and unloads special javascript/HTML snippets, called widgets, in the page.

Defines a number of predefined profiles associated with special configuration of
widgets.

Depends on nodeGame-client and JSUS. GameWindow.Table and GameWindow.List depend
also on NDDB.
Widgets can have custom dependencies, which are checked internally by the
GameWindow engine.

## Usage

Refer to the documentation of [GameWindow](
http://nodegame.github.io/nodegame-window/docs/lib/GameWindow.js.html) and its
modules for a full description.
The methods of `GameWindow` can be accessed over the global `W` object.

Additionally, the client code of the Ultimatum game has some well-documented
usage of the `GameWindow` [here](
https://github.com/nodeGame/ultimatum/blob/master/server/game.player.js) and
[here](
https://github.com/nodeGame/ultimatum/blob/master/server/includes/player.callbacks.js
).

### Frame loading

The main contents of a page are normally contained within an iFrame.
This frame has to be created first if it doesn't exist yet:

```javascript
if (!W.getFrame()) W.generateFrame();
```

After this, pages can be loaded from URLs using the `loadFrame` method.
A callback can be given as an optional parameter which will be called once the
page is fully loaded.

```javascript
W.loadFrame('/mygame/intro.html', function() {
    W.getElementById('label').innerHTML = 'Loaded!';
});
```

There is the possibility to specify JavaScript files to be inserted whenever
frames are loaded.
Scripts can be loaded for all pages or just specific pages.
This is achieved with `initLibs`, which has to be called before using
`loadFrame`:

```javascript
// Adds 'util.js' to all pages, 'intro-fun.js' just to 'intro.html'.
W.initLibs(['/mygame/util.js'],
    {'/mygame/intro.html': '/mygame/intro-fun.js'});
```

### Screen locking

The entire page can be grayed out and all inputs disabled using `lockScreen`.
An optional parameter specifies a message to be shown over the screen.
`unlockScreen` undoes the lock and the state of the lock can be queried with
`isScreenLocked`.

Example:

```javascript
W.lockScreen('You must wait.');
setTimeout(function() {
    if (W.isScreenLocked()) W.unlockScreen();
}, 3000);
```

### Header manipulation

The header is an area separate from the main iFrame, useful for showing
information that persists over several frame loads.

After generating the header, elements can be added to it and its position
relative to the central frame can be changed:

```javascript
var header = W.getHeader() || W.generateHeader();
W.setHeaderPosition('bottom');
header.appendChild(document.createTextNode('You are using a computer.'));
```

### Caching

TODO:
- loadFrame
- preCache

## Building the Module

You can create a custom build using the make.js script in the bin directory:

```shell
# Full build, about 20 KB minified.
node bin/make.js build -a

# Bare build, about 8 KB minified.
node bin/make.js build -B

# See output for advanced usage:
node bin/make.js -h
```
