# linux wiki
Ma cheatsheet wiki sur linux

# Gestion des fichiers et des répertoires
```ls``` : Liste les fichiers et répertoires du répertoire courant.

```pwd``` : Affiche le chemin absolu du répertoire courant.

```cd un/chemin/``` : Change de répertoire. Par exemple, cd /dossier vous déplace dans le dossier spécifié.

```touch fichier1``` : Crée un nouveau fichier vide. Par exemple, touch fichier.txt.

```mkdir répertoire``` : Crée un nouveau répertoire. Par exemple, mkdir dossier.

```cp fichier répertoire``` : Copie des fichiers ou des répertoires. Par exemple, cp fichier.txt dossier/.

```mv fichier répertoire``` : Déplace ou renomme des fichiers ou des répertoires. Par exemple, mv ancien_nom.txt nouveau_nom.txt.

```rm fichier``` : Supprime des fichiers ou des répertoires. Attention, cela supprime définitivement les fichiers. Utilisez avec précaution.


# Gestion des utilisateurs et des autorisations
```who``` : Affiche les utilisateurs connectés.

```whoami``` : Affiche le nom de l'utilisateur courant.

```adduser``` : Ajoute un nouvel utilisateur.

```passwd``` : Change le mot de passe de l'utilisateur courant.

```chmod``` : Modifie les autorisations des fichiers. Par exemple, chmod +x script.sh donne l'autorisation d'exécution à un script.


# Gestion des paquets et des mises à jour
```apt-get``` : Gestionnaire de paquets pour les distributions basées sur Debian (comme Ubuntu). Par exemple, sudo apt-get update met à jour la liste des paquets disponibles.

```yum``` : Gestionnaire de paquets pour les distributions basées sur Red Hat (comme CentOS).


# Opérations sur les fichiers texte
```cat fichier``` : Affiche le contenu d'un fichier. Par exemple, cat fichier.txt.

```head fichier``` : Affiche les premières lignes d'un fichier.

```tail fichier``` : Affiche les dernières lignes d'un fichier.

```grep fichier``` : Recherche un motif dans un fichier. Par exemple, grep motif fichier.txt.


# Réseau
```ifconfig``` : Affiche les informations sur les interfaces réseau.

```ping``` : Envoie des paquets ICMP à une adresse IP pour vérifier la connectivité réseau.

```netstat``` : Affiche les connexions réseau, les tables de routage, etc.

```ssh``` : Se connecte à un autre ordinateur via SSH (Secure Shell).
