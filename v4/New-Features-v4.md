- status: complete
- version: 4.x

## Top 10 New features in nodeGame 4.x 

1. **Home Page**: all available games are displayed in a grid of responsive
cards in the home page. Customize display of games specifying a `card` property
in the package.json file inside the game folder. [TODO link to card]

2. **Overhauled User Interface**: New game interface occupying with header
occupying less space. [TODO add image?]

3. **InfoPanel**: customizable drop-down panel to easily display and hide
information under the header. [TODO add link, created page]

3. **New Widgets**: [TODO add link, created page]

  - `EndScreen`: widget displays information such earnings, exit code, feedback and email forms.
  - `Feedback`: widget (compatible as Choice-Like widget).
  - `EmailForm`: widget (compatible as Choice-Like widget).

4. **New Widget features**:  [TODO ADD LINK]

  - `#Widget.addFrame()` and `#Widget.removeFrame()` display/remove the border and    
    margins around the bodyDiv element of the widget. This way it is easier to
    compose nested widgets. `frame` can be passed as an option to the 
    `#node.widgets.append()` method and if FALSE it behaves like
    `#Widget.removeFrame()`.
  - All texts and sounds used by widgets can be easily modified via `#Widget.setTexts() `#Widget.setSounds()` 
  - New WaitingRoom widget options:
      - `PAGE_TITLE` sets page title,
      - `ALLOW_PLAY_WITH_BOTS` adds a button to the waiting room to fill empty slots with bot players and start the game
      - `TEXTS.blinkTitle` and `SOUNDS.dispatch` sound can be disabled passing `false`.


5. **Wait Screen Countdown**: a countdown is displayed in the gray wait screen after a player is done with current step. This way, he or she knows exactly what is the maximum waiting time.

6. **Compute User Bonus**: `#GameRoom.computeBonus()` can be used to create save a bonus file and send bonus to each player. It integrates with widget `EndScreen` for easy visualization for end of game parameters.  [TODO ADD LINK]

7. **Data Directory**: Data directory parameters can be configured in file
`channel.settings.js`: `roomOwnDataDir`, `roomCounter`, `roomCounterChars`. [TODO ADD LINK]

8. **Treatment Settings in Views**: Views receive the correct settings object depending on treatment

9. **noAuth Token**: noToken auth

10. **New Matcher features**: canMatchSameRole, fixedRoles




- Other improvements...

- `LanguageSelector` sets Window URI prefix and notify server of language selections, according to options.

  frame option can be a function
- Updated Connect Bots method
  reconnect beDone
- Uniform Logging
- Updated Monitor Interface: Kick Player

## Next Topics

Next: [Migrating to v.4](Migrating-To-v4)
