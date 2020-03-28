# Maintient des Services

## Service DNS
Pour modifier les paramètres du service DNS bind :
   * Stopper le service (a exécuter dans le dossier de celui-ci) : `docker-compose down`
   * Modifier a souhait les fichiers du dossier `bind`
   * Relancer le service ( a exécuter dans le dossier de celui-ci) : `docker-compose up -d`
## Service Mail

## Service Base de Donnée
Pour modifier le contenu de la base de données :
   * Stopper le service (a exécuter dans le dossier de celui-ci) : `docker-compose down -v`
   * Modifier a souhait le fichier `db-init.sql` dans le dossier `sql-scripts`
   * Relancer le service ( a exécuter dans le dossier de celui-ci) : `docker-compose up -d`
## Service Web
* Vitrine
Pour modifier le site vitrine, Modifier le code de ce dernier dans le docker.
   * Connexion en bash dans le docker : `docker exec -it vitrine bash -l`
   * Modifier les fichiers du vite à l'adresse : `/usr/local/apache2/htdocs/ `
* B2B