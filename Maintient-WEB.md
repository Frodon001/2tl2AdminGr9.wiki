❗si les services DNS, Web, DB et VOIP sont lancé ensemble par le `docker-compose` principale tout ces 
services seront coupé durant la durée de modification de l'un de ceux-ci ❗

## Service Web
Pour modifier le contenu des pages web:
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose dow`
   * Modifier a souhait les fichier du dossier `app`
        1. vitrine → `app/vitrine`
        2. b2b → `app/b2b`
        3. interne → `app/internal`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`