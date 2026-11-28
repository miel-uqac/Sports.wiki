# 1. Présentation du projet
 
## 1.1 Pourquoi ce projet ?
 
Dans les équipes sportives universitaires, les athlètes remplissent régulièrement des **questionnaires** (bien-être, fatigue, effort perçu...). Les réponses se retrouvent souvent dans des tableurs, sur papier ou dans plusieurs outils différents. Résultat : le personnel d'entraînement a du mal à **retrouver, comparer et suivre l'évolution** de leurs athlètes.
 
## 1.2 Ce que le projet apporte
 
Une plateforme web unique qui permet de :
 
- **enregistrer** les réponses à des questionnaires standardisés ;
- **visualiser** les résultats sous forme de tableaux de bord clairs ;
- **suivre** l'évolution d'une personne ou de l'équipe dans le temps ;
- **contrôler qui voit quoi**, pour protéger les informations de chaque personne.

## 1.3 Principes directeurs
 
Ces principes servent d'arbitre chaque fois qu'un choix est discuté.
 
| Principe | Ce que cela veut dire |
|---|---|
| **Simple** | Peu de fonctions, mais bien faites. Quand deux idées s'opposent, on choisit la plus simple. |
| **Un pas à la fois** | D'abord une plateforme qui fonctionne pour **une seule équipe et un seul sport à la fois**. Le reste viendra ensuite. |
| **Fiable** | Les questionnaires sont standardisés et validés ; personne ne peut les modifier, ce qui garantit des résultats comparables. |
| **Léger à héberger** | Un seul petit serveur suffit. Pas de service compliqué à surveiller. |
| **Autonome** | Chaque équipe installe et gère sa propre copie, sans dépendre d'un service central. |
| **Ouvert** | Le code est public et réutilisable par d'autres équipes. |
| **Remplaçable** | Le programme est organisé pour que l'outil de gestion des comptes et des données puisse être changé plus tard sans tout refaire. |
 
## 1.4 Ce que fait la première version (v1)
 
- **2 ou 3 questionnaires** standardisés et validés, fournis avec la plateforme et non modifiables.
- **Séances** : on choisit une date et un questionnaire, à tout moment.
- **Enregistrement des réponses**, par les athlètes ou par le personnel.
- **Tableau de bord d'équipe** et **fiche de chaque athlète**, avec des calculs simples (moyenne, évolution...).
- **Comptes et droits d'accès** (personne administratrice, personnel et athlète).
- **Interface en français**.
- **Guide d'installation** pour qu'une équipe installe sa propre copie.

> **Choix de simplification :** une installation correspond à **une équipe et un sport**. Le sport (hockey ou volleyball) est choisi à l'installation.
 
## 1.5 Pour qui ?
 
- **Au départ :** une équipe universitaire de hockey ou de volleyball.
- **Ensuite :** toute équipe (amateur, jeunes, autres sports) qui veut installer sa propre copie.
- **Taille :** une installation est pensée pour **quelques dizaines de personnes** (le personnel et les athlètes d'une équipe).

## 1.6 Idées pour plus tard
 
Ces idées servent à alléger la première version sans se fermer de portes.
 
**Questionnaires et données**
 
- Créer ou modifier ses propres questionnaires.
- Importer des fichiers (tableurs).
- Se connecter à d'autres services de collecte.
  - Questionnaires ([REDCap](https://project-redcap.org), [LimeSurvey](https://www.limesurvey.org/fr)).
  - Matériel de test (chronométrage, capteurs).

**Organisation**
 
- Gérer plusieurs équipes ou plusieurs sports dans une même installation, puis plusieurs clubs.
- Adapter la plateforme aux équipes de jeunes (personnes mineures), avec les protections que cela exige.
- Droits plus fins (par exemple, informations médicales réservées au personnel médical).

**Fonctions**
 
- Saisie des réponses de toute l'équipe dans un seul tableau.
- Comparaison avec la moyenne de l'équipe dans l'interface des athlètes.
- Graphique en toile d'araignée, comparaison de deux personnes ou de deux périodes.
- Alertes et notifications.
- Rapports PDF.
- Téléchargement des résultats (CSV).
- Utilisation hors connexion.
- Application mobile (native).
- Analyse avancée (éventuellement avec de l'intelligence artificielle exécutée localement).

**Interface et comptes**
 
- Anglais et autres langues. Garder les textes de l'interface regroupés dans un même endroit du code facilitera ce travail.
- Invitation par courriel et authentification à deux facteurs.

**Technique**
 
- Remplacer [PocketBase](https://pocketbase.io) par un autre outil, comme [TrailBase](https://trailbase.io) ou [Supabase](https://supabase.com).
 