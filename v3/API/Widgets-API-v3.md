- status: complete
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
- [Choice Table](ChoiceTable-Widget): creates a configurable table
  that reacts to user's clicks.
- [Choice Table Group](ChoiceTableGroup-Widget): groups together and
  manage multiple choice tables.
- [Choice Manager](ChoiceTableGroup-Widget): groups together and
  manage multiple choice-type widgets.
- [Mood Gauge](MoodGauge-Widget): displays an interface to measure
  mood.
- [SVO Gauge](SVOGauge-Widget): displays an interface to measure
  Social Value Orientation (S.V.O.).
- [Done Button](DoneButton-Widget): displays a configurable button
  that calls `node.done`.
- [Money Talks](MoneyTalks-Widget): displays a box to visualize
  monetary earnings during a game.
- [Language Selector](LanguageSelector-Widget-v3): builds a language
  selector form.
- [Chat](Chat-Widget): builds a chat interface with different
  communication options.
- [Chernoff Faces](ChernoffFaces-Widget): builds a interface to create
  configurable Chernoff faces.
- [Feedback](ChernoffFaces-Widget): builds a configurable feedback form.
- [Visual Stage](VisualStage-Widget): displays current, previous and
  next stage of the game.
- [Wall](Wall-Widget): displays a short log of all exchanged messages.
- [D3](D3-Widget): creates charts with the
  [D3 library](http://d3js.org/). Experimental!

## Using Widgets

Loading a widget from a nodeGame game is very easy:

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

See the documentation of [Widgets.append](
http://nodegame.github.io/nodegame-widgets/docs/lib/Widgets.js.html#widgets.append
) for a detailed description.

## Creating Widgets

New widgets should follow the structure of
[Widget](http://nodegame.github.io/nodegame-widgets/docs/lib/Widget.js.html).
When a new widget is registered, missing methods are copied over from this base
class.

On calling `Widgets.append`, a panel is created for the widget object, which can
contain a heading, a body and a footer.
These are stored in the widget object `w` as `w.panelDiv`, `w.headingDiv`,
`w.bodyDiv` and `w.footerDiv` respectively.
The body is created automatically and so is the heading/footer as long as the
widget class has a `title`/`footer` field.

The widget's `append` method should pack all necessary HTML elements into its
`bodyDiv`.

See the [StateBar](
https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/StateBar.js)
widget for an example of a minimal yet useful example:

```javascript
(function(node) {  // self-executing function for encapsulation
    ...
    // Register the widget to be findable by Widgets.append.
    node.widgets.register('StateBar', StateBar);

    // Widget description.
    StateBar.version = '0.4.0';
    StateBar.description =
        'Provides a simple interface to change the stage of a game.';

    // This title will be placed in the heading by default.
    StateBar.title = 'Change GameStage';
    // The widget's panel will receive this class.
    StateBar.className = 'statebar';

    function StateBar(options) { ... }

    StateBar.prototype.append = function() {
        ...
        // Add elements to the bodyDiv.
        this.bodyDiv.appendChild(document.createTextNode('Stage:'));
        ...
    };
})(node);
```

## Building the Module

You can create a custom build using the make.js script in the bin directory:

```shell
# Full build.
node bin/make.js build -a

# Select which widgets to include.
node bin/make.js build -w msgbar,visualstate -o mywidgets.js

# See output for advanced usage:
node bin/make.js -h
```
