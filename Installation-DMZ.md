```
L'installation de la DMZ comprend les services :
 - DNS
 - Web
 - DNS
 - VOIP
Celle-ci ne doit donc être exécutée qu'une fois afin de rendre l'ensemble
des ces services accessibles et fonctionnels.
```

## Récupération du ficher de téléchargement

- Téléchargement du fichier de téléchargement global

`curl -o download.sh https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/DMZ/download.sh`

- Rendre le fichier exécutable

`chmod 777 download.sh`

- Exécuter le fichier de téléchargement

`./download.sh`

- Lancement du docker-compose qui va permettre de mettre en place l'ensemble des services

`docker-compose up -d`

- Ajout des informations de la base de donnée (en cas de changement de fichier de données)

`docker exec -i dmz_db_1 mysql -uuser -puser1234 db < sql-scripts/db-init.sql`
