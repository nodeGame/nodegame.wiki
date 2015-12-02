# F.A.Q.

- status: complete
- version: 0.1.x

## Frequently Asked Questions

1. **I used `node.emit`, but no message was sent. What is the difference
between `node.say` and `node.emit` ?**

   `node.say` sends a message to a recipient, while `node.emit` emits an
   event locally. If there no event listener listening on that event,
   simply nothing will happen.


2. **Why do I get the message "_Error: EMFILE, too many open files_" ?**

   It can happens when the number of simultaneous connections is very
   high. The actual limit depends on the settings of your operating
   systems. On Linux/Mac systems it can be bypassed with the command:

       $ ulimit -n 2048

   More information and solutions available here:
   
   - http://blog.loadimpact.com/2013/03/19/know-your-node-js/
   - http://tgriff3.com/post/44864365776/fixing-error-emfile-too-many-open-files-in-node-js
   - http://stackoverflow.com/questions/8965606/node-and-error-emfile-too-many-open-files
   
   
3. **How can I get the address of the page currently loaded in the
iframe?**

  Open the browser's javascript console and type: ``W.getFrameWindow().location.href``.
