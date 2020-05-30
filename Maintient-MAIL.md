## Service Mail
Pour modifier les paramètres du service MAIL SMTP Postfix et IMAP/POP :
   * Stopper le service  : `docker-compose down`
   * Modifier a souhait les fichiers du dossier `postfix` et `dovecot`
   * Relancer le service  : `docker-compose up -d`

## Procédure d'ajout d'un compte mail pour un utilisateur : 

* Se connecter au serveur mail
* Se connecter à mysql à partir du serveur mail
* Choisir la base de donné `mailserver`
* Ajouter par exemple :
 
   ###  INSERT INTO `mailserver`.`virtual_users` (`id`, `domain_id`, `password` , `email`)
   ###  VALUES
  ('2', '1', md5('user1234'), 'florent@wt2-9.ephec-ti.be');