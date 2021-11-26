Please create an account on Digital Ocean using this referral
link: [https://m.do.co/c/77e0cad8a86b](https://m.do.co/c/77e0cad8a86b).


You will get 100USD credit to spend during the first two month and you will
    also contribute to cover nodeGame's hosting expenses at no extra
    costs for you (please notify us if the amount of credit is
    different).

##  Adding a Domain Name to a Digital Ocean Droplet

1. Create a new [nodeGame droplet](nodeGame-on-DigitalOcean). In this example, we created the droplet named "nodegame-5.9.0-with-nginx-for-mp" with the static as shown in the figures below.

1. Buy a [domain name](https://makeawebsitehub.com/cheap-domains/) with the  registrar of your choice. In this example we bought "bigexp.net".

1. [Transfer](https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars) the domain you bought to Digital Ocean.

1. From the "Networking" menu, add the domain to the Digital Ocean [control panel](https://www.digitalocean.com/docs/networking/dns/how-to/add-domains/).

1. Add the following [DNS records](https://www.digitalocean.com/docs/networking/dns/how-to/manage-records/): "A" and "CNAME". Optionally also add a "AAAA" record. See the pictures below:

    <figure>
        <img src="https://nodegame.org/images/wiki/digitalocean/digital-ocean-add-dns-record-a.png" alt="The Digital Ocean interface to add a new A DNS record.">
        <img src="https://nodegame.org/images/wiki/digitalocean/digital-ocean-add-dns-record-cname.png" alt="The Digital Ocean interface to add a new CNAME DNS record.">
        <br>
    </figure>

1. The end result should look like this:

    <figure>
        <img src="https://nodegame.org/images/wiki/digitalocean/digital-ocean-dns-records.png" alt="The Digital Ocean interface containing all the DNS records.">
        <br>
    </figure>

1. Wait for the changes to propagate through the [DNS network](https://en.wikipedia.org/wiki/Domain_Name_System). It may take from a few minutes to a few hours depending on the registrar.
