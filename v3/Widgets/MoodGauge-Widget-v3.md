 - status : incomplete
 - version : 3.x

## Illustration

<figure>
  <img src="http://nodegame.org/images/wiki/mood-gauge-widget.jpeg" alt="Illustration of the MoodGauge widget">
  <br>
  <figcaption>The MoodGauge measures the mood of a participant.</figcaption>
</figure>

## Introduction

The MoodGauge measures the mood of a participant. The default
measurement (gauge) is the International Positive And Negative
Affection Schedule (Short Form), as found in <a
href="http://journals.sagepub.com/doi/abs/10.1177/0022022106297301"
target="_blank">Thompson (2007)</a>.

## Main Options



## Main methods
    
## Return Value



## Usecase

```js
// Create and append MoodGauge.
var root = document.body;
var mood = node.widgets.get('MoodGauge', root, { title: false });

// After user made his or her selection, get current values.
mood.getValues();
// Object {
//     id: "mood"
//     items: {
//         Active: {
//             id: "Active",
//             group: mood",
//             groupOrder: 10,
//             attempts: Array[0],
//             choice: "3",
//             isCorrect: true,
//             nClicks: 1,
//             time: 9510
//         },
//         Afraid: Object
//         Alert: Object
//         Ashamed: Object
//         Attentive: Object
//         Determined: Object
//         Hostile: Object
//         Inspired: Object
//         Nervous: Object
//         Upset: Object
//    },
//    missValues: true,
//    order: [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 ]
// };

```

## Links

- [ChoiceTableGroup](ChoiceTableGroup-Widget-v3)
- [List of Widgets](Widgets-API-v3)
