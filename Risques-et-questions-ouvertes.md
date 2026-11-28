# 9. Risques et questions ouvertes
 
## 9.1 Risques
 
Un risque est quelque chose qui **pourrait** mal tourner. Pour chacun, on note l'importance et ce qu'on prévoit de faire.
 
| Réf. | Risque | Importance | Ce qu'on prévoit |
|---|---|---|---|
| RIS1 | **Un droit d'accès mal configuré** : l'athlète voit les résultats d'autres athlètes | Très élevée | Matrice de droits, règles appliquées par le serveur, tests automatiques (voir [Personnes utilisatrices et droits](Personnes-et-droits)) |
| RIS2 | **Perte de données** parce qu'une équipe n'a pas fait de sauvegardes | Très élevée | Sauvegardes automatiques par défaut, guide de restauration à tester |
| RIS3 | **Données personnelles mal protégées** par des équipes qui ne connaissent pas les règles | Élevée | Document de bonnes pratiques, texte d'information type, pas de question médicale détaillée |
| RIS4 | **Droits d'utilisation ou validation en français** d'un questionnaire non vérifiés | Élevée | Vérifier dès la semaine 1, avant tout développement ; garder uniquement des questionnaires clairement utilisables |
| RIS5 | **Installation trop difficile** pour d'autres équipes | Élevée | Installation en quelques commandes, guide testé par une personne extérieure |
| RIS6 | **Le projet devient trop ambitieux** et décourage l'équipe | Moyenne | Périmètre réduit (une équipe, un sport, questionnaires fixes), première victoire en semaine 6, idées reportées notées à part |
| RIS7 | **PocketBase évolue** et casse la compatibilité entre deux versions | Moyenne | Version figée, lecture des notes de version, sauvegarde avant chaque mise à jour |
| RIS8 | **Le travail en parallèle diverge** : les parties ne s'assemblent pas | Moyenne | Accords fixés dès la semaine 2 et 3, relectures croisées |
| RIS9 | **Équipe réduite** ou personne indisponible | Moyenne | Priorités claires : on sacrifie les « souhaitables » d'abord |
| RIS10 | **Changer de serveur plus tard** est plus long que prévu | Moyenne | Couche d'accès isolée, règles d'accès documentées à part (voir [Architecture technique](Architecture-technique)) |
 
## 9.2 Questions ouvertes
 
Classées de la plus urgente à la moins urgente.
 
### À trancher avant la fin de la semaine 3
 
| Réf. | Question | Pourquoi c'est important |
|---|---|---|
| QO1 | **Quels sont les 2 ou 3 questionnaires** ? Pour chacun : validé, version française validée, droit d'utilisation, durée, absence de question médicale détaillée | Détermine le contenu de la v1 et le risque RIS4 |
| QO2 | **Qui remplit les questionnaires** : les athlètes, le personnel, ou les deux ? Les athlètes auront un compte ? | Détermine les rôles et les écrans |
| QO3 | **Où héberger le prototype** (serveur de l'université, hébergement loué, autre) ? | Détermine l'installation et le coût |
| QO4 | **Quelle licence pour le code** : permissive (MIT, Apache-2.0) ou à réciprocité (AGPL-3.0) ? Les règles de propriété intellectuelle de l'université s'appliquent-elles ? | Doit figurer dans le dépôt dès le début |
| QO5 | **Quelle pile technique** (langage, framework), et l'équipe est-elle à l'aise avec ? | Détermine les outils pendant 4 mois |
 
### À trancher pendant la construction
 
| Réf. | Question | Pourquoi c'est important |
|---|---|---|
| QO6 | **Quelles règles sur les données personnelles** s'appliquent à l'établissement, et qui est la personne responsable à consulter ? | Détermine le texte d'information type et les bonnes pratiques |
| QO7 | **Courriels** : exige-t-on un service d'envoi, ou reste-t-on sans par défaut ? | Détermine la simplicité de l'installation |
| QO8 | **Nom du projet et organisation sur GitHub (ou équivalent) ** | Nécessaire avant la publication |
| QO9 | **Quelle version de PocketBase** retenir, selon son état à ce moment-là ? | Évite les mauvaises surprises |
 
### À garder pour plus tard
 
| Réf. | Question |
|---|---|
| QO10 | Comment ajouter la **comparaison avec l'équipe** dans la vue des athlètes sans compromettre la confidentialité ? |
| QO11 | Faut-il un jour permettre de **créer des questionnaires**, et avec quelles garanties de validité ? |
| QO12 | Comment passer à **plusieurs équipes ou plusieurs sports** dans une même installation ? |