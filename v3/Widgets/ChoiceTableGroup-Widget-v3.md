 - status : complete
 - version : 3.x

## Illustration

<figure> <img
  src="http://nodegame.org/images/wiki/choice-table-group-widget.jpeg"
  alt="Illustration of the ChoiceTableGroup widget"> <br>
  <figcaption>The ChoiceTableGroup widget groups together and manages
  sets of <a
  href="https://github.com/nodeGame/nodegame/wiki/ChoiceTable-Widget-v3">ChoiceTable</a>
  widgets.</figcaption> </figure>

## Introduction

ChoiceTableGroup creates a configurable table where each row (or
column) is composed of selectable cells of a
[ChoiceTable](ChoiceTable-Widget-v3) widget.

## Main Options

The most important option is called `items`:

- **items**: an array of containing the ids of each choice table, or an
array of configuration objects for a choice table.

The remaining options are the same as for
[ChoiceTable](ChoiceTable-Widget-v3), and are inherited by each choice
table, if not overwritten inside the `items` object.

Important! The options can be different across choice tables, but some
must be the same for all:

- the `orientation` must be the same (vertical or horizontal).
- the number of available `choices`.


## Main methods
    
The main methods are the same as for
[ChoiceTable](ChoiceTable-Widget-v3), and apply to the cells of each
choice table individually.

## Usecase

```js
// Create a choice table group where all items have same settings.
var commonOptions = {
    mainText: 'Score the item above on a scale from 0 to 10',
    items: [
            'Overall Quality',
            'Design',
            'Creativity',
            'Abstractness'
        ],
    choices: [ 1, 2, 3, 4, 5, 6, 7 ]
    shuffleItems: true, 
    requiredChoice: true,
    left: 'Lowest',
    right: 'Highest'
};           
var root = document.body;
var scoreTable = node.widgets.append('ChoiceTableGroup', root, commonOptions);


// Create a choice table with customized settings.
var i, len, items;
i = -1, len = commonOptions.items.length;
items = new Array(len);
for ( ; ++i < len ; ) {
    items[i] = {
        id: commonOptions.items[i],
        choices: commonOptions.choices,
        left: commonOptions.items[i]
    };
    if (i == 2 || i == 4) {
        item.left = '<span class="class-name">' + item.left + '</span';
    }
}
commonOptions.items = items;
var scoreTable2 = node.widgets.append('ChoiceTableGroup', root, commonOptions);

```

## Links

- [ChoiceTable](ChoiceTable-Widget-v3)
- [MoodGauge](MoodGauge-Widget-v3)
- [SVOGauge](SVOGauge-Widget-v3)
- [List of Widgets](Widgets-API-v3)
