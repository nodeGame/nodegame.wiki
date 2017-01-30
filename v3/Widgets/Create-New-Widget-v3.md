- status: complete
- version: 3.x
- follows from: [Using the Widgets](Using-Widgets-v3)

New widgets are created by registering a class to the widgets
collection `node.widgets`. All the default widgets methods and
properties will be added to the every new instance. 

The method `append` needs to be implemented in order to make sure that
the widget is correctly added to the DOM. 

```javascript
(function(node) {  // self-executing function for encapsulation
    
    // Register the widget in the widgets collection.
    node.widgets.register('DoneButton', DoneButton);

    // Add Meta-data

    DoneButton.version = '0.2.0';
    DoneButton.description = 'Creates a button that if ' +
        'pressed emits node.done().';

    // Title is displayed in the header.
    DoneButton.title = 'Done Button';
    // Classname is added to the widgets.
    DoneButton.className = 'donebutton';

    // Dependencies are checked when the widget is created.
    DoneButton.dependencies = { JSUS: {} };
    
    // Constructor taking a configuration parameter.
    // The options object is always existing even if no
    // 
    function DoneButton(options) {
        // ...
    }
    
    // Implements the Widget.append method.
    DoneButton.prototype.append = function() {
        this.bodyDiv.appendChild(this.button);
    };
    
    // Implements the Widget.listeners method.
    DoneButton.prototype.listeners = function() {
        // Listeners added here are automatically removed
        // when the widget is destroyed.
    };
    
})(node);
```

## Next

- [Go back to the widgets list](Widgets-v3)

## Additional Resources

- [Inline documentation](http://nodegame.github.io/nodegame-widgets/docs/index.js.html)
- [Widgets class (node.widgets)](https://github.com/nodeGame/nodegame-widgets/blob/master/lib/Widgets.js)
- [Widget class](https://github.com/nodeGame/nodegame-widgets/blob/master/lib/Widget.js)
- [Widgets folder](https://github.com/nodeGame/nodegame-widgets/tree/master/widgets)
