##  Install Nginx

[Nginx](https://nginx.org/) is an open source web server known for its efficiency and robustness. You can put "in front" of nodeGame to handle all incoming connections. Technically this is called a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) to nodeGame. Here are the step to setup it.

1. Install Nginx following the instructions on [their website](https://nginx.org/).

1. Copy the setup file for nginx from this [address](https://raw.githubusercontent.com/nodeGame/nodegame-digitalocean/master/etc/nginx/sites-enabled/default) and save it under the correct location for your operating system:

   - Linux/Mac:  `/etc/nginx/sites-enabled/`.
   - Windows: `C:/nginx/conf/sites-enabled/` (more [details](https://stackoverflow.com/questions/13070986/nginx-windows-setting-up-sites-available-configs))

1. Restart Nginx

1. Nginx is now listening on port 80, so you need to make sure nodeGame is listening to another port. Let's pick 8080, or whatever you have specified in the nginx conf file. Inside the nodeGame root directory type, edit file:

   `conf/servernode.js`

   and set:

   `servernode.port = 8080;`

1. Start nodeGame as usual and it will now receive all the incoming connections from Nginx.

### SSL (https://)

It is recommended that you run all your Internet experiments using the [https](https://en.wikipedia.org/wiki/HTTPS) protocol for extra security. Here are the steps you need to follow to enabled it.

1. First you need an [SSL certificate](https://www.sslshopper.com/what-is-ssl.html) from a trusted source. Self-signed certificates are not recommended because they generate warnings or errors in most modern browsers. This [article](https://geekflare.com/free-ssl-tls-certificate/) reviews some free and paid-for solutions. For instance, [Let's Encrypt](https://letsencrypt.org/) is a good free option.

1. Some SSL providers require that you have a domain name (for example: mydomain.com) to issue the certificate. In this case, you will need to buy one. See this [article](https://makeawebsitehub.com/cheap-domains/) for an introductory guide and a list of domain registrars.

1. From your SSL provider, you will get two files: a certificate and a key. Save both them under a safe location, that is a location which is not accessible from the Internet. If you are using a shared server, the folder should not be accessible to other users.

1. Edit the Nginx configuration file to support SSL encryption. This is the same file you copied from [here](https://raw.githubusercontent.com/nodeGame/nodegame-digitalocean/master/etc/nginx/sites-enabled/default) and saved under the sites-enabled directory. The second half of this file contains the settings to enable SSL. Uncomment them, and comment the first part of the file.

1. Replace the placeholders `PATH_TO_YOUR_CERTIFICATE` and `PATH_TO_YOUR_SECRET_KEY` with the location where you have previously saved the certificate and the key.

1. If you have a domain name, replace the placeholder `YOUR_DOMAIN_NAME` with the name of your domain (without www in front).

1. Restart Nginx.

1. Start nodeGame normally (without the --ssl option, this is handled by Nginx).
