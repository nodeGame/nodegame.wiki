## SSL (https://)

It is recommended that you run all your Internet experiments using the [https](https://en.wikipedia.org/wiki/HTTPS) protocol for extra security. Here are the steps you need to enable it.

### Get an SSL Certificate

1. First you need an [SSL certificate](https://www.sslshopper.com/what-is-ssl.html). You have two options:

   - You can generate one yourself following [these instructions](https://github.com/nodeGame/nodegame-server/tree/master/ssl). However, self-signed certificates should be used only for testing and not in production. In fact, they will generate warnings or errors in most modern browsers connecting to the server over the Internet.

   - You can get one from a trusted source. This [article](https://geekflare.com/free-ssl-tls-certificate/) reviews some free and paid-for solutions. For instance, [Let's Encrypt](https://letsencrypt.org/) is a good free option.

1. Notice that some SSL providers require that you have a domain name (for example: mydomain.com) to issue the certificate. In you don't have one, you will need to buy it. See this [article](https://makeawebsitehub.com/cheap-domains/) for an introductory guide and a list of domain registrars.

1. In the end, you will get two files: a certificate and a key. What to do with them depends on how you decide to handle HTTPS connections. You can let nodeGame handle them directly without installing additional software. Alternatively, you can install [Nginx](https://nginx.org/), an open source web server known for its efficiency and robustness. If you have admin rights to install Nginx, this is the recommended choice. Both options are explained below.


### nodeGame Handling HTTPS

1.  Store the certificate and the key files inside the nodegame-server folder `node_modules/nodegame-server/ssl/`. The files must be named: `certificate.pem` and `private.key`.

1. Then you can start the server with the `ssl` option:

    `node launcher --ssl`

1. Additional SSL options are available. See them typing:

    `node launcher --help`.


### Nginx Handling HTTPS

1. Store the certificate and the key files them under a safe location, that is a location which is not accessible from the Internet. If you are using a shared server, the folder should not be accessible to other users.

1. Edit the Nginx configuration file to support SSL encryption. Use [this configuration file](https://raw.githubusercontent.com/nodeGame/nodegame-digitalocean/master/etc/nginx/sites-enabled/default) and save it under the sites-enabled directory. If you followed the instructions on this [page](nodeGame-with-Nginx) to install Nginx, you already have the right file.

1. The second half of the Nginx configuration file contains the settings to enable SSL. Uncomment them, and comment the first half of the file.

1. Replace the placeholders `PATH_TO_YOUR_CERTIFICATE` and `PATH_TO_YOUR_SECRET_KEY` with the location where you have previously saved the certificate and the key.

1. If you have a domain name, replace the placeholder `YOUR_DOMAIN_NAME` with the name of your domain (without www in front).

1. Restart Nginx.

1. Start nodeGame normally (without the --ssl option, this is handled by Nginx).
