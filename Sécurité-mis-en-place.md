1. SSH & VPS

   *.Création de l’utilisateur sur le serveur OVH 
      * adduser « name » florent
      * passwd « password » ******

   * Création du compte prof
      * adduser vvandens
      * passwd *********
      * Editer fichier ‘/etc/sudoers’ en ajoutant la ligne :
      ‘vvandens ALL=(ALL) ALL’ après la même ligne root
      * Se connecter au compte vvandens et ajouter dans ‘/home/vvandens/.ssh’
      la clé publique fournit par la prof dans moodle

   * Génération de la clé chiffrer pour l’accès à notre compte
      * Tapez la commande ‘ssh-keygen –t rsa –b ’
      * Tapez la commande ‘ssh-copy-id –i ~/.ssh/id_rsa.pub ‘
      * Editer le fichier ‘/etc/ssh/sshd_config’ modifier ‘PasswordAuthentification yes’ en    
      ‘PasswordAuthentification no’ et ‘permitRootLogin yes’ en ‘permitRootLogin no’
      * Pour les deux dossiers ‘.ssh’ (prof et vous) changer les permissions en tapant ‘chmod 0600 ~/.ssh/*’ sur 
      chaque compte
      * Redemarrez service SSH tapez ‘sudo service sshd restart’

2. Fail2Ban
Nous utilisons Fail2ban qui est un framework de prévention contre les intrusions, écrit en Python. Il fonctionne sur les systèmes POSIX possédant une interface de contrôle des paquets ou un pare-feu. 
La configuration suivra