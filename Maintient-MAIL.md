## Service Mail
Pour modifier les paramètres du service MAIL SMTP Postfix et IMAP/POP :
   * Stopper le service  : `docker-compose down`
   * Modifier a souhait les fichiers du dossier `postfix` et `dovecot`
   * Relancer le service  : `docker-compose up -d`