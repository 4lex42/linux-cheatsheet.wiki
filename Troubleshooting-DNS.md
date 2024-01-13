# Rapport de Troubleshooting DNS

**Étudiant :**
- LAROY ALEX

**Date :**
- 12/01/2024

**Classe :** 
- 2TL1

### Situation 1

#### Outils Utilisés
- **ifconfig:** Vérification des caractéristiques réseau du client1.
- **ping:** Analyse de la connectivité à Internet avec une IP et une URL.
- **dig:** Vérification du fonctionnement du serveur DNS avec l'IP du DNS.
- **dhclient:** Demande une adresse IP au DHCP pour le client.
- **wireshark:** Analyse des paquets entre le serveur DHCP et le client1.

#### Symptôme Collecté
Après le lancement de la simulation, le client1 ne peut pas accéder à Internet. Ping réussi avec IP (8.8.8.8) mais échoue avec URL (www.google.com). Il n'y a aucune information DNS dans /etc/resolv.conf.

#### Raisonnement
Suite à une vérification grâce à un ifconfig, j'ai remarqué que le client n'avait pas encore d'addresse ip. J'ai donc utilisé la commande dhclient -r et dhclient afin de lui attribuer une nouvelle addresse ip dynamique.
J'ai remarqué que le ping de www.google.com ne fonctionnait toujours pas alors, j'ai lancé une trace Wireshark et après un ping de www.google.com, j'ai remarqué que le serveur DHCP ne transmet pas l'IP du serveur DNS. (Wireshark n'a révélé aucune information concernant le DNS.) 
Donc, le poste Client-1 n'obtient pas l’adresse du domaine lorsque celui-ci reçoit une adresse dynamique du serveur DHCP.

#### Proposition de Solution
Ajouter la ligne suivante dans /etc/dhcp/dhcpd.conf sur le serveur DHCP :

```plaintext
option domain-name-servers 192.168.0.1;
```

Il faut ensuite redémarrer le DHCP sur les serveurs et redemander une adresse ip pour le client.
Le ping de www.google.com fonctionne désormais.

### Illustrations

1) Capture d'écran d'un ping réussi avec l'adresse IP 8.8.8.8 et d'un ping échoué avec l'URL [www.google.com](http://www.google.com/) : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/a519714b-488f-44d4-be18-917ac76d2d68)

La commande ping avec l'IP fonctionne correctement tandis que la commande ping avec l'URL échoue, indiquant un problème DNS.

2) Capture d'écran de la commande dig sur le client1 avec l'IP du DNS : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/1c04f3b6-ab0f-41d7-a714-6fef352a7511)

La commande dig confirme une erreur dans la résolution du domaine [www.google.com](http://www.google.com/) .

3) Capture d'écran de la commande ifconfig sur le client1:

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/6adfbc48-c379-4a90-83d2-3778d3709bc8)

La commande ifconfig nous montre que le client n'a pas d'addresse ip.

4) Capture d'écran de Wireshark montrant l'absence d'information DNS dans la communication DHCP : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/5a62c77f-092f-4f2e-803f-a79eb30853b1)

Wireshark n'a pas détecté d'informations DNS dans la communication DHCP.

5) Ajout de l'option domain-name-servers dans le fichier de configuration du DHCP : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/ce7c8333-32ce-4b65-8aa5-009bd7ac8151)

6) Vérification du bon fonctionnement une fois le serveur DHCP redémarré : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/086c0af2-e9bc-4a12-8770-83796eaf35cf)

Le client parvient a joindre l'adresse [www.google.com](http://www.google.com/) correctement.

# Situation 2

## Outils Utilisés
- Les commandes de la situation 1.
- **nslookup:** Récupération de l'IP d'un site à partir d'une URL.
- **wireshark:** Capture des paquets DNS pour analyser les réponses.

## Symptôme Collecté
Accès à Internet fonctionnel, mais problème d'accès au site intranet ([www.formation.lab](http://www.formation.lab/)). Wireshark montre que le DNS ne renvoie pas le bon name server. 

