## Vérification des information de la base de donnée
Afin de vérifier directement le contenu de la base de donnée :
   * `docker exec -it <NomDeLImage> bash -l` pour entrer en bash dans le docker
   * `mysql -u user -p`loggin dans mysql (password: user1234)
   * `use db;` séléctionner la db
   * `show tables;` montrer les tables
