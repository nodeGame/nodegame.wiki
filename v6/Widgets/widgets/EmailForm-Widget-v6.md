 - status : complete
 - version : 6.x

## Illustration

![Illustration of the EmailForm widget](v6/assets/widgets/email-widget.jpeg)

## Introduction

EmailForm is a widget that displays standard text input for email with
validation.

## Main Options

- **email**: An initial email set in the form.
- **showSubmitBtn**: If TRUE, a submit button is added below the form. Default: TRUE. (_dev_ version)
- **onsubmit**: Options passed to `getValues` when the submit button is pressed. Default:
```
{ 
    emailOnly: true, 
    send: true, 
    updateUI: true 
}
```
- **setMsg**: If TRUE, a SET message (automatically stored in the memory database of the logic) is sent. Default: a SAY message (requires a custom event listener on the recipient).

### Main Texts Options

- **label**: 'Enter your email:'
- **errString**: 'Not a valid email address, please correct it and submit it again.',
- **sent**: 'Sent!' (_dev_ version)

## Main methods

**getValues(options)**: Returns the value held by the form. Configuration options:

- **emailOnly**:   If TRUE, returns just the email (default: FALSE),
- **verify**:      If TRUE, check if the email is valid (default: TRUE),
- **reset**:       If TRUTHY and the email is valid, then it resets
         the email value before returning (default: FALSE),
- **markAttempt**: If TRUE, getting the value counts as an attempt
         (default: TRUE),
- **updateUI**:    If TRUE, the UI (form, input, button) is updated.
                    Default: FALSE.
- **highlight**:   If TRUE, if email is not the valid, widget is
                    is highlighted. Default: (updateUI || FALSE).
- **send**:        If TRUE, and the email is valid, then it sends
                    a data or set msg. Default: FALSE.
- **sendAnyway**:  If TRUE, it sends a data or set msg regardless of
                    the validity of the email. Default: FALSE.
- **say**:         same as send, but deprecated.
- **sayAnyway**:   same as sendAnyway, but deprecated


## Listeners

None.

## Events

None.


## Usecase

```js
// Creates and append a new DoneButton widget.
var root = document.body;
var emailForm = node.widgets.append('EmailForm', root);

emailForm.getValues({ emailOnly: true }); 
// Returns:
// { value: some.email@email.com }

emailForm.getValues(); 
// Returns:
// { 
//     values: some.email@email.com,
//     time:   123144354324,
//     attempts: [ 'not-an-email.com', 'again-not-an-email' ]
// }
```


## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/EmailForm.js)
- [List of Widgets](Widgets-API-v6)
