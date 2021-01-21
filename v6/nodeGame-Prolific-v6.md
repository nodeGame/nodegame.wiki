- status: complete
- version: 6.x

[Prolific.co](https://www.prolific.co/?ref=QPSZ0PSR) is an online
platform for recruiting experimental participants. If you use this [referral link](https://www.prolific.co/?ref=QPSZ0PSR) you will get $150 USD to run your first study if you top up within 30 days.


## Setup the Prolific study

After you created your
[Prolific account](https://www.prolific.co/?ref=QPSZ0PSR), follow these steps:

### Prolific Interface

1. Create a "New Study" using the web interface and start fill in the forms as needed by your study.

2. When you reach the "Study Link" section, select the "URL parameters" option and enter the address of the nodeGame server using the format as in the picture below:

![Illustration of the Study Link section on Prolific](v6/assets/prolific_study_link.png)

More extensively, in the link:

```
https://yourserver.com/auth/SECRET/?PROLIFIC_PID={{%PROLIFIC_PID%}}&STUDY_ID={{%STUDY_ID%}}&SESSION_ID={{%SESSION_ID%}}
```

- `SECRET` is a valid local ID that prevents unauthorized access to the server, and that we will setup in the next steps.
- what follows `?` is added automatically by Prolific.

Note: the link above assumes you are running your game as "default."

3. In the "Study Completion" section, select the "copy and paste" option and note down the "Exit Code" provided by Prolific (in this example `MY_EXIT_CODE`).

![Illustration of the Study Link section on Prolific](v6/assets/prolific_exit_code.png)

4. Fill in all the remaining forms and save your study.

### nodeGame Configuration

5. In the `auth/` folder of your game, setup the `auth.js` as follows:

```js
module.exports = function(auth) {

    // Reject connections without the PROLIFIC_ID field.
    function authPlayers(channel, info) {
        if (!info.query.PROLIFIC_PID) return false;
        return true;
    }

    // Use the Prolific player Id in nodeGame.
    function idGen(channel, info) {
        return info.query.PROLIFIC_PID;
    }

    // Add information to the client object.
    function decorateClientObj(clientObj, info) {
        // PROLIFIC Exit code, same for all participants, as provided by  
        // Prolific. Make sure you show this code at the end of the experiment.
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

6. Enable authorization in file `auth.settings.js` in folder `auth/`, and set `mode` equals to `local`.

```js
module.exports = {

    enabled: true,

    mode: 'local',

    // You may pick a different name.
    inFile: 'prolific.codes.csv',

    // More options below not shown.
};
```

7. Open the local authorization codes file (in this example `prolific.codes.csv`) and add an entry with the `SECRET` and `MY_EXIT_CODE` strings that you have previously setup on the Prolific interface.

```js
"id","AccessCode","ExitCode"
"SECRET","not_used","MY_EXIT_CODE"
```
Note: `id` is the only mandatory field here: `AccessCode` is not used in this example, and `ExitCode` may be sent separately to the participants.

You may review the [authorization settings](Authorization-Rules-v6) wiki page for further information.


## Running the HIT

Make sure that your nodeGame server is up and running and [properly configured](Go-Live-v6).

Use the "Preview" button on Prolific to test if your game can be reached properly from Prolific. If everything is in order, you are good to launch your study!


## Go Back to

* [Home](Home)
