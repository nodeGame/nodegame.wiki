## Experimental

    # Clone the repository
    $ git clone git://github.com/nodeGame/nodeGame.git
    $ cd nodeGame

    # Install the heroku CLI tools & create an account
    $ open https://toolbelt.heroku.com/
    $ heroku create your-app-name --stack cedar

    $ git remote add heroku git@heroku.com:your-app-name.git
    $ git push heroku master

    $ open https://your-app-name.herokuapp.com

    # Before starting the game edit the url portion of logic.js to reflect you heroku url.
    $ node games/ultimatum/server/logic.js
