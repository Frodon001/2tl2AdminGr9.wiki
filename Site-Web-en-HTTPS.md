# Passage des pages web en Https

quelques commandes manuelles sont nécéssaire pour le passage des sites web en https afin d'ajouter leur certificat ssl.

Ceci ne soit être fait que au redémarrage des services web.

## installation de certBot

### entée dans le container afin de procéder a l'installation
* ` docker exec -it web2in1 bash -l`

### récupération des fichers nécéssaire a certBot
* ` apt-get update`
* ` apt-get install software-properties-common`
* ` add-apt-repository universe`
* ` add-apt-repository ppa:certbot/certbot`
* ` apt-get update`

### installation de certbot
* ` apt-get install certbot python3-certbot-apache`

### mise en place des clefs ssl
* ` certbot --apache`