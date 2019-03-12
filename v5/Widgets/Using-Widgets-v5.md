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
`destroy` method on the widget itself.

```js
node.widgets.lastAppended.destroy();

// To destroy all widgets:
node.widgets.destroyAll();
```

## Widget Anatomy

After a widget has been appended, the following HTML div elements are created as
part of the widget interface:

- **panelDiv**: the outer div containing all other elements below.
   - **headingDiv**: the div containing the title of the widget.
   - **bodyDiv**: the div containing the main content of the widget.
   - **footerDiv**: the div containing the footer of the widget (hidden
       by default).

## Widget options

When creating a new widget instance via `get` or `append`, e.g.:

```js
node.widgets.get('VisualTimer', options);
node.widgets.append('VisualTimer', root, options);
```

the following options are available to control:

**Core elements**

  - `title`: sets the title in the header of the widget. If FALSE, the header is
    removed. Default: the widget's title.
  
  - `footer`: sets the content in the footer of the widget. If FALSE, the footer is
    removed. Default: FALSE.
    
  - `context`: sets the Bootstrap framework context for the widget (e.g.,
    'primary', 'danger', etc.').
 
  - `className`: adds a className to the widget's panelDiv element.

**Initial state**

  - `disabled`: if TRUE, the widget will start in a disabled state. Default:
    FALSE.
  
  - `highlighted`: if TRUE, the widget will start in a highlighted
    state. Default: FALSE.

  - `collapsed`: if TRUE, the widget will start in a collapsed state. Default:
    FALSE.

  - `hidden`: if TRUE, the widget will start in a collapsed state. Default:
    FALSE.

**Buttons in the header**

  - `closable`: if TRUE a button is added in th header to close (destroy) the
    widget.

  - `collapsible`: if TRUE a button is added in th header to collapse/uncollapse
    the widget.
       
  
  - `collapseTarget`: if specified, when collapsed, a widget is moved inside
    this element. Note: a shared collapseTarget element for all widgets can be
    specified via the global widgets setup.


**Other**

  - `docked`: if TRUE, the widget will be docked at the bottom of the page

  -`storeRef:` if FALSE, the widget is - not added to `node.widgets.instances`
    and `node.widgets.lastAppended`. Default: TRUE. Note: cannot be FALSE if
    `docked is TRUE.

  - `id`: user-defined id (added as `.id`).


Additionally, each widget is assigned a random unique id stored under the
(`.wid` property)

  - `wid`: random unique widget id.

## Next

- [Full reference of widget methods](Widget-Methods-v5)
