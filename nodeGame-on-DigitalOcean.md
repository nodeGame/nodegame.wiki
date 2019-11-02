## Instructions

### Create a New Droplet

1. Create an account on Digital Ocean. If you use this referral link:

    https://m.do.co/c/77e0cad8a86b
    
    you will get 50USD credit to spend during the first month (the
    value of offer might vary, please notify us if the amount of
    credit differs); by doing so, you also will contribute to cover
    nodeGame's hosting expenses at no extra costs for you.

1. Create a new Droplet using the web interface. A "Droplet" is just a
    fancy name to refer to your server hosted in the Digital Ocean
    cloud.

1. Choose the Node.JS app Droplet from the Marketplace.

1. Choose the cheapest Droplet (5USD per month). Remeber, you will be
   charged only for the time you actually use it. For instance, if you
   use it for one day and then dispose it you will be charged
   approximately 15 cents.
   
1. Choose the hosting data center according to your targeted
   population. For instance, If you plan to mainly reach an American
   audience, you could pick the NYC data center.
   
1. Choose if you need additional services, such as monitor, backup,
   etc. (you may be charged extra)
   
1. Choose if you want to use a password or an SSH key to login to your
   Droplet. The latter is safer and faster, but you will need to
   follow the extra steps below.

#### Upload your SSH key

1. SSH (Secure SHell) keys are a way to establish a fast and secure
   authentication between two computers. If you would like to know
   more about the technical details read the [Wikipedia
   entry](https://wikipedia.org/wiki/Secure_Shell).

1. Verify if you already have an SSH key on your computer (if you
   never heard of SSH keys before, you probably don't have it). Open a
   terminal (e.g., Git Bash) and type: `cd; cat .ssh/id_rsa.pub`. If
   you see a long sequence of random characters and numbers,
   congratulations that is your public SSH key, and you can skip to
   Step 5.
   
1. If you receive a file-not-found error, you need to create a new SSH
   key for your computer. Type: `ssh-keygen.exe` in Windows, or
   ``ssh-keygen` in Linux or Mac. Press enter until the process of
   creation is completed, and you can leave blank any question on the
   prompt. You can find more info about ssh-keygen on the
   [Wikipedia](https://wikipedia.org/wiki/Ssh-keygen).
   
1. Repeat Step 2, to output the public key to console.

1. Copy the public from the console. If you don't know how to copy it,
   you can open the file in your text editor with the command: `start
   .ssh/id_rsa.pub`.
   
1. Go to your Digital Ocean account and follow the instructions on the
   web site to enter your public key. 

1. Remember! SSH keys are tied to a specific computer. You will need
   to create a new SSH key and upload it to Digital Ocean for every
   computer you would like to use to log in into your Droplet.

### Install nodeGame on Your New Droplet

1. Copy the IP address of your new droplet from the Digital Ocean web
    site. It should look something like 167.134.32.47 (the actual
    numbers will be different).

1. Open a terminal (e.g., Git Bash) and type: `ssh root@DROPLET_ADDRESS`
   (where `DROPLET_ADDRESS` is the address copied at the previous step).
 
1. If you copied your SSH key into Digital Ocean (section "Upload your
   SSH key") you will be immediately logged in into your Droplet,
   otherwise you will be asked for a password.
   
1. Download the nodegame installer: `wget LINK_TO_INSTALLE

1. Install nodeGame: `node nodegame-installer.js @dev`. Note `@dev` is
   optional and it will install the latest development version. For
   more install options:: `node nodegame-installer.js --help`
		
1. Enter nodegame-vXXX directory (where XXX is replaced by the actual
   version number installed): `cd nodegame-vXXX`.

1. Change nodeGame port from `8080` to `80`, because port `8080` is
   blocked by Digital Ocean. Type: `nano conf/servernode.js` and
   uncomment the line saying `servernode.port = 80;`

1. Save file (follow instruction at the bottom of the terminal).

1. Try to launch nodegame: `node launcher.js`

1. Stop the nodeGame server (Ctrl-C).

1. Copy your game inside the games/ directory. You have two options:
   - If your game is hosted on an online git repository (e.g.,
   GitHub), enter the `games/` and type: `git clone GIT_ADDRESS`
   (where `GIT_ADDRESS` is the address of your git repository, e.g., 
   (choose https or ssh if you have ssh on github)
	
1. Try if it game is running.

1. Remember! Your server is running only as long as you keep the SSH
   connection open. In order to keep your server running in
   background, you need to use a process manager, e.g. `pm2`.
	
#### Install PM2

1. pm2 is a free process manager that will take care of keeping
   nodeGame always running. To install: `npm install pm2 -g`.

1. Go to the nodegame installation directory and type: `pm2 start launcher.js`.
	
1. To stop the server type: `pm2 stop launcher`.
	
1. To restart your server: `pm2 restart launcher`.
	
1. To see info about your server: `pm2 info launcher`.

1. For more info about pm2 visit this [page](https://pm2.keymetrics.io).

