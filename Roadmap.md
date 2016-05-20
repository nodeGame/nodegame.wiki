## Towards NodeGame v. 2.0

This page contains the list of new features and improvements currently
under development or to be developed in the near future. Feel free to
contact the developers at <mailto:info@nodegame.org> to suggest to new
features or to collaborate in their creation. If you would like to
contribute, please review the [developer guide](Developer-Guide) for
learning about nodeGame's coding conventions.

### List of new features

#### Waiting Room

- Enhanced Waiting Room _(In progress)_ 

#### Reliability

- Autopush/disconnect unresponsive clients _(In progress)_
- Better Requirement Testing
- Fix Travis Testing node v 5.x

#### Stager

- Support for timer on stages (not just steps)

#### Window

- Defining standard game frames, one-line load
- Window: auto-substitute settings variables into HTML **DONE**
- Views: pass only current treatment variables to context files
- Add out-of-focus detection **DONE**

#### Widgets

- Rethink Widgets architecture _(In progress)_
- Rewrite widgets documentation
- Create new widgets, port old ones to current nodeGame version
- Planned widgets: SVO measure widget **DONE**, Real-Effort widget

#### Monitor interface

- Add API to create real-time visualization of game runs

#### Server-Side

- Rewrite installer script in JavaScript. 
- Integrate VORPAL http://vorpal.js.org/ to create nodegame cli
  application
- Support auto-build when server is launched **DONE**
- Update nodegame-generator to support different templates (maybe integrate with nodegame cli)
