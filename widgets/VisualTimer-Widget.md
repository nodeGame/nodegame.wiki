# VisualTimer Widget
 - status : complete
 - version : '0.5.0'

## Introduction
VisualTimer is a [widget](widgets-api) which displays a countdown (less than one hour). The timer can trigger events.


## Construction
VisualRound provides a constructor which accepts an options object.

### Options
The options object can have the following attributes:
- any options that can be passed to a [GameTimer](gametimer-api)
- `waitBoxOptions`: an option object to be passed to `TimerBox`
- `mainBoxOptions`: an option object to be passed to `TimerBox`

## TimerBox
`TimerBox` represents a box wherein to display the timer

### Options
The options object can have the following attributes:
- `hideTitle`: Flag which indicates whether to hide the title by default.
- `hideBody`: Flag which indicates whether to hide the body by default.
- `hideBox`: Flag which indicates whether to hide the title by default.
- `title`: Title of the `TimerBox`.
- `classNameTitle`: Class name of the title div.
- `classNameBody`: Class name of the body div.
- `timeLeft`: Time left initially.