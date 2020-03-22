# Installation des services

## Serveur Web
### Vitrine
- récupération du docker

`docker pull glemer/wt_web_vitrine`
- lancement du docker

`docker run  -p 80:80 -d --name web glemer/wt_web_vitrine`
- accès au docker depuis votre adresse:8080
( ou au notre à l'adresse 51.178.41.108:8080 )
### Interne b2b

## Serveur de Base de donnée

## Serveur DNS
- récupération du docker

`docker pull glemer/wt_dns`
- récupération des fichiers nécessaires

`mkdir DNS`

`cd DNS`

`curl -o download.sh https://raw.githubusercontent.com/Frodon001/2tl2AdminGr9/master/serv_dns/DNS/download.sh`

`chmod +x download.sh`

`./download.sh``

- lancement du docker compose

`docker-compose up -d`