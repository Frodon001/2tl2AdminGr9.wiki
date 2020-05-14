## Service Mail
Pour modifier les paramètres du service MAIL SMTP Postfix et IMAP/POP :
   * Stopper le service (a exécuter dans le dossier dossier DMZ) : `docker-compose down`
   * Modifier a souhait les fichiers du dossier `postfix` et `courier`
   * Relancer le service (a exécuter dans le dossier dossier DMZ) : `docker-compose up -d`