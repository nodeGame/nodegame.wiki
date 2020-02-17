 - status : experimental
 - version : DEV

## Illustration

To do.

## Introduction

The Slider widget creates a customizable slider. _The code is still experimental and may options may change in the future._

## Main Options

- **mainText**: a text to be displayed above the slider.
- **hint**: an extra informative text, after the main text.
- **type**: the type of slider: "flat", "volume" (default).
- **initialValue**: the initial position of the slider, or "random" for a random position. Default: 50.
- **displayValue**: if TRUE, the current numeric value of the slider is displayed. Default: TRUE.
- **required**: if TRUE, it is marked as a required choice.
- **onmove**: a callback function executed at every move. See usecase for details.


### Additional Options

- **className**: the className of the widget (string or array), or
  false to have none.


## Return Value

```js
{
    value: 69,
    initialValue: 10,
    isCorrect: true, // if correctValue is set value must match it    
    totalMove: 245 // the amount of moves in absolute value,
}
```
## Usecase

```js
var root = document.body;
var slider = node.widgets.append('Slider', root, {
    id: 'myslider',
    initialValue: 25,
    correctValue 89,
    displayValue: false,
    mainText: 'Move the slider to position 89',
    hint: 'Be precise!',
    required: true,
    onmove: function(value, diff) {
        console.log('Slider moved to ' + value + ' from ' + (value - diff));
    }
});
```

## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/Slider.js)
- [List of Widgets](Widgets-v5)
