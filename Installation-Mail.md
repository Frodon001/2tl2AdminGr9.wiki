## Si nous voulons déployer notre serveur mail grâce à docker : 
`docker pull frodon001/wt_mail:latest`
<br>

## Voici la première procédure d'installation que nous avions effectué sur notre vps `51.178.41.95` : 

<details><summary> Liste des Commandes pour l’installation de postfix, dovecot et mysql </summary>
   <p>

  ` sudo apt-get install postfix postfix-mysql dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql mysql-server`

`sudo mysql_secure_installation`

`sudo mysqladmin -u root -p create mailserver`

`sudo mysql -u root -p`

* Ensuite une fois connecté à mysql éxécutez le script postfix.sql se trouvant dans le dossier `MAIL/database_postfix/sql-scripts/postfix.sql` de ce repository
  
  </p> </details>