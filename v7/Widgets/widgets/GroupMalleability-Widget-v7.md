 - status : complete
 - version : 7.x

## Illustration

![Illustration of the GroupMalleability widget](v7/assets/widgets/GroupMalleability.png)

## Introduction

The GroupMalleability is a set of questions aimed at measuring beliefs about groups' construct within the context of perceptions of group malleability.

### References

- <a
href="https://www.science.org/doi/10.1126/science.1202925" target="_blank">Halpering et al. (2011).</a> "Promoting the Middle East Peace Process by Changing Beliefs About Group Malleability". Science, Vol. 333, Issue 6050 pp. 1767-1769


## Main Options

All options ava

- **choices**: An array of numeric choices. Default (1,2,3,4,5,6,7).
- **header**: The header to be passed to the Choice Table.

## Usecase

```js

// Option 1: Manual append in page.

// Appends a new GroupMalleability widget to an element with ID "root" (must exist);
// A reference is returned and stored in variable gm.
var gm = node.widgets.append('GroupMalleability', 'root');

// Get current values.
sdo.getValues();


// Option 2: Widget Step.

stager.extendStep('gm', {
    widget: 'GroupMalleability'
});

```

## Links

- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/GroupMalleability.js)
- [List of Widgets](Widgets-List-v7)
