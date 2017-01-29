 - status : incomplete
 - version : 3.x

## Illustration

<figure>
  <img src="http://nodegame.org/images/wiki/svo-gauge-widget.jpeg" alt="Illustration of the SVOGauge widget">
  <br>
  <figcaption>The SVOGauge measures the Social Value Orientation
  (S.V.O.).</figcaption>
</figure>

## Introduction

[Social Value Orientation (S.V.O.)](https://en.wikipedia.org/wiki/Social_value_orientations)

## Main Options



## Main methods
    

## Usecase

```js
// Creates and append a new SVOGauge widget.
var root = document.body;
var svo = node.widgets.append('SVOGauge', root, {
                title: false,
                mainText: false
            });

// Get current values.
svo.getValues();

```

## Links

- [ChoiceTableGroup](ChoiceTableGroup-Widget-v3)
- [List of Widgets](Widgets-API-v3)
