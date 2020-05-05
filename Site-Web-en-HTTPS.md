# Passage des pages web en Https

quelques commandes manuelles sont nécéssaire pour le passage des sites web en https afin d'ajouter leur certificat ssl.

:exclamation:
```diff
Ceci ne soit être fait que a chaque redémarrage des services web.
```
:exclamation:

## installation de certBot

### entée dans le container afin de procéder a l'installation
* ` docker exec -it web2in1 bash -l`

### mise en place des clefs ssl par certbot
* ` certbot --apache`

### configuration de certbot

* `admin@wt2-9.ephec-ti.be` pour renseigner le mail de gestion des certificats
* `A` pour accepter les conditions d'utilisation
* `N` pour refuser le partage du mail
* `1 3` afin d'appliquer les certificats aux sites vitrine et b2b
* `2` afin d'appliquer la redirection automatique vers les sites web en https