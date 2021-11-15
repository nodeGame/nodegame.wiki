 - status : complete
 - version : 7.x

## Illustration

![Illustration of the DebugInfo widget](v7/assets/widgets/debug-info-widget.jpeg)

## Introduction

The DebugInfo widget displays information about the current state of
the node instance.

## Main Options

- **intervalTime**: refresh time in milliseconds for the
    widget. Default: 1000.
  
## Main methods

- **updateAll**: updates all information.


## Usecase

```js
// Creates and append a new DebugInfo widget.
var root = document.body;
var chat = node.widgets.append('DebugInfo', root);

```

## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/DebugInfo.js)
- [List of Widgets](Widgets-List-v7)
