1. I used `node.emit`, but no message was sent. What is the difference between `node.say` and `node.emit` ?

`node.say` sends a message to a recipient, while `node.emit` emits an event locally. If there no event listener listening on that event, simply nothing will happen.  