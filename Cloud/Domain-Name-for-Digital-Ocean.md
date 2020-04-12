Please create an account on Digital Ocean using this referral
link: [https://m.do.co/c/77e0cad8a86b](https://m.do.co/c/77e0cad8a86b).

You will get 50USD credit to spend during the first month and you will
    also contribute to cover nodeGame's hosting expenses at no extra
    costs for you (please notify us if the amount of credit is
    different).

##  Setting Up a Domain Name for Digital Ocean    

1. Buy a [domain name](https://makeawebsitehub.com/cheap-domains/) with the  registrar of your choice.

1. [Transfer](https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars) the domain you bought to Digital Ocean.

1. From the "Networking" menu, add the domain into the Digital Ocean [control panel](https://www.digitalocean.com/docs/networking/dns/how-to/add-domains/).

1. Create a new [nodeGame droplet](nodeGame-on-DigitalOcean).

1. Add the following [DNS records](https://www.digitalocean.com/docs/networking/dns/how-to/manage-records/): "A" and "CNAME". Optionally also add a "AAAA" record. See the pictures below:

<figure>
  <img src="http://nodegame.org/images/wiki/digitalocean/digital-ocean-add-dns-record-a.png" alt="The Digital Ocean interface to add a new A DNS record." width="300">
  <img src="http://nodegame.org/images/wiki/digitalocean/digital-ocean-add-dns-record-a.png" alt="The Digital Ocean interface to add a new CNAME DNS record." width="300">

  <br>
  <figcaption>Digital Ocean interface to add new DNS records.</figcaption>
</figure>

1. The end result should look like this:

<figure>
  <img src="http://nodegame.org/images/wiki/digitalocean/digital-ocean-dns-records.png" alt="The Digital Ocean interface containing all the DNS records." width="300">
  <br>
  <figcaption>Digital Ocean interface containing all DNS records.</figcaption>
</figure>

1. Wait for the changes to propagate through the [DNS network](https://en.wikipedia.org/wiki/Domain_Name_System). It may take from a few minutes to a few hours depending on the registrar.
