 - status : complete
 - version : 5.x

## Illustration
<figure>
  <img src="http://nodegame.org/images/wiki/v5/BoxSelector.png" alt="Illustration of the
  BoxSelector widget.">

  <br>
  <figcaption>Appearance of the BoxSelector widget.</figcaption>
</figure>

## Introduction

Displays a configurable button that if clicked opens a menu with a list of
options to select from.

## Main Options


  - `onclick`: A function that reacts to click on specific items
  - `getDescr`: A callback that takes an item and return a description to be
      displayed in the list of items.
  - `getId`: A callback that takes an item and return a unique id to be inserted
      in the list of items

## Main Method

 - `addItem(item)`: Adds an item to the list and renders it into the DOM.
 - `removeItem(id)`: Removes an item with given id from the list and the DOM;
   returns the removed item or FALSE, if not found.
 
## Usecase

```js
// Creates and appends a new BoxSelector widget.
var root = document.body;
var chat = node.widgets.append('BoxSelector', root);

```

## Links

- [List of Widgets](Widgets-v5)
