## Vérification de l'environement VOIP - Asterisk
ce connecter directement dans le docker et la console Asterisk :
   * ` docker exec -it voip bash -l`
   * `asterisk -rvvv`

affichage du plan d'appel
   * `diaplan show` ou `diaplan show <context>`

affichage des utilisateurs
   * `sip show users`

affichage des appels dans les queues
   * `queue show`ou `queue show <nom-queue>`