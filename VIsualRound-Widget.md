# VisualRound Widget
 - status : complete
 - version : '0.2.0'

## Introduction
VisualRound is a widget to display information about rounds and/or stage in the game in various ways.

## Options
- `stageOffset`:
Stage displayed is the actual stage minus stageOffset
- `flexibleMode`:
Set `true`, if number of rounds and/or stages can change dynamically
- `curStage`:
When (re)starting in `flexibleMode`, sets the current stage
- `curRound`:
 When (re)starting in `flexibleMode`, sets the current round
- `totStage`:
When (re)starting in `flexibleMode`, sets the total number of stages
- `totRound`:
 When (re)starting in `flexibleMode`, sets the total number of
rounds
- `oldStageId`:
When (re)starting in `flexibleMode`, sets the id of the current
stage
- `displayModeNames`:
Array of strings which determines the display style of the widget
If the array contains more than one display style name both styles will be displayed.

### Display Modes

The following strings are valid strings for the `displayModeNames` array:
- `COUNT_UP_STAGES`: Display only current stage number.
- `COUNT_UP_ROUNDS`: Display only current round number.
- `COUNT_UP_STAGES_TO_TOTAL`: Display current and total stage number.
- `COUNT_UP_ROUNDS_TO_TOTAL`: Display current and total round number.
- `COUNT_DOWN_STAGES`: Display number of stages left to play.
- `COUNT_DOWN_ROUNDS`: Display number of rounds left in this stage.


