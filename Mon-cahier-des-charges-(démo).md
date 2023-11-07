# Cahier des charges

# Contexte

Mme Géraldine Durant, une développeuse fullstack avec plus de 10 ans d'expérience, exerce ses compétences dans le développement, le déploiement et la maintenance de sites web destinés à de petites et très petites entreprises. Cependant, elle se trouve confrontée à des difficultés pour gérer efficacement cette tâche, en raison d'une gestion peu centralisée des hébergements de ses nombreux sites web, ce qui la pousse à chercher une solution. Par manque de temps, elle envisage de concrétiser sa prestation à l'aide des services de sous-traitance de M. Alex Laroy.

# Objectif

Le produit doit prendre la forme d'une plateforme constamment accessible à la cliente, lui permettant de gérer tous les sites sur lesquels elle travaille. Cette plateforme doit inclure des outils de débogage pour détecter et signaler les erreurs éventuelles affectant ses sites. La demande concerne uniquement le développement de la plateforme, tandis que sa maintenance sera gérée directement par la cliente.

# Utilisateur

Seul la cliente, Mme Géraldine Durant, une développeuse aguerrie, utilisera le site.

# Exigences Fonctionnelle

   1. Dashboard
      -Présenter une liste complète des sites web.

      -Inclure des indicateurs de l'état de chaque site (accessibilité, fonctionnement, performances).

      -Offrir la capacité d'identifier les sites nécessitant une surveillance ou une attention spéciale.

   2. Indicateur de performance

      -Évaluer les durées de chargement des pages.

      -Détecter les erreurs HTTP.

      -Vérifier l'état du serveur et la connectivité IP.

   3. Notification
      
      -En cas d'incident sur l'un des sites, l'utilisateur doit recevoir une notification par e-mail ou SMS indiquant le type d'erreur et le site concerné, directement sur son poste de travail principal.

   4. Interface en ligne de commande

       -Offrir la possibilité d'examiner un site particulier à travers une interface en ligne de commande.

       -Intégrer des fonctionnalités spécifiques en ligne de commande.

   5. Configuration du site

       -Définir les tests à configurer en fonction du type de site.

       -Préciser les indicateurs à surveiller pour chaque type de site.

       -Établir les informations à enregistrer dans l'historique de performance et de disponibilité.

# Contraintes

       -La cliente demande que le site soit développé en Python, son outil de travail principal, afin de faciliter les maintenances.

       -La cliente préfère que l'interface de débogage soit présentée sous forme de lignes de code.

# Exigences non fonctionnelle

       -L'activation des notifications en dehors des heures de travail est déterminée par les préférences de l'utilisateur via un menu de paramétrage.

# Enveloppe budgétaire

Le prestataire et le client sont parvenus à un accord sur un budget de 30 heures de développement à un taux horaire de 100 euros hors taxes (HTVA), ce qui équivaut à 3 000 euros au total. L'évolution du projet ainsi que l'utilisation de cette enveloppe budgétaire seront surveillées, et le périmètre du produit sera adapté en conséquence.

# Planification

Le projet est planifié sur une durée de 8 semaines, avec des itérations de 2 semaines. À la fin de chaque itération, une démonstration de l'état d'avancement sera effectuée chaque semaines paires. En fonction de ces démonstrations, des ajustements seront apportés aux demandes du projet.

# Prototype

La première itération, qui servira de MVP, consistera en la création d'un script en console. Ce script prendra en entrée une liste de noms d'hôtes ou d'adresses IP et vérifiera leur joignabilité via l'adresse IP.