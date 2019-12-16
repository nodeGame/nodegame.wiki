 - status : complete
 - version : 5.x

## Illustration
<figure>
  <img src="http://nodegame.org/images/wiki/v5/chat-widget-monitor.jpeg" alt="Illustration of the Chat widget in the monitor interface." width="300">
  <img src="http://nodegame.org/images/wiki/v5/chat-widget-client.jpeg" alt="Illustration of the Chat widget from a player's perspective." width="300">

  <br>
  <figcaption>Appearance of the Chat widget.</figcaption>
</figure>

## Introduction

It creates a configurable chat between participants or participants and
monitor. If the chat is minimized or closed a notification is sent to other
participnats.

## Main Options


 - `receiverOnly`: If TRUE, no message can be sent, only received.
 - `chatEvent`: The event to fire when sending/receiving a message. Default:
     'CHAT'
 - `useSubmitButton`: If TRUE, a submit button is added, otherwise
      messages are sent by pressing ENTER. Default: TRUE on mobile devices
 - `storeMsgs`: If TRUE, a copy of every message is stored in a local db
 - `participants`: An array containing the ids of participants,
      cannot be empty.
 - `initialMsg`: Initial message to be displayed as soon as the chat
      is opened.
 - `uncollapseOnMsg`: If TRUE, a minimized chat will automatically
      open when receiving a msg. Default: FALSE.
 - `printStartTime`: If TRUE, the initial time of the chat is
      printed at the beginning of the chat. Default: FALSE.
 - `printNames`: If TRUE, the names of the participants of the chat
      is printed at the beginning of the chat. Default: FALSE.
  

## Usecase

```js
// Creates and appends a new Chat widget.
var root = document.body;
var chat = node.widgets.append('Chat', root, {
    participants: [ 'id1', 'id2', 'id3' ],
    initialMsg: { id: 'id1', msg: 'This is the first msg' },
    printStartTime: true,
    // Extra options available to all widgets.
    docked: true,
    collapsible: true,
    closable: true
});

```

## Texts

 - `outgoing`: Formats outgoing messages.
 - `incoming`: Formats incoming messsages. 
 - `quit`: Communicates that a participant has left the chat.
 - `noMoreParticipants`: Communicates that there are no participants left.
 - `collapse`: Communicates that a participant has collapsed or uncollapsed the
   chat.
 - `textareaPlaceholder`: The placeholder on the textarea
 - `submitButton`: The text on the submit button.

## Links


- [Source Code](https://github.com/nodeGame/nodegame-widgets/blob/master/widgets/Chat.js)
- [List of Widgets](Widgets-v5)
