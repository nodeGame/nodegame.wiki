 - status : complete
 - version : 7.x

## Illustration

<!-- ![Illustration of the GroupMalleability widget](v7/assets/widgets/sdo-widget.jpeg) -->
Todo.

## Introduction

The GroupMalleability is a set of questions aimed at measuring the preference of a person for groups and hierarchies.

TODO.

### References

- <a
href="https://pubmed.ncbi.nlm.nih.gov/26479362/" target="_blank">Ho et al. (2015).</a> "The nature of social dominance orientation:
Theorizing and measuring preferences for intergroup inequality
using the new GroupMalleability₇ scale".
Journal of Personality and Social Psychology. 109 (6): 1003–1028.

- <a
href="https://www.semanticscholar.org/paper/Social-Dominance%3A-An-Intergroup-Theory-of-Social-Sidanius-Pratto/a6580c11678bc2a2cfe711348eb9c0edfe484fc0" target="_blank">Sidanius and Pratto (1999)<a/>. Social Dominance: An Intergroup
Theory of Social Hierarchy and Oppression.
Cambridge: Cambridge University Press.

## Main Options

- **scale**: The type of questions to ask. Values: 'GroupMalleability7', 'GroupMalleability16', 'GroupMalleability7s' (default).
- **choices** An array of numeric choices. Default (1,2,3,4,5,6,7).

## Usecase

```js
// Creates a new GroupMalleability widget and and appends it inside the header.
var header = W.getHeader();
var sdo = node.widgets.append('GroupMalleability', header, { scale: 'GroupMalleability16' });

```

## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/GroupMalleability.js)
- [List of Widgets](Widgets-v7)
