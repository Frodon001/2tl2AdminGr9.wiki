# troubleshooting

## DNS

### Outils de test

* Commande `dig`
* Commande `netstat -nlptu`
* Site web [MxTool](https://mxtoolbox.com/)

## Base de donnée (MySql)

Les informations sur le mauvais fonctionnement de la base de donnée ce trouvent dans le container docker 

* `docker exec -it <NomDeLImage> bash -l`

dans les fichers de log à l'adresse : `/var/mysql/mysql.log`

## Serveur VOIP (Asterisk)

Les informations sur le mauvais fonctionnement du service VOIP ce trouvent dans le container docker 

* `docker exec -it voip bash -l`

dans les fichers de log à l'adresse : `/var/log/asterisk/messages`

## Serveur MAIL (Postfix / Courier)

Les informations sur le mauvais fonctionnement du service SMTP et IMAP/POP ce trouvent dans le container docker 

* `docker exec -it mail bash -l`

dans les fichers de log à l'adresse : `/var/log/syslog`
### Nous avons la possibilité de tester notre installation mail directement sur mail-tester
![mail-tester](https://github.com/Frodon001/2tl2AdminGr9/blob/master/documents/Mail-tester.png)
![mail-tester1](https://github.com/Frodon001/2tl2AdminGr9/blob/master/documents/Mail-tester1.png)

