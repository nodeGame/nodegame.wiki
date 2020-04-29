- status: complete
- version: 5.x

### Determine If You Can Update nodeGame

1. Open a terminal and navigate to the nodeGame installation directory.

1. If the name of your installation directory ends with `-dev`, you will be able to update nodeGame following the instructions below. If not, please run a new installation.

1. You can perform the update manually or using the "pull-all" script.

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
- nodegame-db
- nodegame-mongodb
- nodegame-generator
- nodegame-mturk

and execute the following git command:

```
git pull
```

#### Rebuild the client file

When you have finished updating all individual modules, you need to rebuild the `nodegame-full.js` file, which is sent to the clients. To do so, you need to start nodeGame with the build option (just the first restart):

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

This [old script](https://raw.githubusercontent.com/nodeGame/nodegame/master/bin/legacy/pull-all.sh) automatize the manual update process (Right Click, Save As). However, it does not handle failures: git repository not available, or source code modified.
