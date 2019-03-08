- status: complete
- version: 5.x
- follows from: [Widgets](Widgets-v5)

## Loading Widgets

Widgets are created and managed with the object `node.widgets`.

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

```js
node.widgets.instances[0]; // VisualTimer.
node.widgets.instances[1]; // MoodGauge.
node.widgets.instances[2]; // CustomWidget.
```

A reference to the last appended widget is stored in under `lastAppended`:

```js
node.widgets.lastAppended; // CustomWidget.
```


To destroy a widget and removing it from the DOM, just invoke the
`destroy` method.

```js
node.widgets.instances[0].destroy();
```

## Widget options

  - `title`: as specified by the user or as found in the prototype
  - `footer`: as specified by the user or as found in the prototype
  - `context`: as specified by the user or as found in the prototype
  - `className`: as specified by the user or as found in the prototype
  - `id`: user-defined id,
  - `wid`: random unique widget id.
  - `hooks`: object containing event listeners.
  - `disabled`: boolean flag indicating the widget state, set to FALSE.
  - `highlighted`: boolean flag indicating whether the panelDiv is
       highlighted, set to FALSE.
  - `collapsible`: boolean flag, TRUE if the widget can be collapsed
       and a button to hide body is added to the header.
  - `collapsed`: boolan flag, TRUE if widget is collapsed (body hidden).
  - `closable`: boolean flag, TRUE if the widget can be closed (destroyed).
  
  TODO collapseTarget also in .js. TODO: check Widgets.destroy

## HTML Elements of a Widget

After a widget has been appended to the DOM, the following references
to the HTML elements of the interface are added as properties of the
widget:

- **panelDiv**: the outer div containing all other elements below.
- **headingDiv**: the div containing the title of the widget.
- **bodyDiv**: the div containing the main content of the widget.
- **footerDiv**: the div containing the footer of the widget (hidden
  by default).


## Next

- [Full reference of widget methods](Widget-Methods-v5)
