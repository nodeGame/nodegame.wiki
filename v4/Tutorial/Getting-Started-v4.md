- status: complete
- version: 4.x


NodeGame v.4 special preview in occasion of the [Code@MIT
2017](http://ide.mit.edu/events/2017-conference-digital-experimentation-code)
conference:

- Install [node.js](http://nodejs.org)
- Install [git](https://git-scm.com/)
- Download [nodeGame installer](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/nodegame-installer.js) (right-click, save as)
- Install nodeGame v.4 with the command: `node nodegame-installer.js @dev --branch v4`
- Follow instructions on screen

nodeGame v4 is still in beta, so feedback is highly appreciated.

To install nodeGame v.3.5 use: `node nodegame-installer.js @3.5.1`



## Preparation

- Install version 4.x (or higher) of [node.js](http://nodejs.org) for
  your platform.
- Optionally, install [git](https://git-scm.com/) for your platform
  (necessary for nodeGame's latest version).
- Check that _node_ and _git_ are installed. Open a <a
  href="https://en.wikipedia.org/wiki/Terminal_(macOS)"
  target="_blank">terminal</a> or a <a
  href="https://en.wikipedia.org/wiki/Cmd.exe" target="_blank">command
  prompt</a> and type:
  
  ```
  node --version
  ```
  
  You should see something like: v4.3.2

  ```
  npm --version
  ```
  
  You should see something like: 2.14.12  

  ```
  git --version
  ```  

  You should see something like: git version 1.7.7


- **Important**: some Linux distributions install an executable named
  _nodejs_, and it might cause the installation to break. If this is the
  case, make a symbolic link from _nodejs_ to _node_.

## Installation

### Stable version (latest version below)

**Update: some users reported problems with the stable installer. If
  you experience such problems, please use instructions for the latest
  version below.**

 1. Right click and 'save as' the installer for your operating system:
 [Mac/Linux](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.stable.sh)
 or
 [Windows](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.stable.cmd).
 
 2. If you are using **Mac/Linux**, open a terminal and type the following commands: 
 
    - Navigate to the folder where you have saved the installer, for
    example in Downloads.

      ```
      cd Downloads
      ```
    
    - Make the installer executable, and start the installation.
    
      ```
      chmod +x install.stable.sh
      ./install.stable.sh
      ```
    
 3. If you are in **Windows**, open a command prompt and type the
 following commands:
 
    - Navigate to the folder where you have saved the installer, for
    example in Downloads.

    ```
    cd Downloads
    ```
    
    - If the installer was saved as a text file, you need to rename it
    first.
 
    ```
    rename install.stable.cmd.txt install.stable.cmd
    ```
 
    - Start the installation.
 
    ```
    start install.stable.cmd
    ```

### Latest version

 1. Make sure you have a recent version of
 [git](http://www.git-scm.com) installed (see Preparation above).
 2. Right click and 'save as' the installer for your operating system:
 [Mac/Linux](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.latest.sh)
 or
 [Windows](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/install.latest.cmd).
 
 3. If you are using **Mac/Linux**, open a terminal and type the following
 commands:
 
    - Navigate to the folder where you have saved the installer, for
    example in Downloads.

    ```
    cd Downloads
    ```

   - Make the installer executable, and start the installation.
 
     ```
     chmod +x install.latest.sh
     ./install.latest.sh
     ```

 4. If you are in **Windows**, open a command prompt and type the
 following commands:
      
   - Navigate to the folder where you have saved the installer, for
     example in Downloads.

     ```
     cd Downloads
     ```
    
   - If the installer was saved as a text file, you need to rename it
     first.
 
     ```
     rename install.latest.cmd.txt install.latest.cmd
     ```
    
   - Start the installation.

     ```
     start install.latest.cmd
     ```

## Running Your First Game

NodeGame has an <a href="https://en.wikipedia.org/wiki/Ultimatum_game"
target="_blank">Ultimatum Game</a> included in the default
installation. To start the server and play the game follow these
steps:

1. Open a terminal and navigate to the `nodegame` folder
2. Start the server with the command: `node launcher.js`
3. Open one browser tab pointing to: `localhost:8080/ultimatum`
4. Launch a bot connecting to: `localhost:8080/ultimatum/?clientType=autoplay`
5. Check the monitor interface: `localhost:8080/ultimatum/monitor`


## Next Topics

Next:
[Learn about how to create new games in nodeGame](Game-basics-v4)
