 - status : complete
 - version : 5.x _DEV_

## Illustration

<figure>
  <img src="http://nodegame.org/images/wiki/v5/risk-gauge.png" alt="Illustration of the SVOGauge widget">
  <br>
  <figcaption>Measurament of risk preferences with the Holt and Laury
  method (only first 3 choices displayed).</figcaption>
</figure>

## Introduction

The RiskGauge measures 
[risk preferences](https://en.wikipedia.org/wiki/Risk_aversion). The
default measurement (gauge) is the _"Holt and Laury' elicitation method,"_ as found in <a
href="https://www.aeaweb.org/articles?id=10.1257/000282802762024700"
target="_blank">Holt and Laury (2005)</a>.

## Main Options

As in [ChoiceTableGroup](ChoiceTableGroup-Widget-v5). However, options
`title` and `items` cannot be changed. Optionally:

- **sliders**: is an array of arrays, where each nested element
    specifies the values to split between self and other for each
    choice.

## Main methods
    
As in [ChoiceTableGroup](ChoiceTableGroup-Widget-v5).


## Return Value

The return value is an object containing an entry for each choice (see
Usecase section). If a selection for one or more choice is missing,
then the return object contains the property `missValues` equal to
TRUE.

## Usecase

```js
// Creates and append a new SVOGauge widget.
var root = document.body;
var risk = node.widgets.append('RiskGauge', root);

// After userGet current values.
risk.getValues();
// {
//   "id": "holt_laury",
//   "order": [
//     0,
//     1,
//     2,
//     3,
//     4,
//     5,
//     6,
//     7,
//     8,
//     9
//   ],
//   "items": {
//     "hl_1": {
//       "id": "hl_1",
//       "choice": "1",
//       "time": 2740,
//       "nClicks": 1,
//       "value": "1/10 chance to win $3.85<span class=\"sep\">and</span>9/10 chance to win $0.10",
//       "group": "holt_laury",
//       "groupOrder": 1,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_2": {
//       "id": "hl_2",
//       "choice": "0",
//       "time": 3683,
//       "nClicks": 1,
//       "value": "2/10 chance to win $2.00<span class=\"sep\">and</span>8/10 chance to win $1.60",
//       "group": "holt_laury",
//       "groupOrder": 2,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_3": {
//       "id": "hl_3",
//       "choice": "0",
//       "time": 4057,
//       "nClicks": 1,
//       "value": "3/10 chance to win $2.00<span class=\"sep\">and</span>7/10 chance to win $1.60",
//       "group": "holt_laury",
//       "groupOrder": 3,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_4": {
//       "id": "hl_4",
//       "choice": "0",
//       "time": 4657,
//       "nClicks": 1,
//       "value": "4/10 chance to win $2.00<span class=\"sep\">and</span>6/10 chance to win $1.60",
//       "group": "holt_laury",
//       "groupOrder": 4,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_5": {
//       "id": "hl_5",
//       "choice": "1",
//       "time": 5605,
//       "nClicks": 1,
//       "value": "5/10 chance to win $3.85<span class=\"sep\">and</span>5/10 chance to win $0.10",
//       "group": "holt_laury",
//       "groupOrder": 5,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_6": {
//       "id": "hl_6",
//       "choice": "1",
//       "time": 5929,
//       "nClicks": 1,
//       "value": "6/10 chance to win $3.85<span class=\"sep\">and</span>4/10 chance to win $0.10",
//       "group": "holt_laury",
//       "groupOrder": 6,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_7": {
//       "id": "hl_7",
//       "choice": "0",
//       "time": 6666,
//       "nClicks": 1,
//       "value": "7/10 chance to win $2.00<span class=\"sep\">and</span>3/10 chance to win $1.60",
//       "group": "holt_laury",
//       "groupOrder": 7,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_8": {
//       "id": "hl_8",
//       "choice": "1",
//       "time": 7002,
//       "nClicks": 1,
//       "value": "8/10 chance to win $3.85<span class=\"sep\">and</span>2/10 chance to win $0.10",
//       "group": "holt_laury",
//       "groupOrder": 8,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_9": {
//       "id": "hl_9",
//       "choice": "0",
//       "time": 7897,
//       "nClicks": 1,
//       "value": "9/10 chance to win $2.00<span class=\"sep\">and</span>1/10 chance to win $1.60",
//       "group": "holt_laury",
//       "groupOrder": 9,
//       "isCorrect": true,
//       "attempts": []
//     },
//     "hl_10": {
//       "id": "hl_10",
//       "choice": "1",
//       "time": 8571,
//       "nClicks": 1,
//       "value": "10/10 chance to win $3.85<span class=\"sep\">and</span>0/10 chance to win $0.10",
//       "group": "holt_laury",
//       "groupOrder": 10,
//       "isCorrect": true,
//       "attempts": []
//     }
//   },
//   "isCorrect": true
// }
```

## Links

- [CustomInput](CustomInput-Widget-v5]
- [List of Widgets](Widgets-v5)
