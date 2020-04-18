# Installation des services

## Récupération du ficher de téléchargement

- téléchargement du fichier

`curl -o download.sh https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/DMZ/download.sh`

- rendre le fichier exécutable

`chmod 777 download.sh`

- exécuter le fichier

`./download.sh`

- Lancement du docker

`docker-compose up -d`

- Ajout des informations de la base de donnée

`docker exec -i dmz_db_1 mysql -uuser -puser1234 db < sql-scripts/db-init.sql`

- Vérification des données
   * `docker exec -it <NomDeLImage> bash -l` pour entrer en bash dans le docker
   * `mysql -u user -p`loggin dans mysql (password: user1234)
   * `use db;` séléctionner la db
   * `show tables;` montrer les tables

- Vérification des Services Web
si tout est correctement mis en places les pages web respectives sont disponibles aux adresses suivantes :

   * [vitrine](http://www.wt2-9.ephec-ti.be/)
   * [b2b](http://b2b.wt2-9.ephec-ti.be/)
## Installation du service MAIL