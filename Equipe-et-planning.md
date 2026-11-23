# Équipe et planning
 
Ce document décrit comment le **prototype** peut être réalisé en **4 mois** (environ 16 semaines) par **3 ou 4 personnes** qui travaillent en parallèle.
 
## 9.1 Répartition du travail
 
| Personne | Responsabilité principale | Ce qu'elle livre |
|---|---|---|
| **A. Tests et saisie** | Création de tests et de questionnaires, séances, écrans de saisie (joueur·se et staff), modèles hockey et volleyball | Écrans de création de tests, de saisie individuelle et en tableau, fichiers de modèles |
| **B. Tableaux de bord** | Écrans de visualisation et graphiques, accessibilité, interface bilingue | Tableau de bord d'équipe, fiche joueur·se, composants graphiques |
| **C. Comptes, serveur et installation** | Installation de PocketBase, structure des données, règles d'accès, comptes et rôles, sauvegardes, guide d'installation | Serveur configuré, couche d'accès, pages de connexion et d'administration, tests de droits, guide d'installation |
| **D. Calculs et coordination** | Fonctions de calcul, intégration des parties, tests automatiques, revues de code, documentation d'ensemble | Dossier des calculs testé, chaîne de tests automatiques, démonstration finale |
 
> **Pourquoi regrouper calculs et coordination ?** Les calculs sont utilisés par les écrans de tableaux de bord et par les tests : la personne D se trouve naturellement au centre du travail de chacun·e.
>
> **Si l'équipe n'a que 3 personnes :** la personne D n'existe pas ; les calculs vont à la personne B (proche des graphiques) et la coordination est partagée entre A et C.
 
## 9.2 Façon de travailler
 
- **Se mettre d'accord d'abord sur les « contrats ».** Pendant les deux premières semaines, l'équipe fixe : la structure des données, les fonctions de la couche d'accès, le format des modèles de tests. Ensuite, chacun·e travaille sans attendre les autres.
- **Des données fictives dès le premier jour.** Avec l'adaptateur fictif (voir [architecture](08-architecture-technique.md)), les personnes A, B et D peuvent travailler sans serveur.
- **Un parcours minimal complet tôt.** Vers la semaine 6, un premier parcours « se connecter → créer un test → saisir un résultat → voir un graphique » doit fonctionner, même sommairement.
- **Modifications relues.** Chaque modification du code est relue par une autre personne avant d'être intégrée.
- **Rendez-vous réguliers.** Un point court deux fois par semaine ; une démonstration à la fin de chaque période de deux semaines ; une courte rétrospective.
- **« Terminé » veut dire :** relu, testé, traduit en français et en anglais, utilisable au clavier, documenté.
## 9.3 Planning
 
| Semaines | Étape | Contenu | Jalon |
|---|---|---|---|
| **1 – 2** | Cadrage | Échanges avec un staff réel, maquettes sur papier des deux écrans principaux, choix des technologies, installation de PocketBase, structure des données, contrats entre les parties, dépôt et tests automatiques | **J1 :** contrats validés |
| **3 – 6** | Construction (1) | Comptes et rôles, création de tests, premiers écrans de saisie, premiers calculs, premiers graphiques, adaptateur fictif | **J2 :** parcours minimal complet (semaine 6) |
| **7 – 10** | Construction (2) | Règles d'accès complètes, saisie en tableau, tableau de bord d'équipe, fiche joueur·se, modèles hockey et volleyball, traductions | **J3 :** toutes les fonctions « indispensables » présentes (semaine 10) |
| **11 – 14** | Finition | Fonctions « importantes » selon le temps disponible, accessibilité, performance, essais avec un staff réel (données fictives), guide d'installation testé par une personne extérieure | **J4 :** prototype complet (semaine 14) |
| **15 – 16** | Livraison | Corrections, documentation, démonstration, publication propre du dépôt | **J5 :** livraison |
 
## 9.4 Critères de réussite du prototype
 
Le prototype est réussi si :
 
- une personne administratrice **crée une équipe, invite un·e entraîneur·euse et des joueur·ses** sans modifier le code ;
- un·e joueur·se **remplit un questionnaire** et voit ses résultats, mais **jamais** ceux des autres (test automatique) ;
- un·e entraîneur·euse **saisit les résultats de 20 joueur·ses en moins de 10 minutes** et consulte le tableau de bord correspondant ;
- le tableau de bord fonctionne **pour le hockey et pour le volleyball**, en changeant seulement les modèles de tests ;
- une **personne extérieure à l'équipe installe la plateforme en moins de 2 heures** en suivant le guide ;
- l'interface est **entièrement disponible en français et en anglais** ;
- les **sauvegardes** fonctionnent et un guide explique leur restauration ;
- tout l'accès au serveur passe par **un seul dossier du code** (vérification de la remplaçabilité, voir [architecture](08-architecture-technique.md)).
## 9.5 Mesures de succès à plus long terme
 
- Retours d'un staff pilote sur la clarté des tableaux de bord.
- Nombre d'équipes qui installent la plateforme par elles-mêmes.
- Temps nécessaire pour ajouter un nouveau sport (objectif : moins d'une journée).
- Nombre de personnes qui contribuent au code après la livraison.