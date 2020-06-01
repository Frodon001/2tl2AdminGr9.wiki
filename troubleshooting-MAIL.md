## Serveur MAIL (Postfix / Dovecot)

Les informations sur le mauvais fonctionnement du service SMTP et IMAP/POP ce trouvent dans le container docker 

* `docker exec -it mail bash -l`

dans les fichers de log à l'adresse : `/var/log/syslog`

* Vérifiez le statut postfix : sudo service postfix status
* Vérifiez le statut dovecot : sudo service dovecot status

### Nous avons la possibilité de tester notre installation mail directement sur mail-tester
![mail-tester](https://github.com/Frodon001/2tl2AdminGr9/blob/master/documents/Mail-tester.png)
![mail-tester1](https://github.com/Frodon001/2tl2AdminGr9/blob/master/documents/Mail-tester1.png)