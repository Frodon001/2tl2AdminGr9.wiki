## Vérification de l'environement VOIP - Asterisk
Se connecter directement dans le docker et la console Asterisk :
   * ` docker exec -it voip bash -l`
   * `asterisk -rvvv`

Affichage du plan d'appel
   * `diaplan show` ou `diaplan show <context>`

Affichage des utilisateurs
   * `sip show users`

Affichage des appels dans les queues
   * `queue show`ou `queue show <nom-queue>`