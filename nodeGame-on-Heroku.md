

1. First, install the heroku CLI tools & create an
[account](https://www.heroku.com/).
 
2. Clone the
    [nodegame-heroku](https://github.com/nodeGame/nodegame-heroku)
    repository 
   
    ```
    git clone git://github.com/nodeGame/nodegame-heroku.git
    cd nodegame-heroku
    ```

3. You can replace the default ultimatum game inside the games/ folder
   with the game of your own.
    
4. Run heroku create, which prepares Heroku to receive the
   code. _Makes sure to be at the top level of the repository_.

    ```
    heroku create
    ```
    
5. Push your code to heroku

    ```
    git push heroku master
    ```
    
6. Ensure that at least one instance of your Heroku app is running

    ```
    heroku ps:scale web=1
    ```
    
7. Check the app

    ```
    heroku open 
    ```
