- status: complete
- version: 7.x

## Main New features in nodeGame 7.x

1. **Conditional game sequences**: game sequence is decided by the game room, allowing different sequences in different treatments. For example:

    ```js
    // Skip
    stager.step('control');
    if (treatmentName === 'XYZ') stager.step('treatment');
    stager.step('survey');
    ```

1. **Authorization mode "external"**: for ids provided by a [third party](Authorization-Rules-v7) upon connection.

1. **Waiting room features**: new treatment mode [treatment_latin_square](Waiting-Room-v7) and new option "EXTERNAL_DISPATCH" to dispatch participants to a third-party server.

1. **Improved memory database**: new [database](Memory-Database-Save-Data-v7) method to save data and operations automatically: `stream`, `journal`. Support for loading and exporting entire directories and for the NDJSON format.

1. **Updated design for survey widgets**: rounded corners and more space around choices and questions, while keeping the elegant black-and-white style.

1. **Widgets improvements**: several improvements and three new widgets: [Consent](Consent-Widget-v7), [SDO (Social Dominance Orientation)](SDO-Widget-v7), and [GroupMalleability](GroupMalleability-Widget-v7).

1. **Server improvements**: several fixes and improvements, among which:
    - GameRoom [API](Server-API-v7) `computeBonus` offers new options, including a "Prolific" export.
    - Improved logging output.


1. **New stager methods**: to split [step definitions](Stager-API-v7) across different files and share variables with them: `require`, `share`.

1. **Overhauled monitor interface**: improved design and new "Export" features: export logs, and free selection with tree-view of data from game room.

1. **Miscellaneous:**
    - Partial support for Bootstrap 5.


## Contributors

- Stefano Balietti <ste@nodegame.org>

Special thanks to Arjen Stolk, John Jensenius III, Don Morrison, and TVGG for bug reporting and features discussion.

## Next Topics

Next: [Migrating to v7](Migrating-To-v7)
