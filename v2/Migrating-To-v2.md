- status: incomplete
- version: 2.x

## Migrating to nodeGame 2.x

Migrating to version 2.x introduced only minor changes that are
backward incompatible, as listed here:

1. `node.game.timer` is now a default object, created when the `node`
object is instantiated. If your game already defined an object under
the same name (e.g. the VisualTimer object), it should be renamed or
the game might not work properly. For example:

    // From:
    node.game.timer = node.widget.get('VisualTimer');
    // To:
    node.game.visualTimer = node.widget.get('VisualTimer');

2. `settings.TIMER` is now a default object. If you have in
`game.settings.js` an object called TIMER, and you name the properties
as the name of the steps, those values will be automatically used by
the timer of both player and logic.

3. TODO: continue

### New features

1. Game Levels

2. New Waiting Room

3. Matcher

3. Enhanced disconnection handler

4. pushClients

5. W.setInnerHTML

6. Widget-Steps

7. Widget DoneButton

8. Widget ChoiceTable

9. Widget ChoiceGroup

10. Widget ChoiceManager

11. Widget MoodGauge

12. Wigdet SVOGauge

13. Support for SSL

14. Additional options in launcher.js

15. Remove listeners by name
