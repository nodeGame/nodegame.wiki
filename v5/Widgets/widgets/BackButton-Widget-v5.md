 - status : incomplete (configuration examples missing)
 - version : 5.x

## Illustration

<figure>
  <img src="http://nodegame.org/images/wiki/v5/back-button-widget.jpeg" alt="Illustration of the BackButton widget">
  <br>
  <figcaption>The BackButton is a customizable button to step back in the game.</figcaption>
</figure>

## Introduction

The BackButton is a customizable button that brings the game one step
back.

The button is automatically disabled for all steps in which the user
is not allowed to go back, such as the first one or at the beginning
of a new stage if setting `acrossStages` is false.

_Important!_ The button should be used only in single-player
experiments, in which the logic is not "leading the game," but simply
waits for the players moves. TODO: add examples.

## Main Options

- **button**: A reference to an existing HTML button, or undefined to
  create a new one.
- **id**: The id of the button, or undefined to equal to 'backbutton'.
- **className**: The name of class for the button, or an array of class
  names, or undefined for the bootstrap classes 'btn btn-lg btn-primary'.
- **text**: The text to display on the button, or undefined for 'I am
  done'.
- **acrossStages**: If TRUE, the back button may go back to a previous
  stage. Default: FALSE.
- **acrossRounds**: If TRUE, the back button may go back to a previous
  round. Default: TRUE.

## Step properties

Whenever a new step is played the `backbutton` property of the new
step is evaluated. If FALSE, the button is disabled. If it is an
object it may contains the following properties:

- **text**: sets the text on the button.
- **enableOnPlaying**: if FALSE a previously disabled button won't be re-enabled
  with a new step. Default: TRUE.
  
If the property is of type string, it is considered the text of the button.

## Usecase

```js
// Creates a new BackButton widget and and appends it inside the header.
var header = W.getHeader();
var backButton = node.widgets.append('BackButton', header);

```

## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/BackButton.js)
- [List of Widgets](Widgets-v5)
