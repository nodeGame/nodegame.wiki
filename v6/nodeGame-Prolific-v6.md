- status: complete
- version: 6.x

[Prolific.co](https://www.prolific.co/?ref=QPSZ0PSR) is an online
platform for recruiting experimental participants. If you use this [referral link](https://www.prolific.co/?ref=QPSZ0PSR) you will get $150 USD to run your first study if you top up within 30 days.


## Setup the Prolific study

After you created your
[Prolific account](https://www.prolific.co/?ref=QPSZ0PSR), follow the these steps:


1. Create a "New Study" using the web interface and start fill in the forms as needed by your study.

2. When you reach the section "Study Link" section, enter the address of the nodeGame server with authorization enabled and using the format as in the picture below:

![Illustration of the Study Link section on Prolific](v6/assets/prolific_study_link.png)

More extensively, in the link:

```
https://yourserver.com/auth/SECRET_ACCESS/?PROLIFIC_PID={{%PROLIFIC_PID%}}&STUDY_ID={{%STUDY_ID%}}&SESSION_ID={{%SESSION_ID%}}
```

- `SECRET_ACCESS` is a random string that prevents unauthorized access to the server, and that will setup in the next steps.
- what follows `?` is added automatically by Prolific.

Note: the link above assumes you are running your game as "default."

3. In the "Study Completion" section, note down select "copy and paste option" and copy the "Exit Code" provided by Prolific.

![Illustration of the Study Link section on Prolific](v6/assets/prolific_exit_code.png)

4. Finish entering all the study information and save it.

5. In the `auth/` folder of your game, setup the `auth.js` as follows:

```js
module.exports = function(auth) {

    // Reject connections without the PROLIFIC_ID.
    function authPlayers(channel, info) {
        if (!info.query.PROLIFIC_PID) return false;
        return true;
    }

    // US the Prolific Player Id in nodeGame.
    function idGen(channel, info) {
        return info.query.PROLIFIC_PID;
    }

    // Adds information to the client object.
    function decorateClientObj(clientObj, info) {
        // PROLIFIC Exit code, same for all participants, as provided by  
        // Prolific.
        clientObj.ExitCode = 'MY_EXIT_CODE';
        // Information about player ID and session (as provided by Prolific).
        clientObj.PROLIFIC_STUDY = info.query.STUDY_ID;
        clientObj.PROLIFIC_SESSION = info.query.SESSION_ID;
    }

    // Enable the three callbacks for the player server.
    auth.authorization('player', authPlayers);
    auth.clientIdGenerator('player', idGen);
    auth.clientObjDecorator('player', decorateClientObj);

};
```

6. Make sure authorization is enabled in file `auth.settings.js` in folder `auth/`.

```js
module.exports = {

    enabled: true,

    // More options below not shown.

};
```

You may review the [authorization settings](Authorization-Rules-v6) wiki page for further information.


## Running the HIT

Make sure that your nodeGame server is up and running and properly
configured. That is, your `auth.settings.js` should have authorization
 and contain the following settings:




### Go Live Check List

Finally, follow this [checklist](Go-Live-v6) to make sure you got all the
details right.


## Go Back to

* [Home](Home)
