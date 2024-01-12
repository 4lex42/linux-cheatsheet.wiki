# Rapport de Troubleshooting WEB (avec Apache2)

**Étudiant :**
- LAROY ALEX

**Date :**
- 12/01/2024

**Classe :**
- 2TL1

## Situation 1

**Outils Utilisés:**
- `netstat -nltp`: Vérification du port d'écoute d'Apache2.
- `wireshark`: Analyse des paquets pour comprendre le problème.
- `links`: Teste l'accessibilité au site www.formation.lab.

**Symptôme Collecté:**
Client-1 ne peut plus accéder à sa page www.formation.lab.

**Explication du Bug:**
J'ai d'abord trouvé que les modules mpm_prefork et authz_core n'étaient pas activés lorsque j'ai essayé de démarrer le serveur www. J'ai donc créer le dossier mod-enabled et ai activé les modules grâce aux commandes a2enmod mpm_prefork et a2enmod authz_core. 
J'ai ensuite démarré le serveur apache et utilisé la commande links http://www.woodytoys.lab depuis le poste client pour vérifier si cela fonctionnait et ça ne fonctionnait pas.
J'ai ouvert une trace Wireshark lors du links pour et j'ai remarqué qu'il écoutait bien sur le port 80 mais j'ai quand même voulu vérifier grâce à netstat - nltp. Ainsi, j'ai remarqué que le port d'écoute d'Apache2 était incorrect.

**Étapes de Résolution:**
1. Activation des modules avec `a2enmod mpm_prefork` et `a2enmod authz_core`.
2. Utilisation de `netstat -nltp` pour identifier le port d'écoute.
3. Modification de `apache2.conf` sur le serveur web "www" pour changer le port à 80.

**Configuration Apache2 Initiale:**
```apache
Listen 8080
ServerName www.formation.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```

**Configuration Apache2 Modifiée:**


```apache
Listen 80
ServerName www.formation.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```

**Résultat:**
Client-1 peut accéder à sa page via le port standard 80.

**Illustrations:**
- Capture d'écran de l'erreur au démarrage du serveur www parce que les modules mpm_prefork et authz_core n'étaient pas activés :

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/6e5bf9a8-def5-46b6-9420-5d61ce983113)

- Capture d'écran des commandes `a2enmod` pour activer les modules nécessaires : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/91c3f723-d0c0-435d-a0cd-fc298befe990)

  Activation des modules nécessaires.

- Capture d'une trace Wireshark où on voit que le serveur apache écoute sur le port 80 même si il écoute en réalité sur le port 8080 :

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/2d464400-be51-46c1-ab48-4981f5ecc34c)

- Capture d'écran de la commande `netstat -nltp` montrant le port d'écoute initial d'Apache2 : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/d4a5ad48-b298-49f5-966c-3173d6437ec4)

  Le port d'écoute initial est sur 8080.
- Capture d'écran d'un `links` réussi avec l'adresse [http://www.formation.lab/](http://www.formation.lab/) sans spécifier la page (Après avoir modifié la configuration de Apache2 et installé le module `a2enmod dir` puis redémarré le serveur Apache) : 

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/1a2e1c2f-c9f5-4975-b4ad-6db25c5a2d0c)
![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/1913197a-bc86-43a8-a4df-ba7cbddd7ee1)

  La commande links affiche avec succès le contenu de index.html.

## Situation 2

**Outils Utilisés:**
- `netstat -nltp`: Vérification du port d'écoute d'Apache2.

**Symptôme Collecté:**
La page d'accueil du site web interne de l'entreprise n'est plus accessible depuis [www.formation.lab](http://www.formation.lab/) ou 192.168.0.4. Le site reste accessible via 192.168.0.4/index.html.

**Explication du Bug:**
J'ai d'abord trouvé que les modules mpm_prefork et authz_core n'étaient pas activés lorsque j'ai essayé de démarrer le serveur www. J'ai donc créer le dossier mod-enabled et ai activé les modules grâce aux commandes a2enmod mpm_prefork et a2enmod authz_core. 
J'ai ensuite démarré le serveur apache et utilisé la commande links http://www.woodytoys.lab depuis le poste client pour vérifier si cela fonctionnait et ça ne fonctionnait pas.
J'ai ouvert une trace Wireshark lors du links pour et j'ai remarqué qu'il écoutait bien sur le port 80 mais j'ai quand même voulu vérifier grâce à netstat - nltp. Ainsi, j'ai remarqué que le port d'écoute d'Apache2 était incorrect.

Problème d'accès à la page d'accueil du site web interne depuis des liens spécifiques.

**Étapes de Résolution:**
1. Activation des modules avec `a2enmod mpm_prefork` et `a2enmod authz_core`.
2. Utilisation de `netstat -nltp` pour identifier le port d'écoute.
3. Modification du fichier de configuration Apache2 sur le serveur web "www" pour permettre l'accès au fichier sans utiliser `/index.html` dans les liens.

**Configuration Apache2 Initiale:**
```apache
Listen 80
ServerName www.formation.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
LogLevel debug

```

**Configuration Apache2 Modifiée:**

```apache
Listen 80
ServerName www.formation.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
LogLevel debug

DocumentRoot /var/www/html

<Directory /var/www/html>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
    DirectoryIndex index.html
</Directory>

```

**Résultat**

La page d'accueil du site web interne de l'entreprise est maintenant accessible sans utiliser `/index.html` dans les liens.

**Illustrations**

- Capture d'écran de l'erreur au démarrage du serveur www parce que les modules mpm_prefork et authz_core n'étaient pas activés :

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/6e5bf9a8-def5-46b6-9420-5d61ce983113)

- Capture d'écran des commandes `a2enmod` pour activer les modules nécessaires

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/3b0df898-b837-4503-a841-4dfbace12363)

  Activation des modules nécessaires

- Capture d'une trace Wireshark où on voit que le serveur apache écoute sur le port 80 même si il écoute en réalité sur le port 8080 :

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/2d464400-be51-46c1-ab48-4981f5ecc34c)

- Capture d'écran de la commande `netstat -nltp` montrant le port d'écoute initial d'Apache2

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/0964c3b7-3734-4996-9e3b-cdcdd6688cd3)

  Le port d'écoute initial est bien sur 80.

- Capture d'écran d'un `links` réussi avec l'adresse [http://www.formation.lab/](http://www.formation.lab/) sans spécifier la page (Après avoir modifié la configuration de Apache2 et installé le module `a2enmod dir` puis redémarré le serveur Apache)

![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/cab88ef3-a27f-4d14-8699-be6336cf510e)
![image](https://github.com/4lex42/linux-cheatsheet/assets/147047219/6dd323a2-8b33-4f62-a5d1-8bd21360fc77)

  La commande `links` affiche avec succès le contenu de `index.html`.
