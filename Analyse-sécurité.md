## Analyse sécurité

### Analyse

Différentes zones de notre réseau sont sujet a des attaques.
Dans un premier temps, nos vps.
1. Hacking
2. DDOS (force brute)
3. virus et autres infections

Le Serveur DNS
1. Interception des paquets
2. falsification des paquets
3. corruption des paquets
4. attaque DDOS

Le Serveur Mail
1. Spam
2. Phishing
3. Rupture d'intégrité
4. Faille de confidentialité

### Contre mesures
Nous avons commencé par sécuriser nos VPS :

* connexion uniquement en SSH
* utilisation de clefs RSA
* sécurisation des dockers (en cours)
* mise en place du Fail2Ban

Du côté du serveur DNS :

* mise en place du DNS en DMZ
* utilisation d'un proxy en interne 
* mise en place de DNSSEC

Du côté du serveur Mail :

* mise en place du Fail2Ban et iptables
* sécurisation des comptes utilisateurs par cryptage mot de passe dans la base de donnée






