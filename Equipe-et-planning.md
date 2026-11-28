# Équipe et planning
 
Cette page décrit comment le **prototype** (v1) peut être réalisé en **4 mois** (environ 16 semaines) par **3 ou 4 personnes** qui travaillent en parallèle.
 
> **Objectif du prototype :** qu'il fonctionne correctement pour **une seule équipe**. Rien de plus. Si cela marche, c'est déjà une réussite ; le reste est dans les [idées pour plus tard](Presentation).
 
## 8.1 Répartition du travail
 
| Personne | Responsabilité principale | Ce qu'elle livre |
|---|---|---|
| **A. Questionnaires et saisie** | Affichage d'un questionnaire à partir de son fichier, séances, écrans de saisie (athlète et personnel) | Écran de questionnaire, gestion des séances, fichiers des 2 ou 3 questionnaires |
| **B. Tableaux de bord** | Écrans de visualisation et graphiques, accessibilité | Tableau de bord d'équipe, fiche athlète, composants graphiques |
| **C. Comptes, serveur et installation** | PocketBase, structure des données, règles d'accès, comptes et rôles, sauvegardes, guide d'installation | Serveur configuré, couche d'accès, pages de connexion et d'administration, tests de droits, guide d'installation |
| **D. Calculs et coordination** | Fonctions de calcul, intégration des parties, tests automatiques, revues de code, documentation d'ensemble | Dossier des calculs testé, chaîne de tests automatiques, démonstration finale |
 
> **Pourquoi regrouper calculs et coordination ?** Les calculs sont utilisés par les écrans et par les tests : la personne D se trouve naturellement au centre du travail de chaque personne.
>
> **Si l'équipe n'a que 3 personnes :** les calculs vont à la personne B (proche des graphiques) et la coordination est partagée entre A et C.
 
## 8.2 Façon de travailler
 
- **Se mettre d'accord d'abord sur les « contrats ».** Pendant les deux premières semaines : structure des données, fonctions de la couche d'accès, format des fichiers de questionnaires. Ensuite chaque personne avance sans attendre les autres.
- **Données fictives dès le premier jour**, grâce à l'adaptateur fictif.
- **Une première victoire vers la semaine 6** : se connecter, remplir un questionnaire et voir un graphique, même sommaire.
- **Modifications relues** par une autre personne avant d'être intégrées.
- **Rendez-vous réguliers** : un point court deux fois par semaine, une démonstration toutes les deux semaines.
- **« Terminé » veut dire :** relu, testé, documenté, utilisable.

## 8.3 Planning
 
| Semaines | Étape | Contenu | Jalon |
|---|---|---|---|
| **1 – 3** | Cadrage | Échange avec du vrai personnel, **choix des 2 ou 3 questionnaires et vérification des droits d'utilisation**, maquettes sur papier, choix des technologies, installation de PocketBase, structure des données, accords entre les parties | **J1 :** contrats validés |
| **4 – 6** | Construction (1) | Comptes et rôles, fiches des athlètes, affichage d'un questionnaire, saisie, premiers calculs et graphiques | **J2 :** première victoire (semaine 6) |
| **7 – 10** | Construction (2) | Règles d'accès complètes, séances, tableau de bord d'équipe, fiche des athlètes, deuxième et troisième questionnaires | **J3 :** toutes les fonctions « indispensables » présentes (semaine 10) |
| **11 – 14** | Finition | Fonctions « importantes » selon le temps, accessibilité, performance, essais avec du personnel réel (données fictives), guide testé par une personne extérieure | **J4 :** prototype complet (semaine 14) |
| **15 – 16** | Livraison | Corrections, documentation, démonstration, publication du dépôt | **J5 :** livraison |
 
## 8.4 Critères de réussite du prototype
 
Le prototype est réussi si :
 
- la personne administratrice **crée des comptes et des fiches d'athlètes** sans toucher au code ;
- l'athlète **remplit un questionnaire** et voit ses résultats, mais **jamais** ceux des autres (test automatique) ;
- le personne consulte le **tableau de bord de l'équipe** et la **fiche des athlètes** ;
- les questionnaires s'affichent **fidèlement** et leurs scores sont calculés selon la méthode officielle (vérifié sur des exemples) ;
- une **personne extérieure installe la plateforme en moins de 2 heures** en suivant le guide ;
- les **sauvegardes** fonctionnent et leur restauration est documentée ;
- tous les accès au serveur passent par **un seul dossier du code** (voir [Architecture technique](Architecture-technique), ARC1).