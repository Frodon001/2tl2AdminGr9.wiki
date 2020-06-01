## Analyse sécurité

### Analyse

Différentes zones de notre réseau sont sujets à des attaques.

Nos VPS
1. Hacking
2. DDOS (force brute)
3. Virus et autres infections

Le Serveur DNS
1. Interception des paquets
2. Falsification des paquets
3. Corruption des paquets
4. Attaque DDOS

Le Serveur Mail
1. Spam
2. Phishing
3. Rupture d'intégrité
4. Faille de confidentialité

### Contre mesures
Nous avons commencé par sécuriser nos VPS :

* Connexion uniquement en SSH
* Utilisation de clefs RSA
* Sécurisation des dockers
* Mise en place du Fail2Ban

Du côté du serveur DNS :

* Mise en place du DNS en DMZ
* Utilisation d'un proxy en interne 
* Mise en place de DNSSEC

Du côté du serveur Mail :

* Mise en place du Fail2Ban et iptables
* Sécurisation des comptes utilisateurs par cryptage mot de passe dans la base de donnée






