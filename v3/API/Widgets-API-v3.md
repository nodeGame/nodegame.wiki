- status: incomplete (missing some of the widget description pages)
- version: 3.x

## Introduction

Widgets are reusable user interface components that can be loaded
dynamically in a nodeGame game. They serve multiple purposes. For
example, they can display the values of internal timer objects, the
number of remaining rounds in a stage, the amount of monetary rewards
gained by a player so far, etc. They can also offer a chat window to
communicate between experimenter and participants, or simply display
debugging information during the development and testing of the
experiment.

## Available Widgets

- [Visual Timer](VisualTimer-Widget-v3): displays a countdown-timer.
- [Visual Round](VisualRound-Widget-v3): displays a the count of rounds,
  stages, and steps.
- [Choice Table](ChoiceTable-Widget-v3): creates a configurable table
  that reacts to user's clicks.
- [Choice Table Group](ChoiceTableGroup-Widget-v3): groups together and
  manage multiple choice tables.
- [Choice Manager](ChoiceManager-Widget-v3): groups together and
  manage multiple choice-type widgets.
- [Mood Gauge](MoodGauge-Widget-v3): displays an interface to measure
  mood.
- [SVO Gauge](SVOGauge-Widget-v3): displays an interface to measure
  Social Value Orientation (S.V.O.).
- [Done Button](DoneButton-Widget-v3): displays a configurable button
  that calls `node.done`.
- [Money Talks](MoneyTalks-Widget-v3): displays a box to visualize
  monetary earnings during a game.
- [Language Selector](LanguageSelector-Widget-v3): builds a language
  selector form.
- [Debug Info](DebugInfo-Widget-v3): displays information about the
  state of the node instance.
- [Visual Stage](VisualStage-Widget-v3): displays current, previous and
  next stage of the game.
  
### Available, but description still missing
  
- [Chat](Chat-Widget-v3): builds a chat interface with different
  communication options.
- [Chernoff Faces](ChernoffFaces-Widget-v3): builds a interface to create
  configurable Chernoff faces.
- [Feedback](ChernoffFaces-Widget-v3): builds a configurable feedback form.
- [Wall](Wall-Widget-v3): displays a short log of all exchanged messages.
- [D3](D3-Widget-v3): creates charts with the
  [D3 library](http://d3js.org/). Experimental!

## Creating and destroying widgets

Widgets are created accessing through the object `node.widgets`.

```js
// Creating and appending a widget to the page.
var root = W.getElementById('myRoot');
var timer = node.widgets.append('VisualTimer', root);

// Without generating HTML.
var widget = node.widgets.get('MoodGauge');

// Integrating a custom widget.
var options = {};
var customWidget = new MyCustomWidget(options);
node.widgets.append(customWidget, root);
```

After a new widget is created a reference to is added inside the array
`node.widgets.instances`.

### Widgets methods and properties

All widgets implement a set of standard methods, that is:

- **hide/show**: makes the widget visible or invisible.
- **disable/enable**: the widget stays visible, but it is not
  clickable.
- **unhighlight/highlight**: highlights the widget in some way, or
  restores its appearance to default.

- **getValues/setValues**: gets/sets the current selection of the
  widget (when available).
- **destroy**: removes any listener defined by the widget, removes
  HTML created by the widget from the DOM, and removes its reference
  from \texttt{node.widgets.instances}.
- **setTitle**: writes content to the HTML title of the widget.
- **setFooter**: writes content to the HTML footer of the widget.
- **setContext**: sets the Twitter-Bootstrap context, i.e. 'primary',
  'info', 'success', 'warning', or 'danger.'


After a widget has been appended to the DOM, the following references
to the HTML elements of the interface are added as properties of the
widget:

- **panelDiv**: the main div containing all sub-elements.
- **headingDiv**: the div containing the title of the widget.
- **bodyDiv**: the div containing the main content of the widget.
- **footerDiv**: the div containing the footer of the widget (hidden
  by default).

## Widget-steps

Widgets-steps are a particular type of
[steps](Step-Callback-Functions-v3) where a widget is loaded in the
frame and waits for some user input. When `node.done` is called, the
widget checks if the input is correct, and in case it is not, it will
not let the player step forward. Correct and incorrect values are
stored and sent to the server when the game advances.

To create a widget-step, just add a `widget` property to an existing
step:

```javascript
stager.extendStep("mood", { widget: "MoodGauge" });
```

## Creating a New Widget

New widgets are created by registering a class to the widgets
collection `node.widgets`. All the default widgets methods and
properties will be added to the every new instance. 

The method `append` needs to be implemented in order to make sure that
the widget is correctly added to the DOM. 

```javascript
(function(node) {  // self-executing function for encapsulation
    
    // Register the widget in the widgets collection.
    node.widgets.register('DoneButton', DoneButton);

    // Add Meta-data

    DoneButton.version = '0.2.0';
    DoneButton.description = 'Creates a button that if ' +
        'pressed emits node.done().';

    // Title is displayed in the header.
    DoneButton.title = 'Done Button';
    // Classname is added to the widgets.
    DoneButton.className = 'donebutton';

    // Dependencies are checked when the widget is created.
    DoneButton.dependencies = { JSUS: {} };
    
    // Constructor taking a configuration parameter.
    // The options object is always existing even if no
    // 
    function DoneButton(options) {
        // ...
    }
    
    // Implements the Widget.append method.
    DoneButton.prototype.append = function() {
        this.bodyDiv.appendChild(this.button);
    };
    
    // Implements the Widget.listeners method.
    DoneButton.prototype.listeners = function() {
        // Listeners added here are automatically removed
        // when the widget is destroyed.
    };
    
})(node);
```

## 

## Sources

- [Inline documentation](http://nodegame.github.io/nodegame-widgets/docs/index.js.html)
- [Widgets class (node.widgets)](https://github.com/nodeGame/nodegame-widgets/blob/master/lib/Widgets.js)
- [Widget class](https://github.com/nodeGame/nodegame-widgets/blob/master/lib/Widget.js)
- [Widgets folder](https://github.com/nodeGame/nodegame-widgets/tree/master/widgets)