## Raisonnement
Après avoir vérifié une requête ping de www.formation.lab, sur Wireshark, j'ai regardé le fichier de configuration du soa et j'ai remarqué qu'il n'y avait pas de zone formation.lab de configuré.
Le DNS n'est donc pas configuré pour la zone formation.lab. 
Il n'y a donc aucune réponse appropriée pour l'URL [www.formation.lab](http://www.formation.lab/). 

## Proposition de Solution
Modifier la configuration du resolver /etc/bind/resolv.conf :
- Ajouter la zone formation.lab.
- Rediriger les requêtes vers le SOA (192.168.0.2).

Il vaut ensuite redémmarer le resolver  et on peut désormais accéder à www.formation.lab depuis le Client.

## Illustrations
- Trace Wireshark qui montre que le DNS ne renvoie pas au bon name server: 

![Wireshark](https://github.com/4lex42/linux-cheatsheet/assets/147047219/d6df1666-2b26-47a5-9ae4-50c1412cce8d)

- Capture d'écran d'une requête nslookup www.formation.lab avant la résolution du problème : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/9026d2aa-a406-42db-a1f2-29007fbb6ee0)

- Modification du fichier /etc/bind/resolv.conf sur le resolver :
  ```plaintext
  zone "formation.lab" IN {
       type forward;
       forwarders { 192.168.0.2; };
       forward only;
  };
  ```
Ajout de la zone formation.lab et redirection vers le SOA.

- Capture d'écran d'un ping réussi depuis Client-1 vers l'intranet après avoir redémarré le resolver :

![Capture ping intranet](https://github.com/4lex42/linux-cheatsheet/assets/147047219/7c29bf4e-4823-4aec-99d6-db95cedca232)

Le ping réussi indique une résolution DNS correcte pour [www.formation.lab](http://www.formation.lab/).

# Situation 3

## Outils Utilisés
- Les commandes de la situation 1 & 2.
- **Wireshark:** Analyse des tentatives de démarrage infructueuses de la zone formation.lab.

## Symptôme Collecté
La zone formation.lab ne démarre pas correctement sur le serveur SOA.

## Raisonnement
J'ai remarqué des erreur lors du démmarage du serveur soa. J'ai donc lancé une trace Wireshark lors de la tentative de ping à soa.formation.lab et j'ai remarqué que le nom de domaine était "www.formation.lab.formation.lab". J'ai donc cherché dans le fichier de zone formation.lab du soa et y ai remarqué des points manquants.
Les erreurs dans le fichier de zone formation.lab : manque de point après le nom de domaine, ligne MX incorrecte, et absence de point après le NS du SOA. Ce point sert à indiquer à la zone que le domaine est terminé.

## Proposition de Solution
Corriger le fichier /etc/bind/formation.lab sur le serveur SOA :
- Ajouter le point après le nom de domaine.
- Ajouter le point après le NS du SOA (ex. @ IN NS soa.formation.lab.).
- Modifier la ligne @ IN MX 10 mail en @ IN MX 10 mail.formation.lab..

J'ai ensuite redémaré le soa et fait un ping à soa.formation.lab et ça fonctionnait.

## Illustrations
- Capture d'écran du message d'erreur lors du démarrage de la zone formation.lab : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/c3424013-bd3d-4017-b2da-cf6c90c9fd90)

  Message d'erreur indiquant un problème lors du démarrage de la zone.

- Trace Wireshark montrant le mauvais nom de domaine :

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/6eab3ca3-e0d0-4637-852e-d6cf4149b61d)

- Contenu du fichier de zone /etc/bind/formation.lab avant la correction :
  ```plaintext
  $ORIGIN formation.lab.
  $TTL 1d

  @       IN      SOA     soa.formation.lab       vvds.ephec.be. (
                  2001062501 ; serial
                  21600      ; refresh after 6 hours
                  3600       ; retry after 1 hour
                  604800     ; expire after 1 week
                  86400 )    ; minimum TTL of 1 day
  ;

  @       IN      NS      soa.formation.lab
  @       IN      MX      10      mail

  soa             IN      A       192.168.0.2
  resolver        IN      A       192.168.0.1
  dhcpd           IN      A       192.168.0.3
  www             IN      A       192.168.0.4
  mail            IN      A       192.168.0.5
  ```

Le fichier de zone avant les corrections, montrant les erreurs.

- Contenu après correction du fichier de zone :

```plaintext
$ORIGIN formation.lab.
$TTL 1d

@       IN      SOA     soa.formation.lab.       vvds.ephec.be. (
                2001062501 ; serial
                21600      ; refresh after 6 hours
                3600       ; retry after 1 hour
                604800     ; expire after 1 week
                86400 )    ; minimum TTL of 1 day
;

@       IN      NS      soa.formation.lab.
@       IN      MX      10      mail.formation.lab

soa             IN      A       192.168.0.2
resolver        IN      A       192.168.0.1
dhcpd           IN      A       192.168.0.3
www             IN      A       192.168.0.4
mail            IN      A       192.168.0.5
```

Le fichier de zone après les corrections, avec ajout des points manquants.

- Capture d'écran d'un ping réussi depuis Client-1 vers [www.formation.lab](http://www.formation.lab/) après avoir redémarré le SOA : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/d64ed540-306e-44a7-9677-fceb68aa2bd7)

Le ping réussi indique une résolution DNS correcte pour [www.formation.lab](http://www.formation.lab/).