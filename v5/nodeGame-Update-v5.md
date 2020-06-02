- status: complete
- version: 5.x

### Determine If You Can Update nodeGame

Open a terminal and navigate to the nodeGame installation directory.

If the name of your installation directory ends with `-dev`, you will be able to update nodeGame following the instructions below. If not, please run a new installation.

You can perform the update manually or using the "pull-all" script.

### Manual update

You need to first update the individual nodeGame components and then rebuild the client file.

#### Updating nodeGame components

Navigate to the `node_modules/` folder inside the nodeGame installation directory. Enter each of the following sub-directory:

- nodegame-client
- nodegame-server
- nodegame-window
- nodegame-widgets
- nodegame-requirements
- nodegame-game-template
- nodegame-monitor
- JSUS
- NDDB
- nodegame-generator
- nodegame-mturk
- nodegame-db
- nodegame-mongodb

and execute the following git command:

```
git pull
```
#### Rebuild the client file

When you have finished updating all the desired nodeGame components, you need to rebuild the client file `nodegame-full.js`. To do so, you need to start nodeGame with the build option (just the first restart):

```
node launcher.js -b window,widgets,JSUS,NDDB
```

There is no need to specify other components, because they are either automatically included in every new build or not sent to the client at all.

#### Partial update

If you wish, you can just update some components. For example, if you just updated the widgets, you just need to rebuild the widgets at the next restart.

```
node launcher.js -b widgets
```

#### Troubleshooting

The manual update will fail if you have made any changes to the source code inside a component. For instance, every new build (`-b option`) modifies the source code of one or more component. If the changes can be discarded, you can reset the individual components before pulling the new changes:

```
git reset --hard
git pull
```

If you want to keep your changes, you need to commit them first.

```
git add .
git commit -m "my important changes"
git pull
```
However, this may cause a conflict with the next update of nodeGame, which needs to be resolved manually.

### Update via "Pull-all" Script

This [script](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/legacy/pull-all.sh) automatize the manual update process.

Right-click and save it inside the nodeGame installation directory.

Open a terminal (in Windows Git Bash) and execute:

```
chmod +x pull-all.sh
./pull-all.sh
```

Following completion of the update, you need to rebuild the client file following the procedure outlined above.

Notice: the script is very basic and does not handle failures, such as: git repositories not available, or source codes modified.
