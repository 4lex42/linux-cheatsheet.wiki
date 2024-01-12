# Rapport de Troubleshooting WEB (avec Apache2)

**Étudiant :**
- LAROY ALEX

**Classe :**
- 2TL1

## Situation 1

**Outils Utilisés:**
- `netstat -nltp`: Vérification du port d'écoute d'Apache2.
- `wireshark`: Analyse des paquets pour comprendre le problème.

**Symptôme Collecté:**
Client-1 ne peut plus accéder à sa page. Netstat montre qu'Apache2 écoute sur le port 8080. Correction attendue pour le port standard 80.

**Explication du Bug:**
Port d'écoute d'Apache2 incorrect.

**Étapes de Résolution:**
1. Utilisation de `netstat -nltp` pour identifier le port d'écoute.
2. Activation des modules avec `a2enmod mpm_prefork` et `a2enmod authz_core`.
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

Configuration Apache2 Modifiée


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

**Résultat:**
Client-1 peut accéder à sa page via le port standard 80.

**Illustrations:**
- Capture d'écran des commandes `a2enmod` pour activer les modules nécessaires : [Capture ping IP](lien_vers_capture)
- Activation des modules nécessaires.
- Capture d'écran de la commande `netstat -nltp` montrant le port d'écoute initial d'Apache2 : [Capture netstat](lien_vers_capture)
- Le port d'écoute initial est sur 8080.
- Capture d'écran d'un `links` réussi avec l'adresse [http://www.formation.lab/](http://www.formation.lab/) sans spécifier la page (Après avoir modifié la configuration de Apache2 et installé le module `a2enmod dir` puis redémarré le serveur Apache) : [Capture links](lien_vers_capture) [Capture links html](lien_vers_capture)

## Situation 2

**Outils Utilisés:**
- `netstat -nltp`: Vérification du port d'écoute d'Apache2.

**Symptôme Collecté:**
La page d'accueil du site web interne de l'entreprise n'est plus accessible depuis [www.formation.lab](http://www.formation.lab/) ou 192.168.0.4. Le site reste accessible via 192.168.0.4/index.html.

**Explication du Bug:**
Problème d'accès à la page d'accueil du site web interne depuis des liens spécifiques.

**Étapes de Résolution:**
1. Utilisation de `netstat -nltp` pour identifier le port d'écoute.
2. Activation des modules avec `a2enmod mpm_prefork` et `a2enmod authz_core`.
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

Configuration Apache2 Modifiée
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

** Résultat **

La page d'accueil du site web interne de l'entreprise est maintenant accessible sans utiliser `/index.html` dans les liens.

** Illustrations **

- Capture d'écran des commandes `a2enmod` pour activer les modules nécessaires
![Capture ping IP](lien_vers_capture)

- Activation des modules nécessaires
![Activation des modules nécessaires](lien_vers_capture)

- Capture d'écran de la commande `netstat -nltp` montrant le port d'écoute initial d'Apache2
![Capture netstat](lien_vers_capture)

Le port d'écoute initial est bien sur 80.

- Capture d'écran d'un `links` réussi avec l'adresse [http://www.formation.lab/](http://www.formation.lab/) sans spécifier la page (Après avoir modifié la configuration de Apache2 et installé le module `a2enmod dir` puis redémarré le serveur Apache)
![Capture links](lien_vers_capture)
![Capture links html](lien_vers_capture)

La commande `links` affiche avec succès le contenu de `index.html`.
