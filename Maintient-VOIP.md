❗si les services DNS, Web, DB et VOIP sont lancé ensemble par le `docker-compose` principale tout ces 
services seront coupé durant la durée de modification de l'un de ceux-ci ❗ 

## Service VOIP
Pour modifier le plan des clients voip :
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose down`
   * Modifier a souhait les fichier de configuration Asterisk dans `voip/conf`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`
---
* `extensions.conf` → configuration du routage.
* `iax.conf` → communication IAX2 entre deux services Asterisk.
* `queues.conf` → système de file.
* `sip.conf` → configuration globale du sip.
* `users.conf` → définition et configuration des utilisateurs.
* `voicemail.conf` → configuration des voicemails pour le utilisateurs.
