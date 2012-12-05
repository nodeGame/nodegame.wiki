# nodeGame: game structure

- status: incomplete

## Game Structure

This guide will explain you how to write a nodeGame game. 

A game is a Javascript function that needs to implement special properties. Such function is passed as input parameter to the `node.play` method, and then used to instantiate the [node.game](https://github.com/nodeGame/nodegame-client/blob/master/lib/Game.js) object. 

### Properties

 - **observer**: If TRUE, silently observes the game. Defaults FALSE. A nodeGame observer will not send any automatic notification to the server, but it will just observe the game played by other clients.


 - **solo_mode**: If TRUE, the client will not sync with the other players. Defaults FALSE. As soon as a 'DONE' event is emitted, the game will advance to the next state.

  
 - **auto_step** If TRUE, automatically advances to the next state when a `DONE` event is fired. After a successful DONE event is fired, the client will automatically goes to the next function in the game-loop without waiting for a STATE message from the server. Depending on the configuration settings, it can still perform additional checkings (e.g. wheter the mininum number of players is connected) before stepping to the next state.
  

 - **auto_wait**: If TRUE, fires a `WAITING...` event immediately after a successful DONE event. Under default settings, the `WAITING...` event temporarily prevents the user to access the screen and displays a message to the player.
 

 - **init**: Initialization function. This function is called as soon as the game is instantiated, i.e. at state 0.0.0. All event listeners declared here will stay valid throughout the game.
 
 
 - **loop**: The game states container. It is an object containing the functions that will be executed by the nodeGame engine at each state. See below


### Game loop

#### Standard properties    

- **state**: A function, or an object containing nested steps
- **name**: A descriptive name of the state.
- **done**: A function that will be executed when the `DONE` event is fired. If the function returns `TRUE` the 'STATEDONE' event will be fired.

#### Addons:

- **timer**: A time interval in milliseconds, a function returning a time interval in milliseconds or a configuration object. 

#### An example
 
| State       | State name   | Steps                | Repetitions | Properties  |
| ----------- | ------------ | -------------------- | ----------- | ----------- |
| **State A** | Instructions | Step 1               | x1 round    | timer       |
| **State B** | Game         | Step 1, Step2        | x10 rounds  | done        |
| **State C** | Debrief      | Step 1               | x1 round    | -           |

The above table is translated into the game object inside the game _loop_.

```js

  var game = {
    1: {
        name: 'Step1',
        state: function() {
          W.loadFrame('path/to/frame.html', function() {

            W.getElementById('button').onclick = function() {
              node.DONE(W.getElementById('answer').value);
            };
        
          });
        },
        done: function(value) {
          if (value) {
            return true;
          }
          else {
            alert('Please answer the question XXX.');
          }
        }
    },
    2: {
        name: 'Step2',
        state: function() {
           node.DONE('nothing to do here');
        },
    }
  };
  
  this.loop = {

      1: {
        state: function() {
          // the code for the instruction goes here
        },
        name: 'Instructions',
        timer: 120000,
      },
      
      2: {
        state: game,
        name: 'Game',
        rounds: 10,
      },
      
      3: {
        state: function() {
          // the code goes here
        },
        name: 'Debrief'
      },
      
  }
```
 