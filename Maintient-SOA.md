❗si les services DNS, Web, DB et VOIP sont lancé ensemble par le `docker-compose` principale tout ces 
services seront coupé durant la durée de modification de l'un de ceux-ci ❗ 

## Service DNS
Pour modifier les paramètres du service DNS bind :
   * Stopper le service (à exécuter dans le dossier DMZ) : `docker-compose down`
   * Modifier à souhait les fichiers du dossier `bind`
   * Relancer le service (à exécuter dans le dossier DMZ) : `docker-compose up -d`
