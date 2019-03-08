- status: complete
- version: 5.x
- follows from: [Widgets](Widgets-v5)

Common operations are listed below.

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

## Default methods

All widgets implement a set of standard methods:

### Get and set values

- **getValues**: gets/sets the current selection of the widget (when available).
- **setValues**: gets/sets the current selection of the widget (when available).
- **reset**: resets the internal state of the widget and its appereance.

### Alter Appearance

- **highlight**: highlights the widget in some way, usually indicating an error;
  emits `highlighted`.
- **unhighlight**: undoes the call to highlight; emits `unhighlighted`.
- **hide**: makes the widget completely invisible; emits `hidden`.
- **show**: makes the widget visible; emits `shown`.
- **toggle**: shows the widget if hidden, and vice versa.
- **disable**: the widget stays visible, but user cannot interact with it; emits
  `disabled`.
- **enable**: undoes a previous call to disable; emits `enabled`.
- **collapse**: Collapses the widget (hides the body and footer); emits
  `collapsed`.
- **uncollapse**: Collapses the widget (hides the body and footer); emits
  `uncollapsed`.
- **addFrame**: Adds a border and margins around the bodyDiv element.
- **removeFrame**: Removes a border and margins around the bodyDiv element.

### Query state

- **isHighlighted**: Returns TRUE if widget is currently highlighted.
- **isDocked**: Returns TRUE if widget is currently docked.
- **isCollapsed**: Returns TRUE if widget is currently collapsed.
- **isDisabled**: Returns TRUE if widget is currently disabled.
- **isHidden**: Returns TRUE if widget is currently hidden.
- **isAppended**: Returns TRUE if widget has been appended.
  
### Title, footer, context
  
- **setTitle**: writes content to the HTML title of the widget.
- **setFooter**: writes content to the HTML footer of the widget.
- **setContext**: sets the Bootstrap context class, i.e. 'primary', 'info',
  'success', 'warning', or 'danger.'

### Destroy

- **destroy**: removes any listener defined by the widget, removes HTML created
  by the widget from the DOM, and removes its reference from
  `node.widgets.instances` and `node.widgets.lastAppended`; emits `destroyed`.


### Texts and sounds

- **getText**: Returns the requested text.
- **getTexts**: Returns an object with selected texts.
- **getAllTexts**: Returns an object with all current texts.
- **setText**: Checks and assigns the value of a text to display.
- **setTexts**: Assigns multiple texts at the same time.

- **getSound**: Returns the requested sound path.
- **getSounds**: Returns an object with selected sounds (paths).
- **getAllSounds**: Returns an object with all current sounds.
- **setSound**: Checks and assigns the value of a sound to play.
- **setSounds**: Assigns multiple sounds at the same time.

### Emitting and catching events

- **on**: Registers an event listener for the widget.
- **off**: Removes and event listener for the widget.
- **emit**: Emits an event within the widget (only previously defined events can
  be emitted).



## Next

- [Make a widget-step](Widget-Steps-v5)
