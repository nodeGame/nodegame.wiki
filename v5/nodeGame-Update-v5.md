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

There is no need to specify the other components, because they are essentials and automatically included in a new build.

#### Partial update

If you wish, you can just update some components, e.g. the widgets. In this case, you just need to rebuild the widgets at the next restart.

```
node launcher.js -b widgets
```

#### Troubleshooting

The manual update will fail if you have made any changes to the source code of any of the components. For instance, every new build (`-b option`) modifies the source code. If the changes can be discarded, you can reset the individual components with the following command:

```
git reset --hard
git pull
```

If you want to keep your changes instead, you may commit them, however, that may cause a conflict with the next update of nodeGame.

```
git add .
git commit -m "my important changes"
git pull
```

### Update via "Pull-all" Script

This [old script](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/legacy/pull-all.sh) automatize the manual update process. Right-click and  save the file inside the nodeGame installation directory. Open a terminal and execute:

```
./pull-all.sh
```

Notice: the script is very basic and does not handle failures, such as: git repositories not available, or source codes modified.
