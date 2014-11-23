# Game Client API

- status: incomplete
- version: 0.6.x

## Introduction

Collections of useful and reusable javascript code snippets for nodegame-client.

## Usage: node.widgets.append

Loading a widget from a nodeGame game is very easy:

```js

	var options = {};
	var root = W.getElementById('myRoot');

	var wall = node.widgets.append('Wall', root, options);

	// or

	var wall = node.widgets.get('Wall', options);

	// some operations

	wall.append(root);

	// or

	var myCustomWidget = new myCustomWidgets(options);
	node.widgets.append(myCustomWidget, root);

```

### First parameter: Widget object or string

This can be either a string representation of one the widgets objects
already inside the node.widgets.widgets collections or a new
object. In the latter case, the widget is added to the collection (if
valid).

### Second parameter: Root element

This parameter is later passed to the ```append``` method of the
widget. If no root element was specified, a root is automatically
determined through ```node.window.getScreen```. This parameter is
obviously absent in ```node.widgets.getWidget```.

### Third parameter: Options

This parameter is optional and its properties vary from widget to
widget. Some are widget-independent.

The same fieldset object in the example above can also be passed as
one of the properties of the ```options``` object in the
```node.widgets.append``` method. In this case, the latter has highest
priority, and can override the fieldset settings of the constructor.

```js
	var wall = node.widgets.append('Wall', root_element, {fieldset: false});
```

#### On event property

A standard javascript event listener ('onclick', 'onfocus', 'onblur',
'onchange', 'onsubmit', 'onload', 'onunload', and 'onmouseover') can
be passed as parameter and it is added to the root element of the
widget.

```js
		var options = {
			onclick: function () {
				// do something
			}
		};
	}
```

## How to write a new nodeGame widget

In order to preserve encapsulation, a widget should always be wrapped
in a self-executing function.

```javascript
(function (exports) {

// Register a widget to the global collection.
node.widgets.register('myWidget', myWidget);

function myWidget(options) {
    // Init.
}
// More code here
})();
```

Widgets must define a number of constants describing their expected
behavior, version, dependencies and so on.


```javascript
myWidget.title = 'Foo';
myWidget.className = 'foo_fieldset';

myWidget.version = '0.3';
myWidget.description = 'This widget does cool stuff';

myWidget.dependencies = {
    JSUS: {}
};

function myWidget (options) {
    // init
}

// More code here
```


## Build

You can create a custom nodegame-window build using the make.js file in the bin directory.

```javascript
// Select which widgets to include.
node make.js build -a // Full build.
// Select which widgets to include.
node make.js build -w msgbar,visualstate -o mywidgets.js
```

## Make help

  Usage: make.js [options] [command]

  Commands:

    clean
    Removes all files from build folder

    build [options] [options]
    Creates a custom build of nodegame-widgets.js

  Options:

    -h, --help     output usage information
    -V, --version  output the version number

  Usage: build [options] [options]

  Options:

    -h, --help           output usage information
    -l, --lib <items>    choose libraries to include
    -A, --analyse        analyse build
    -a, --all            full build of JSUS
    -o, --output <file>
