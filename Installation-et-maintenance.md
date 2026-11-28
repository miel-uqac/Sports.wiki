# Installation et maintenance
 
Il n'y a **pas de service central** : chaque équipe installe la plateforme sur son propre serveur et s'en occupe. Cette page décrit ce que le projet doit fournir pour que ce soit **faisable par des personnes qui ne sont pas expertes en informatique**.
 
## 5.1 Ce dont une équipe a besoin
 
| Élément | Explication |
|---|---|
| **Un petit serveur** | Un serveur loué à bas coût, un serveur de l'université ou un petit ordinateur dédié. La plateforme est légère. |
| **Un nom de domaine** (recommandé) | Une adresse web (par exemple `suivi.monequipe.ca`) pour y accéder en sécurité. |
| **Une personne pour l'installer** | Une personne à l'aise avec une ligne de commande basique, en suivant le guide. |
| **Un peu de temps d'entretien** | Mises à jour et vérification des sauvegardes : quelques minutes par mois. |
 
## 5.2 Ce que le projet doit fournir
 
| Réf. | Exigence | Priorité |
|---|---|---|
| INS1 | Un **guide d'installation pas à pas** en français, avec des captures d'écran | Indispensable |
| INS2 | Une **installation en quelques commandes** (un seul fichier de configuration, par exemple Docker Compose) | Indispensable |
| INS3 | Un guide de mise en place de la **connexion sécurisée** (HTTPS) | Indispensable |
| INS4 | À l'installation : création du **premier compte personne administratrice** et choix du **nom de l'équipe** et du **sport** | Indispensable |
| INS5 | **Sauvegardes automatiques** activées par défaut, et un guide pour les **restaurer** | Indispensable |
| INS6 | Un guide de **mise à jour**, avec la marche à suivre en cas de problème | Indispensable |
| INS7 | Un document de **bonnes pratiques de protection des données** à lire avant de commencer (voir [Qualité, sécurité et données](Qualite-securite-et-donnees)) | Indispensable |
| INS8 | Un **jeu de données fictives** facultatif pour essayer la plateforme avant de s'en servir | Important |
| INS9 | Un guide de **dépannage** (questions fréquentes) | Important |
| INS10 | Un guide pour **contribuer** au projet | Important |
 
## 5.3 Principes de maintenance
 
- **Peu de pièces** : un seul programme à faire tourner pour le serveur.
- **Versions figées** : l'installation indique une version précise du serveur ; on ne met à jour qu'en suivant le guide, jamais automatiquement.
- **Sauvegardes testées** : une sauvegarde jamais restaurée n'est pas fiable. Le guide demande de tester une restauration au moins une fois.
- **Données séparées du programme** : elles sont dans un dossier à part, pour mettre à jour le programme sans risquer de les perdre.

## 5.4 Ce qui reste à la charge de chaque équipe
 
Le projet fournit le logiciel et le guide ; **chaque équipe est responsable de son installation** : sécurité du serveur, mises à jour, sauvegardes, respect des règles de protection des données de son établissement et information des athlètes. Ces responsabilités sont rappelées dans la documentation et dans le fichier de licence.