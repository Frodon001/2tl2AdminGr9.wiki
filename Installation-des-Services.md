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

## Installation des hosts interne

- téléchargement du docker-compose
`curl -o docker-compose.yml https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/INTERNE/docker-compose.yml`

- lancement du docker-compose
`docker-compose up -d`

## Installation du service MAIL