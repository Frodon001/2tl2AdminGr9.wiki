```
L'installation de la DMS comprend les services :
 - DNS
 - Web
 - DNS
 - VOIP
Celle-ci ne dois donc n'être exécuté que une fois afin de rendre l'ensemble
des ces services accessibles et fonctionnelle.
```

## Récupération du ficher de téléchargement

- téléchargement du fichier de téléchargement globale

`curl -o download.sh https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/DMZ/download.sh`

- rendre le fichier exécutable

`chmod 777 download.sh`

- exécuter le fichier le ficher de téléchargement

`./download.sh`

- Lancement du docker-compose qui vas permettre de mettre en place l'ensemble des services

`docker-compose up -d`

- Ajout des informations de la base de donnée (en cas de changement de fichier de données)

`docker exec -i dmz_db_1 mysql -uuser -puser1234 db < sql-scripts/db-init.sql`
