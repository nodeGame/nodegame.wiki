 - status : complete
 - version : 6.x

## Illustration

![Illustration of the EmailForm widget](v6/assets/widgets/email-widget.jpeg)

## Introduction

EmailForm is a widget that displays standard text input for email with
validation.

## Main Options

- **onsubmit**: Options passed to `getValues` when the submit button is pressed. Default:
```
{ 
    emailOnly: true, 
    say: true, 
    updateUI: true 
}
```

### Main Texts Options

- **label**: 'Enter your email:'
- **errString**: 'Not a valid email address, please correct it and submit it again.',
- **sent**: 'Sent!' (_dev_ version)

## Main methods

No public methods to call.

## Listeners

None.

## Events

None.


## Usecase

```js
// Creates and append a new DoneButton widget.
var root = document.body;
var emailForm = node.widgets.append('EmailForm', root);

```

## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/EmailForm.js)
- [List of Widgets](Widgets-API-v6)
