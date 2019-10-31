 - status : complete
 - version : 5.x _DEV_


## Introduction

The ContentBox is a simple container for text

## Main Options

- **mainText**: a text to be displayed above the content.

- **content**: some content to be displayed (support HTML tags).

## Main methods

None.

## Return Value

None.

## Usecase

```js
// A widget step introducing a new stage.

    stager.extendStep('donesurvey', {
        name: 'The real task begins',
        widget: {
            name: 'ContentBox',
            options: {
                mainText: 'You have now finished Part 1.',
                className: 'centered'
            }
        }
    });
```

## Links

- [List of Widgets](Widgets-v5)
