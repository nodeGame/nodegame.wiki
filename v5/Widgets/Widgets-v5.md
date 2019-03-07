- status: incomplete (missing some of the widget description pages)
- version: 5.x

Widgets are reusable user interface components that can be loaded
dynamically in a nodeGame game. They serve multiple purposes. For
example, they can display the values of internal timer objects, the
number of remaining rounds in a stage, the amount of monetary rewards
gained by a player so far, etc. They can also offer a chat window to
communicate between experimenter and participants, or simply display
debugging information during the development and testing of the
experiment.

## List of Available Widgets

### Game Utilities

- [Visual Timer](VisualTimer-Widget-v5): displays a countdown-timer.
- [Visual Round](VisualRound-Widget-v5): displays a the count of rounds,
    stages, and steps.
- [Done Button](DoneButton-Widget-v5): displays a configurable button
    that calls `node.done`.
- [Back Button](BackButton-Widget-v5): displays a configurable button
    to step back in the game.
- [Money Talks](MoneyTalks-Widget-v5): displays a box with monetary earnings.
- [Language Selector](LanguageSelector-Widget-v5): builds a language
    selector form.
- [Visual Stage](VisualStage-Widget-v5): displays current, previous and
    next stage of the game.
- [End Screen](EndScreen-Widget-v5): displays end of game information.
- [Email Form](EmailForm-Widget-v5): input form for email with validation.
- [Feedback](Feedback-Widget-v5): textarea form with character counting and
    other features.

### Survey

- [Choice Table](ChoiceTable-Widget-v5): creates a configurable table
    that reacts to user's clicks.
- [Choice Table Group](ChoiceTableGroup-Widget-v5): groups together and
    manage multiple choice tables.
- [Choice Manager](ChoiceManager-Widget-v5): groups together and
    manage multiple choice-type widgets.

### Measuraments

- [Mood Gauge](MoodGauge-Widget-v5): displays an interface to measure
    mood.
- [SVO Gauge](SVOGauge-Widget-v5): displays an interface to measure
    Social Value Orientation (S.V.O.).
- [Chat](Chat-Widget-v5): builds a chat interface with different
    communication options.

### General utilities

- [Box Selector](BoxSelector-Widget-v5): builds a button that, if clicked,
    displays different options to chose from.

### Debug

- [Debug Info](DebugInfo-Widget-v5): displays information about the
    state of the node instance.
- [Debug Wall](BoxSelector-Widget-v5): displays all incoming and outgoing
    messages and nodegame logs in a configurable div
  
### Available Widgets, but description still missing
  
- [Chernoff Faces](ChernoffFaces-Widget-v5): builds a interface to create
  configurable Chernoff faces.
- [D3](D3-Widget-v5): creates charts with the
  [D3 library](http://d3js.org/). Experimental!
 

## Next

- [Learn how to use the widgets](Using-Widgets-v5)
