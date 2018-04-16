- status: complete
- version: 4.x

## Top New features in nodeGame 4.x 

1. **Home Page**: all available games are displayed in a grid of responsive
cards in the home page. Customize display of games specifying a `card` property
in the package.json file inside the game folder. [TODO link to card]

2. **Overhauled User Interface**: New game interface occupying with header
occupying less space. [TODO add image?]

3. **InfoPanel**: customizable drop-down panel to easily display and hide
information under the header. [TODO add link, created page]

3. New Widgets: [TODO add link, created page]

  - `EndScreen`: widget displays information such earnings, exit code, feedback and email forms.
  - `Feedback`: widget (compatible as Choice-Like widget).
  - `EmailForm`: widget (compatible as Choice-Like widget).

4. New Widget features:
  - `#Widget.addFrame()` and `#Widget.removeFrame()` display/remove the border and margins around the bodyDiv element of the widget. This way it is easier to compose nested widgets.
  - All texts and sounds `#Widget.setTexts() `#Widget.setSounds()` 
  - WaitRoom widget can set page Title, no Text and no blink.  `frame` can be passed as an option to the `#node.widgets.append()` method and if FALSE it behaves like `#Widget.removeFrame()`.


5. Countdown displayed in WaitScreen for new step.

6. GameRoom compute bonus

7. Updated data directory saving

8. Views receive the correct settings object depending on treatment

9. noToken auth

10. frame reload not between steps roles=true keeps roles and no checking

13. Improved matcher: canMatchSameRole, fixedRoles

14. frame option can be a function



16. reconnect beDone





- `LanguageSelector` sets Window URI prefix and notify server of language selections, according to options.

- Other improvements...

- Updated Connect Bots method
- Uniform Logging
- Updated Monitor Interface: Kick Player

## Next Topics

Next: [Migrating to v.4](Migrating-To-v4)
