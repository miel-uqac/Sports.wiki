# 10. Risques et questions ouvertes
 
## 10.1 Risques
 
Un risque est quelque chose qui **pourrait** mal tourner. Pour chacun, on note l'importance et ce qu'on prévoit de faire.
 
| # | Risque | Importance | Ce qu'on prévoit |
|---|---|---|---|
| R1 | **Un droit d'accès mal configuré** : un·e joueur·se voit les résultats d'une autre personne, ou un membre du staff voit une équipe qui n'est pas la sienne | Très élevée | Règles écrites dans une matrice, appliquées par le serveur, testées automatiquement (voir [document 5](05-comptes-et-droits.md)) |
| R2 | **Perte de données** parce qu'une équipe n'a pas fait de sauvegardes | Très élevée | Sauvegardes automatiques activées par défaut, guide de restauration, test de restauration demandé dans le guide |
| R3 | **Données personnelles mal protégées** par des équipes qui ne connaissent pas les règles | Élevée | Document de bonnes pratiques, texte d'information type, pas de champ santé dans les modèles fournis |
| R4 | **Installation trop difficile** pour d'autres équipes | Élevée | Installation en quelques commandes, guide testé par une personne extérieure |
| R5 | **PocketBase évolue** et casse la compatibilité entre deux versions | Moyenne | Version figée, lecture des notes de version avant chaque mise à jour, sauvegarde avant chaque mise à jour |
| R6 | **Changer de serveur plus tard** (Supabase) est plus long que prévu | Moyenne | Couche d'accès isolée, règles d'accès documentées à part, limites expliquées dans le [document 8](08-architecture-technique.md) |
| R7 | **La saisie est trop lourde** pour le staff, qui retourne à ses tableurs | Moyenne | Saisie en tableau, essais avec un vrai staff, écran adapté au téléphone |
| R8 | **Le travail en parallèle diverge** : les parties ne s'assemblent pas | Moyenne | Contrats fixés dès la semaine 2, parcours minimal complet en semaine 6, relectures croisées |
| R9 | **Le périmètre s'élargit** (alertes, IA, import, etc.) | Moyenne | Respect de la liste « hors v1 » ; les idées vont dans la section « plus tard » |
| R10 | **Équipe réduite** ou personne indisponible | Moyenne | Priorités claires : on sacrifie les fonctions « souhaitables » d'abord |
| R11 | **L'outil de graphiques choisi est trop complexe** | Faible à moyenne | Court essai comparatif au début, composants réutilisables |
| R12 | **Les calculs sont mal compris** par les utilisateur·rices | Faible | Infobulles explicatives, exemples de calcul |
 
## 10.2 Questions ouvertes
 
Les questions à trancher avant ou pendant le début du projet. Elles sont classées de la plus bloquante à la moins urgente.
 
### À trancher avant la fin de la semaine 2
 
| # | Question | Pourquoi c'est important |
|---|---|---|
| Q1 | **Quels tests exactement** pour le hockey et pour le volleyball (nom, unité, sens de lecture) ? | Détermine les modèles fournis et les écrans de saisie |
| Q2 | **Qui remplit les questionnaires** : les joueur·ses eux-mêmes, le staff, ou les deux ? Tous les joueur·ses auront-ils un compte, ou certains seront-ils saisis uniquement par le staff ? | Détermine les rôles et les écrans |
| Q3 | **Où héberger le prototype** (serveur de l'université, hébergement loué, autre) ? | Détermine l'installation et le coût |
| Q4 | **Quelle licence pour le code** : permissive (MIT, Apache-2.0) pour une réutilisation maximale, ou à réciprocité (AGPL-3.0) pour que les versions hébergées restent ouvertes ? Les règles de propriété intellectuelle de l'université s'appliquent-elles ? | Doit figurer dans le dépôt dès le début |
| Q5 | **Quelle pile technique** (langage, framework) et l'équipe est-elle à l'aise avec ? | Détermine les outils pendant 4 mois |
 
### À trancher pendant la construction
 
| # | Question | Pourquoi c'est important |
|---|---|---|
| Q6 | **Réglementation sur les données personnelles** : quelles règles s'appliquent à l'établissement (selon le pays ou la province) ? Qui est la personne responsable de la protection des données à consulter ? | Détermine le texte d'information type et les bonnes pratiques |
| Q7 | **Courriels** : veut-on exiger un service d'envoi de courriels, ou rester sans par défaut (comptes créés par l'administrateur·rice) ? | Détermine la simplicité de l'installation |
| Q8 | **Hébergement du code et nom du projet** : quelle organisation sur GitHub (ou équivalent) ? Quel nom final ? | Nécessaire avant la publication |
| Q9 | **Version de PocketBase** à retenir, selon son état à ce moment-là | Évite les mauvaises surprises |
| Q10 | **Données sensibles** : veut-on interdire explicitement les questions médicales dans la v1, ou les laisser aux équipes sous leur responsabilité ? | Décide du niveau de protection exigé |
 
### À garder pour plus tard
 
| # | Question |
|---|---|
| Q11 | Quand et comment ajouter la **comparaison à l'équipe** dans la vue du ou de la joueur·se, sans compromettre la confidentialité ? |
| Q12 | Quel **matériel de test** sera utilisé, et comment importer ses données (voir [présentation](01-presentation.md)) ? |
| Q13 | Faut-il un **adaptateur Supabase** réel, ou la couche d'accès suffit-elle comme préparation ? |
| Q14 | Comment adapter la plateforme à des **équipes de jeunes** (mineur·es) ? |
 