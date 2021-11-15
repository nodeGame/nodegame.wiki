 - status : complete
 - version : 7.x

## Illustration

![Illustration of the SDO widget](v7/assets/widgets/SDO.png)


## Introduction

The SDO (Social Dominance Orientation) is a set of questions aimed at measuring the preference of a person for groups and hierarchies.

### References

- <a
href="https://pubmed.ncbi.nlm.nih.gov/26479362/" target="_blank">Ho et al. (2015).</a> "The nature of social dominance orientation:
Theorizing and measuring preferences for intergroup inequality
using the new SDO₇ scale".
Journal of Personality and Social Psychology. 109 (6): 1003–1028.

- <a
href="https://www.semanticscholar.org/paper/Social-Dominance%3A-An-Intergroup-Theory-of-Social-Sidanius-Pratto/a6580c11678bc2a2cfe711348eb9c0edfe484fc0" target="_blank">Sidanius and Pratto (1999)<a/>. Social Dominance: An Intergroup
Theory of Social Hierarchy and Oppression.
Cambridge: Cambridge University Press.

## Main Options

- **scale**: The type of questions to ask. Values: 'SDO7', 'SDO16', 'SDO7s' (default).
- **choices** An array of numeric choices. Default (1,2,3,4,5,6,7).

## Usecase

```js

// Option 1: Manual append in page.

// Append a new SDO widget to an element ID "root" (must exist).
// The optional scale 'SDA16' is selected.
// A reference is returned and stored in variable sdo.
var sdo = node.widgets.append('SDO', 'root', { scale: 'SDO16' });

// Get current values.
sdo.getValues();

// Option 2: Widget Step.

// The optional scale 'SDA16' is selected.

stager.extendStep('gm', {
    widget: 'SDO',
    options: {
        scale: 'SDO16'
    }
});

```

## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/SDO.js)
- [List of Widgets](Widgets-List-v7)
