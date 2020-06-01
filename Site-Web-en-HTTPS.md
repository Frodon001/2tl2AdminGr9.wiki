# Passage des pages web en Https

Quelques commandes manuelles sont nécessaires pour le passage des sites web en https afin d'ajouter leurs certificats ssl.

:exclamation:
`Ceci ne soit être fait que à chaque redémarrage des services web.`
:exclamation:

## Installation de certBot

### Entrée dans le container afin de procéder a l'installation
* ` docker exec -it web2in1 bash -l`

### Mise en place des clefs ssl par certbot
* ` certbot --apache`

### Configuration de certbot

* `admin@wt2-9.ephec-ti.be` pour renseigner le mail de gestion des certificats
* `A` pour accepter les conditions d'utilisation
* `N` pour refuser le partage du mail
* `1 3` afin d'appliquer les certificats aux sites vitrine et b2b
* `2` afin d'appliquer la redirection automatique vers les sites web en https