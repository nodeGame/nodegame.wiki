##  Install Nginx

[Nginx](https://nginx.org/) is an open source web server known for its efficiency and robustness. You can put "in front" of nodeGame to handle all incoming connections. Technically this is called a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) to nodeGame. Here are the steps to setup it.

1. Install Nginx following the instructions on [their website](https://nginx.org/).

1. Copy the Nginx [default configuration file](https://raw.githubusercontent.com/nodeGame/nodegame-digitalocean/master/etc/nginx/sites-enabled/default) and save it under the correct location for your operating system:

   - Linux/Mac:  `/etc/nginx/sites-enabled/`.
   - Windows: `C:/nginx/conf/sites-enabled/` (more [details](https://stackoverflow.com/questions/13070986/nginx-windows-setting-up-sites-available-configs))

1. Restart Nginx to load the new configuration.

1. Nginx is now listening on port 80, so you need to make sure nodeGame is listening to another port. Let's pick 8080, or whatever you have specified in the nginx conf file. Inside the nodeGame root directory edit the file:

   `conf/servernode.js`

   and set:

   `servernode.port = 8080;`

1. Start nodeGame as usual, and it will now receive all the incoming connections from Nginx.

### SSL (https://)

 Read [HTTPS wiki page](HTTPS) for a guide how to setup Nginx to support SSL encryption.
