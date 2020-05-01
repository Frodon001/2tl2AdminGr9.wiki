
### Vérification des Services Web
si tout est mis en places les pages web respectives sont disponibles aux adresses suivantes :

   * [vitrine](http://www.wt2-9.ephec-ti.be/)
   * [b2b](http://b2b.wt2-9.ephec-ti.be/)
   * [interne](http://internal.wt2-9.ephec-ti/be/)(_depuis un ordinateur interne_)

### Vérification des information de la base de donnée
afin de vérifier directement le contenu de la base de donnée :
   * `docker exec -it <NomDeLImage> bash -l` pour entrer en bash dans le docker
   * `mysql -u user -p`loggin dans mysql (password: user1234)
   * `use db;` séléctionner la db
   * `show tables;` montrer les tables

### Vérification de l'environement VOIP - Asterisk
ce connecter directement dans le docker et la console Asterisk :
   * ` docker exec -it voip bash -l`
   * `asterisk -rvvv`

affichage du plan d'appel
   * `diaplan show` ou `diaplan show <context>`

affichage des utilisateurs
   * `sip show users`

affichage des appels dans les queues
   * `queue show`ou `queue show <nom-queue>`