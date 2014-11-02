# Create a New Game

- status: incomplete
- version: 0.9

## Overview

A game is completely self-contained in a directory. The directory needs to be accessible to the 
nodegame-server, as specified in its [configuration](https://github.com/nodeGame/nodegame/wiki/nodegame-server-configuration).

The following items must be defined by a game:

- the web addresses (channels) under which it can be reached
- the waiting room code for each channel that will make groups, and dispatch clients to new game rooms
- the logic code for each game room
- the client code for each game room