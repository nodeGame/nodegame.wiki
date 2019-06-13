 - status : complete
 - version : 5.x

## Illustration

<figure>
  <img src="http://nodegame.org/images/wiki/v5/feedback-widget.jpeg" alt="Illustration of the Feedback widget">
</figure>

## Introduction

Feedback is a widget that displays a standard textarea form with validation for
number of characters and words; optionally it adds a submit button. 

## Main Options

- **mainText**: The main text above the textarea.
- **hint**: A smaller text after the main text providing extra information.
- **maxChars**: The maximum number of characters allowed. Zero means no
  limit. Default: `0`
- **minChars**:  The minimum number of characters allowed. Zero means no
  limit. Default: `0`
- **maxWords**:  The maximum number of words allowed. Zero means no
  limit. Default: `0`
- **minWords**:  The maximum number of words allowed. Zero means no
  limit. Default: `0`
- **rows**: The number of initial rows of the textarea. Default: `3`
- **maxAttemptLength**: The maximum number of characters for stored failed
    attempts to submit a feedback (stored attempts can be longer than actual
    transmitted feedback). Zero means no limit. Default: `0`
- **showSubmit**: If TRUE, the submit button is shown.
- **showCharCount**: If TRUE, the character count is shown. Default: true
- **onsubmit**: Options passed to `getValues` when the submit button is pressed.
    Default: `{ feedbackOnly: true, say: true, updateUI: true }`

### Main Texts Options

- **autoHit**: The smaller sized label after the main text.
- **submit**: The text on the submit button (when displayed) before the feedback
  is sent.
- **sent**: The text on the submit button (when displayed) after the feedback is
  sent.
- **counter**: The text counting the characters or words left.
- **label**: The default main text label. 

## Main methods

No public methods to call.

## Listeners

None.

## Events

None.

## Usecase

```js
var root = W.getHeader() || document.body;
var feedback = node.widgets.append('Feedback', root, {
    maxWords: 200,
    showSubmit: false
});
```

## Links

- [List of Widgets](Widgets-API-v5)
