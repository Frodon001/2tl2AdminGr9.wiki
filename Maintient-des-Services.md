# Maintient des Services

❗si les services DNS, Web, DB et VOIP sont lancé ensemble par le `docker-compose` principale tout ces 
services seront coupé durant la durée de modification de l'un de ceux-ci ❗ 

## Service DNS
Pour modifier les paramètres du service DNS bind :
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose down`
   * Modifier a souhait les fichiers du dossier `bind`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`

## Service Base de Donnée
Pour modifier le contenu de la base de données :
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose down`
   * Modifier a souhait le fichier `db-init.sql` dans le dossier `sql-scripts`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`
## Service Web
Pour modifier le contenu des pages web:
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose dow`
   * Modifier a souhait les fichier du dossier `app`
        1. vitrine → `app/vitrine`
        2. b2b → `app/b2b`
        3. interne → `app/internal`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`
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

## Service Mail
Pour modifier les paramètres du service MAIL SMTP Postfix et IMAP/POP :
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose down`
   * Modifier a souhait les fichiers du dossier `postfix` et `courier`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`