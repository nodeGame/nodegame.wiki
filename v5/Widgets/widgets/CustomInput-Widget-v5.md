 - status : complete
 - version : 5.x

## Illustration
<figure>
  <img src="http://nodegame.org/images/wiki/v5/custominput-date-widget.jpeg" alt="Illustration of the CustomInput type 'date' widget">
  <br>
    <img src="http://nodegame.org/images/wiki/v5/custominput-zip-widget.jpeg" alt="Illustration of the CustomInput type 'us_city_state_zip' widget">
  <br>
    <img src="http://nodegame.org/images/wiki/v5/custominput-list-widget.jpeg" alt="Illustration of the CustomInput type 'list' widget">
  <br>
  <figcaption>The CustomInput widget displays, formats and validate different types of open-ended inputs.</figcaption>
</figure>

## Introduction

ChoiceTable creates a configurable table where each cell is a
selectable choice.

## Main Options

- **type**: the type of input. Available: 'number', 'int', 'float', 'text',
    'date', 'list', 'us_city_state_zip'.

- **validation**: a validation function in place of the default ones. The
    function takes as input parameter the current value of the input, and must
    return an object of the type:
    ```javascript
    {
       value: value,       
       err: 'An error string, if value does not validate.'
    }
    ```

- **validationSpeed**: how quickly the current value of the input form is
    validated after a keystroke.

- **postprocess**: a postprocess function transforming the output of the
    validated form before returning it. The function takes as input parameters
    the output of the validation function, and boolean flag which is TRUE, if the
    outoput is valid.

- **preprocess**: a preprocess function transforming the current value of the
    form before it is validated. The function takes as input the HTML input form.

- **requiredChoice**: TRUE, if input is required.

- **mainText**: a text to be displayed above the table.

- **hint**: a smaller text to be displayed after the main text.

- **placeholder**: a placeholder text instead of the default one. 

- **width**: a shortcut to set the width of the HTML input form, applied as a
    CSS style property.

## Main methods

- **setError(err)**: Sets an error message and highlights the widget


## getValues Return Value

The return value is an object containing the following properties:

- **id**: The id of the widget.

- **timeBegin**: the time passed in milliseconds from the beginning of the step
    until first character was typed in the form
    
- **timeEnd**: the time passed in milliseconds from the beginning of the step
    until last character was typed in the form

- **value**: the validated and postprocessed value of the input

- **isCorrect**: TRUE, if there are no errors

## Usecase

```js
var root = W.getElementById('root');

var ageForm = node.widgets.append('CustomInput', root, {
    id: 'age',
    mainText: 'What is your age group?',
    type: 'int',
    min: 0,
    max: 120,
    requiredChoice: true
});


// After user made his or her selection, get current values.
ageForm.getValues();
// Object {
//     id: "age"      
//     isCorrect: true,
//     value: 50,
//     timeBegin: 2555,
//     timeEnd: 2957
// };
```

## Links

- [List of Widgets](Widgets-v5)
