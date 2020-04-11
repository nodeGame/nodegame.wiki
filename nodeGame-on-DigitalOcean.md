## Overview

- [Create an Account with Referral](#account)
- [Instal nodeGame as a Marketplace App](#marketplace)
- [Instal nodeGame from scratch](#scratch)
- [FAQ](#faq)

### Create an Account on Digital Ocean
<a name="account"></a>

Please create an account on Digital Ocean using this referral
link: [https://m.do.co/c/77e0cad8a86b](https://m.do.co/c/77e0cad8a86b).

You will get 50USD credit to spend during the first month and you will
    also contribute to cover nodeGame's hosting expenses at no extra
    costs for you (please notify us if the amount of credit is
    different).

### Create a nodeGame Droplet Using the Marketplace App
<a name="marketplace"></a>

After registered, you can create a new Digital Ocean server
   ("droplet") for nodeGame with just a few clicks using the
   Marketplace app. On the side menu on the right, under the Discover
   header, click on Marketplace, then type nodeGame in the search box.

<figure>
  <img
  src="http://nodegame.org/images/wiki/v5/digital-ocean-marketplace.png"
  alt="The Digital Ocean Marketplace search interface.">
</figure>

In the next page, select "Create NodeGame Droplet."

<figure>
  <img
  src="http://nodegame.org/images/wiki/v5/digital-ocean-nodegame-app.png"
  alt="The Digital Ocean nodeGame App.">
  <br/><br/>
</figure>

Next, you need to specify your droplet's settings. If unsure, you can
follow the guidelines below.

### Droplet Setup

1. Choose the cheapest Droplet (5USD per month). Remember, you will be
   charged only for the time you actually use it. For instance, if you
   use it for one day and then dispose it, you will be charged
   approximately 16 cents.

1. Choose the hosting data center according to your targeted
   population. For instance, If you plan to mainly reach an American
   audience, you could pick the NYC data center.

1. Add additional services, such as backup, as needed (extra charges may occur).

1. Choose if you want to use a password or a SSH key to login into
   your Droplet. Using a password requires no additional
   configuration, but using an SSH key is safer and faster. If you
   decide to go for the SSH key please follow the steps below.

##### Upload your SSH key

1. [SSH (Secure SHell)](https://wikipedia.org/wiki/Secure_Shell) keys
   are a way to establish a fast and secure authentication between two
   computers.

1. Verify if you already have a SSH key on your computer (if you
   never heard of SSH keys before, you probably don't have one). Open a
   terminal (e.g., Git Bash) and type:

   `cd; cat .ssh/id_rsa.pub`.

   (where `cd;` makes sure you are inside your home directory,
   and `cat` prints the content of the file to the terminal).

   If you see a long sequence of random characters and numbers,
   congratulations that is your public SSH key and you can jump to
   Step 5.

1. If you get a file-not-found error, you need to create a new SSH
   key with [ssh-keygen](https://wikipedia.org/wiki/Ssh-keygen). Type:

   `ssh-keygen.exe` in Windows or `ssh-keygen` in Linux and Mac.

   Press enter until the process of creation is completed, and you can
   leave blank any question on the prompt.

1. Repeat Step 2 and output the public key to your terminal.

1. Copy the public key from the terminal (if you don't know how to
   copy it, you can open it in your default text editor with the
   command: `cd; start .ssh/id_rsa.pub`). Remember to include _all_
   characters.

1. Go to Digital Ocean and add your public key. This procedure may vary in
   the future, but here are the current steps:

   - Click on the top-right icon with your name and select "Account" from the dropdown menu.
   - Select the "Security" tab from the newly open panel.
   - Click "Add SSH key"

1. Remember! SSH keys are tied to a specific computer. You will need
   to create a new SSH key and upload it to Digital Ocean for every
   computer you use to login into your Droplet.

### Activate the Droplet

Once created, you need to ssh into your droplet once to activate
it. Open a terminal (e.g., Git Bash) and type:

   `ssh root@DROPLET_ADDRESS`

   (where `DROPLET_ADDRESS` is the ip address of your droplet that you
   can find in the dashboad).

If successful, you should see something like:

<figure>
  <img
  src="http://nodegame.org/images/wiki/v5/digital-ocean-ssh-nodegame.png"
  alt="The nodeGame droplet's login screen.">
</figure>

### Upload Your Game

After you created your nodeGame droplet, you may upload your game
   inside the `games/` directory of the nodeGame server. You have two
   options:

- **If your game is on an online git repository (e.g., GitHub)**: open
   a terminal (e.g., Git Bash) and login into your Droplet. Navigate
   to the `games/` folder inside the nodeGame installation directory
   and type:

   `git clone GIT_ADDRESS`

   (where `GIT_ADDRESS` is the address of your git repository).

- **If your game is on your local computer**: open a terminal (e.g.,
   Git Bash) and navigate to the `games/` folder inside your local
   nodegame installation directory and type:

   `scp -r YOUR_GAME root@DROPLET_ADDRESS:nodegame-vXXX/games/`

   (where `YOUR_GAME` is the name of the directory containing your
   game, `DROPLET_ADDRESS` is the address of your Droplet, and `XXX`
   is the actual nodegame version number).


### Create a nodeGame Droplet from Scratch
<a name="scratch"></a>

If you feel adventurous, you can manually install nodeGame from
scratch.

1. Choose the Node.JS app Droplet from the Marketplace and follow the
   same steps as in the section "Droplet Setup" above.

1. From the dashboard, copy the IP address of your new Droplet from
    the Digital Ocean web site. It should look something like
    167.134.32.47 (the actual numbers will be different).

1. Open a terminal (e.g., Git Bash) and login into your Droplet:

   `ssh root@DROPLET_ADDRESS`

   (where `DROPLET_ADDRESS` is the address copied at the previous
   step).

1. Note! If you chose to authenticate yourself with a SSH key
   (section "Upload your SSH key"), you will be immediately logged in
   into your Droplet, otherwise you will be asked for a password.

1. Download the nodegame installer:

   `wget http://nodegame.org/nodegame-installer.js`.

1. Install nodeGame:

   `node nodegame-installer.js @dev`.

   Note that the parameter `@dev` is optional and it will install the
   latest development version. For more install options:

   `node nodegame-installer.js --help`.

1. Enter the nodegame installation directory:

   `cd nodegame-vXXX`

   (where `XXX` is the actual nodeGame version number).

1. Change nodeGame port from `8080` to `80`, because port `8080` is
   blocked by Digital Ocean:

   `nano conf/servernode.js`

   and uncomment the line saying

   `servernode.port = 80;`

   Save the file (follow instruction at the bottom of the terminal).

1. Launch nodegame:

   `node launcher.js`

   and open your browser at: `http://DROPLET_ADDRESS` (no port
   necessary).

1. Stop the nodeGame server with Ctrl-c in the terminal.

1. Remember! Your server is running only as long as you keep the SSH
   connection open. To avoid unexpected server's downtime, it is
   recommended to use a process manager, e.g. `pm2`. Check the section 'Install PM2' for details.

1. Optional. You may want to install the [Nginx](https://nginx.org/) server
   to handle all incoming connections. This can increase the
   reliability and robustness of your application. It also makes handling ssl certificate a bit easier. Check the section 'Install Nginx' for details.

#### Install PM2

1. [pm2](https://pm2.keymetrics.io) is a free process manager, a
   program that will take care of keeping nodeGame always running. To
   install: `npm install pm2 -g`.

1. Go to the nodegame installation directory and type: `pm2 start launcher.js`.

1. To stop the server type: `pm2 stop launcher`.

1. To restart your server: `pm2 restart launcher`.

1. To see info about your server: `pm2 info launcher`.

#### Install Nginx

[Nginx](https://nginx.org/) is an open source web server known for its efficiency and robustness. You can put "in front" of nodeGame to handle all incoming connections. Technically this is called a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) to nodeGame. Here are the step to setup it.

1. Update the registry of applications with the command: `apt update`.

1. Install Nginx with the command `apt install nginx`.

1. Copy the setup file for nginx from this [address](https://raw.githubusercontent.com/nodeGame/nodegame-digitalocean/master/etc/nginx/sites-enabled/default) and save it under the location: `/etc/nginx/sites-enabled/default`.

1. Restart Nginx with the command: `systemctl restart nginx`.

1. Nginx is now listening on port 80, so you need to make sure nodeGame is listening to another port. Let's pick 8080, or whatever you have specified in the nginx conf file. Inside the nodeGame root directory type:

   `nano conf/servernode.js`

   and set:

   `servernode.port = 8080;`

1. Start nodeGame as usual and it will now receive all the incoming connections from Nginx.

### Mini Digital Ocean FAQ
<a name="faq"></a>

- **How do I login into my server?**

You will need to open an [SSH (Secure
SHell)](https://wikipedia.org/wiki/Secure_Shell). Then you type:

    ssh root@my_server_address

- **What is the address of my server?**

You can find it in your Digital Ocean dashboard.


- **How do I upload my game to the server?**

The easiest one is to use `git`. Upload your code to a git repository
(e.g., [github](https://github.com/) or
[bitbucket](https://bitbucket.org/)) and then pull the code from the
repository into the games directory of your nodeGame server.

Alternatively, you can look into bash commands such as `scp` or
`rsync`.

- **How do I start my game?**

First of all, you may want to remove the demo game:

    rm nodegame-vXXX/games/ultimatum

where XXX is the actual version of nodeGame installed.

Then you need to restart nodeGame server. From the nodeGame
installation folder type:

    pm2 delete launcher
    pm2 start launcher.js -- --default=yourGameName


- **What is pm2 and why should I use it?**

Pm2 is a _process manager_: it makes sure the server is running even
after you close the terminal and it will automatically restart it in
case of a fatal error. It is recommended that you launch your node
server with pm2.


- **OK, I used pm2, but where is the output of my server now?**

Pm2 saves the logs under `~/.pm2/logs`.

You can find more information about pm2 here:

http://pm2.keymetrics.io/docs/usage/quick-start/


- **Why do I see a blank page if I try to connect to my game?**

You might have specified the wrong channel name (or no channel at
all). This may happen happen, for example, if you manually copy your
game from an existing directory.

To fix the blank screen, open file `public/js/index.js` and find the
line containing `node.connect`. Make sure that the argument passed to
the connect method matches the name of your channel. The name of the
channel is specified in file `channel/channe.settings.js` and it
usually matches the name of your game. For example, if your game is
named ultimatum, the name of the channel would be `/ultimatum/`; so,
the correct line should be: `node.connect('/ultimatum')`.
