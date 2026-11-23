# 6. Installation et maintenance
 
Il n'y a **pas de service central** : chaque équipe qui veut utiliser la plateforme l'installe sur son propre serveur et s'en occupe. Cette partie décrit ce que le projet doit fournir pour que ce soit **faisable par des personnes qui ne sont pas expertes en informatique**.
 
## 6.1 Ce dont une équipe a besoin
 
| Élément | Explication |
|---|---|
| **Un petit serveur** | Un serveur loué à bas coût, un serveur de l'université ou un petit ordinateur dédié. La plateforme est légère. |
| **Un nom de domaine** (recommandé) | Une adresse web (par exemple `suivi.monequipe.ca`) pour y accéder en sécurité. |
| **Quelqu'un pour l'installer** | Une personne à l'aise avec une ligne de commande basique, en suivant le guide. |
| **Du temps pour l'entretien** | Mises à jour et vérification des sauvegardes : quelques minutes par mois. |
 
## 6.2 Ce que le projet doit fournir
 
| Réf. | Exigence | Priorité |
|---|---|---|
| I1 | Un **guide d'installation pas à pas**, en français et en anglais, avec des captures d'écran | Indispensable |
| I2 | Une **installation en quelques commandes** (démarrage avec un seul fichier de configuration, par exemple Docker Compose) | Indispensable |
| I3 | Un guide de mise en place d'une **connexion sécurisée** (HTTPS) | Indispensable |
| I4 | La création du **premier compte administrateur·rice** pendant l'installation | Indispensable |
| I5 | Des **sauvegardes automatiques** activées par défaut, et un guide pour **restaurer** une sauvegarde | Indispensable |
| I6 | Un guide de **mise à jour** de la plateforme et du serveur, avec la marche à suivre en cas de problème | Indispensable |
| I7 | Un **jeu de données fictives** facultatif, pour essayer la plateforme avant de l'utiliser pour de vrai | Important |
| I8 | Un guide de **mise en route** pour la personne administratrice : créer une équipe, importer un modèle, inviter les gens | Important |
| I9 | Une liste de **bonnes pratiques de protection des données** à lire avant d'utiliser la plateforme (voir [document 7](07-qualite-securite-donnees.md)) | Indispensable |
| I10 | Un guide de **dépannage** (questions fréquentes) | Important |
| I11 | Un guide « **adapter la plateforme à un autre sport** » | Important |
| I12 | Un guide pour **contribuer** au projet (pour les personnes qui veulent l'améliorer) | Important |
 
## 6.3 Principes de maintenance
 
- **Peu de pièces.** Un seul programme à faire tourner pour le serveur. Moins de pièces, moins de pannes.
- **Versions figées.** L'installation indique une version précise du serveur ; on ne met à jour qu'en suivant le guide, jamais « automatiquement ».
- **Sauvegardes testées.** Une sauvegarde qu'on n'a jamais restaurée n'est pas fiable. Le guide demande de tester la restauration au moins une fois.
- **Données hors du programme.** Les données sont dans un dossier séparé du programme, pour pouvoir mettre à jour le programme sans risquer de les perdre.
## 6.4 Ce qui reste à la charge de chaque équipe
 
Le projet fournit le logiciel et le guide ; **chaque équipe est responsable de son installation** :
 
- sécurité du serveur et mises à jour ;
- sauvegardes et leur conservation ;
- respect des règles de protection des données applicables à son établissement ;
- information et consentement des joueur·ses.
Ces responsabilités sont rappelées clairement dans la documentation et dans le fichier de licence du projet.
 
---
 
[← Comptes et droits](05-comptes-et-droits.md) · [Retour à l'accueil](README.md) · [Suivant : Qualité, sécurité et données →](07-qualite-securite-donnees.md)