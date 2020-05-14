❗si les services DNS, Web, DB et VOIP sont lancé ensemble par le `docker-compose` principale tout ces 
services seront coupé durant la durée de modification de l'un de ceux-ci ❗ 

## Service Base de Donnée
Pour modifier le contenu de la base de données :
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose down`
   * Modifier a souhait le fichier `db-init.sql` dans le dossier `sql-scripts`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`