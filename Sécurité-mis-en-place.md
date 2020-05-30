## VPS
1. SSH & VPS
   
   * Créeation d'un utilisateur sur le servuer
   * Création d'un compte sécurisé pour admin
   * Sécurisation par clef RSA

   <details><summary> Liste des Commandes </summary>
   <p>

   * Création de l’utilisateur sur le serveur OVH 
      * adduser « name »
      * passwd « password »

   * Création du compte professeur (admin)
      * adduser vvandens
      * passwd *********
      * Editer fichier `/etc/sudoers` en ajoutant la ligne :
      ‘vvandens ALL=(ALL) ALL’ après la même ligne root
      * Se connecter au compte vvandens et ajouter dans `/home/vvandens/.ssh`
      la clé publique fournit par la prof dans moodle

   * Génération de la clé chiffrer pour l’accès à notre compte
      * Tapez la commande `ssh-keygen –t rsa –b `
      * Tapez la commande `ssh-copy-id –i ~/.ssh/id_rsa.pub `
      * Editer le fichier `/etc/ssh/sshd_config` modifier `PasswordAuthentification yes` en    
      `PasswordAuthentification no` et `permitRootLogin yes` en `permitRootLogin no`
      * Pour les deux dossiers `.ssh` (prof et vous) changer les permissions en tapant `chmod 0600 ~/.ssh/*` sur 
      chaque compte
      * Redemarrez service SSH tapez `sudo service sshd restart`
  
  </p> </details>

2. Fail2Ban
Nous utilisons Fail2ban qui est un framework de prévention contre les intrusions, écrit en Python. Il fonctionne sur les systèmes POSTFIX possédant une interface de contrôle des paquets ou un pare-feu. 
La configuration suivra

3. UFW (Uncomplicated Firewall)
Nous utilisons UFW pour la gestion de l'accès aux port afin de restreindre l'accès a nos vps aux services que nous choisissons.

## DNS
Sécurisation du DNS par la mise en place du protocole DNSSEC afin de limiter les problèmes de sécuritées en lien avec le serveur DNS.

Deplus, nous utilisons une infrastucture comprenant un serveur DNS en DMZ pour le contact avec le réseau extérieur, ainsi que un serveur Proxy reléant l'information au réseau interne de l'entreprise. Cela permet d'issoler au mieux les 2 réseau et de mainternir la sécurité vis-a-vis des paquets au seins de notre entrepise, mais aussi de maintenir le réseau fonctionnelle en cas d'attaque DDOS sur le DNS extérieur qui est situé en DMZ.

## Web
Les Pages web seront sécurisé par le protocole Https

## Mail
* mise en place du Fail2Ban et iptables pour contrôler les ports à ouvrir
* sécurisation des comptes utilisateurs par cryptage mot de passe dans la base de donnée.
Tous les nouveaux comptes utilisateurs ajoutés dans la base de donnée, passe par un cryptage de mot de passe.
Quand les utilisateurs veulent se connecter à leur boîte mail, il se connecte avec un login et un mot de passe, le mot de passe est décrypté au moment de la connexion. 
* De plus, un `Certificat électronique ssl/tls` à été mis en place pour contrôler l’identité et crypter les échanges.
* Configuration de Spamassassin avec Postfix pour identifier les spams.
* DKIM 
* DMARC
* SPF (SenderID)