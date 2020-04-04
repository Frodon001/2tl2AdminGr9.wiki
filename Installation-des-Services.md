# Installation des services

## Serveur Web

### serveur web "2en1" - vitrine et b2b
- Mise en place de l'environement

`mkdir web2in1`

`cd web2in1`

-Récupérer les fichiers

`curl -o download.sh https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/Web2in1/download.sh`

`chmod 777 download.sh`

- Lancement du docker

`docker-compose up -d`

## Serveur de Base de donnée
- Mise en place de l'environement

`mkdir DB`

`cd DB`

- Récupération des fichiers

`curl -o download.sh https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/database/download.sh`

- Lancement de la base de donnée

`docker-compose up -d`

- Ajout des info de la base de donnée

`docker exec -i db_db_1 mysql -uuser -puser1234 db < sql-scripts/db-init.sql`

- Vérification des données
   * `docker exec -it <NomDeLImage> bash -l` pour entrer en bash dans le docker
   * `mysql -u user -p`loggin dans mysql (password: user1234)
   * `use db;` séléctionner la db
   * `show tables;` montrer les tables

## Serveur DNS
- récupération du docker

`docker pull glemer/wt_dns`
- récupération des fichiers nécessaires

`mkdir DNS`

`cd DNS`

`curl -o download.sh https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/serv_dns/DNS/download.sh`

`chmod 777 download.sh`

`./download.sh`

- lancement du docker compose

`docker-compose up -d`