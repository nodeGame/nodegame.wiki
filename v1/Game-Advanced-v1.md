- status: incomplete
- version: 1.x
- follows from: [Game Basics](https://github.com/nodeGame/nodegame/wiki/Game-Basics-v1#directory_structure)

## Directory Structure

When you create a new game with the nodegame-generator utility the
game folder will contain the following sub-folders and files:

* game/
* public/
* waitroom/
* **auth/**
* **channel/**
* **data/**
* **requirements/**
* **views/**
* **package.json**

In this advanced guide we focus on the items in bold. The other items
were covered in the [Game-Basics](Game-Basics-v1) page.

### auth/ folder

The files in this folder define the authorization requirements to
access the game channel.

The following files are available:

* auth.settings.js
* auth.js
* auth.codes.js

#### auth.settings.js

This file exports an object containing the authorization settings. To
enable authorization for your channel. Just set:

    enabled: true
    
If authorization is enabled, then the list of valid authorization
codes must be provided in the `codes` property. It can contains
directly an array of codes objects, or the path to the codes file,
exporting a function returning the array of codes. The default name
codes file is "auth.codes.js".

If authorization is enabled, and your experiment is called
_myexperiment_ then to join the experiment players must connect to the
address: http://localhost:8080/myexperiment/auth/id/password 

Notice that the password parameter can be omitted if it not specified
in the codes array (see below).

Any other property exported in this file will be passed as a parameter
of the function exported in the codes file. A property called `mode`
controls how the codes are generated in the default code function.

#### auth.codes.js

If authorization is enabled in auth.settings.js, and the default
`codes` option is not overridden, then this file must return a
function that (synchronously or asynchronously) returns an array of
code objects. 


A code object contains an id field and optionally and pwd field. For
example:

```javascript
{ 
    id: 'foo', 
    pwd: 'optional_password'
} 
```

All the codes returned by the codes function will be loaded into the
channel registry and will be available as long as the server is
running. Notice that any additional property (besides `id`, and `pwd`)
will also be added to the codes objects in the registry.

The code function accepts two parameters: an object with the
authorization settings as in auth.settings.js file, and a _done_
function to return the array of codes asynchronously. For example:

```javascript
    loadCodesFromDatabase(function(err, codes) {
        // Codes are loaded, return them.
        done(err, codes);
    });
```

#### auth.js

This file allow to define a number of callbacks to customize the
authorization mechanisms of your channel. The file must export a
function that accept a configuration object as input parameter.

The configuration object exposes three methods: `authorization`,
`clientIdGenerator` and `clientObjDecorator`.

Each of these methods accepts 1 or 2 parameters; the last one must be
a callback function and the first one is the name of the server
('player' or 'admin') to which the callback should be applied to. If
only the callback is provided, then it is applied to both 'player' and
'admin' servers.


* **authorization**: The function must return true to authorize the
    connection. It accepts to input parameters: a reference to the
    channel object, and an object containing information about the
    newly connecting client:

```javascript
{
   headers: Info about connections
   cookies: Cookies passed on connections
   room: The requested room for connection, null otherwise
   clientId: If specified by the signed token, null otherwise
   clientType: The client type: e.g. 'player', 'bot', ...
   validSessionCookie: TRUE if the channel session is matched
}
``` 

* **clientIdGenerator**: The function must return a string
    representing the id for the connecting client, or undefined to
    fall back on the default id assignment mechanism. It accepts two
    parameters as input, exactly as for the authorization function.


* **clientObjDecorator**: The function accepts two parameters as
    input: the first one is current client object, and second one is
    the info object, as described in the authorization function. The
    properties of the client object depend on the server
    configuration. Modification to the client object will be
    immediately effective, however, some properties can never be
    modified, or an error will be thrown: id, sid, admin, clientType.


### channel/ folder



### To be updated.

## Next Topics

Next: 
