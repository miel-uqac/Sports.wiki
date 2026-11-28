# Architecture technique
 
> **Pour qui ?** Surtout l'équipe de développement, mais chaque notion technique est expliquée en une phrase pour que les autres personnes puissent suivre.
 
## 7.1 Vue d'ensemble
 
La plateforme se compose de **deux éléments** :
 
1. **Le serveur [PocketBase](https://pocketbase.io)** : un programme unique qui gère les comptes, la base de données et les règles d'accès, et qui livre aussi le site web.
2. **Le site web** : l'interface que les gens utilisent dans leur navigateur.
```
 Navigateur (ordinateur, tablette, téléphone)
        │
        ▼
 ┌──────────────────────────────────────────────┐
 │  Serveur de l'équipe                         │
 │                                              │
 │   PocketBase (un seul programme)             │
 │   ├── livre le site web                      │
 │   ├── gère les comptes et les connexions     │
 │   ├── applique les règles d'accès            │
 │   └── conserve les données                   │
 └──────────────────────────────────────────────┘
```
 
**Pourquoi [PocketBase](https://pocketbase.io) ?** C'est un logiciel libre qui regroupe, dans **un seul fichier à lancer**, une base de données, la gestion des comptes et une interface d'administration. Il est simple à installer et à entretenir, ce qui correspond à l'objectif du projet. Il est publié sous licence **MIT** (très permissive).
 
> **À vérifier au démarrage :** [PocketBase](https://pocketbase.io) a longtemps été signalé comme « en développement », sans garantie de compatibilité complète entre versions avant sa version 1.0. L'équipe doit consulter la page officielle des versions pour connaître l'état actuel, choisir **une version précise** et la **figer** (voir [Risques et questions ouvertes](Risques-et-questions-ouvertes), QO9).
 
## 7.2 Où se font les calculs ?
 
Les statistiques sont calculées **dans le navigateur**, à partir des réponses que le serveur envoie. Vu le petit nombre de données, c'est largement assez rapide et cela évite d'ajouter un second programme sur le serveur.
 
Conséquence : le navigateur ne reçoit **que** les données que la personne a le droit de voir (voir la matrice dans [Personnes utilisatrices et droits](Personnes-et-droits)). C'est aussi pour cela que l'athlète ne voit pas, en v1, la comparaison avec l'équipe.
 
## 7.3 Les questionnaires sont des fichiers
 
Les questionnaires ne sont **pas** dans la base de données : chacun est décrit dans **un fichier du projet** (questions, échelles, méthode de calcul du score, source, version). Un écran unique affiche n'importe quel questionnaire à partir de son fichier. Les personnes utilisatrices ne peuvent donc pas les modifier, et en ajouter un se résume à ajouter un fichier.
 
## 7.4 Les données conservées
 
| Ensemble de données | Contenu principal |
|---|---|
| **Comptes** | nom, courriel, rôle (personne administratrice, personnel, athlète) |
| **Athlètes** | fiche : nom, poste ; lien facultatif avec un compte |
| **Séances** | date, questionnaire (et sa version) |
| **Réponses** | Athlète, séance, question, valeur, statut (réalisée, non réalisée), personne qui l'a saisie, date de saisie |
| **Paramètres** | nom de l'équipe, sport, liste des postes |
 
```
Athlète -< Réponse >- Séance
Compte -- Athlète (lien facultatif)
```
 
(`-<` signifie « un à plusieurs ».)
 
## 7.5 Rendre l'outil remplaçable
 
Le besoin : pouvoir **changer de serveur plus tard** (par exemple pour TrailBase) sans reprogrammer tout le site.
 
Tout le site passe par **une couche d'accès** : un seul dossier du code qui sait parler à PocketBase. Le reste (écrans, graphiques, calculs) demande des choses en termes simples (« donne-moi les réponses de la séance X »).
 
```
Écrans et calculs -> Couche d'accès -> PocketBase
                         ^
                         |─ (plus tard) TrailBase
```
 
| Réf. | Règle | Priorité |
|---|---|---|
| ARC1 | **Aucun appel direct à PocketBase** en dehors du dossier de la couche d'accès (vérifié automatiquement) | Indispensable |
| ARC2 | Les **types de données** (ce qu'est une réponse, une séance...) sont définis une fois, indépendamment du serveur | Indispensable |
| ARC3 | Un **adaptateur fictif** (données en mémoire) permet de développer et tester les écrans sans serveur | Important |
| ARC4 | Les **règles d'accès** sont décrites dans la matrice de [Personnes utilisatrices et droits](Personnes-et-droits), indépendamment de PocketBase | Important |
 
**Limites à connaître :** cette couche **réduit** l'effort d'un changement de serveur, elle ne le supprime pas. Les règles d'accès devront être réécrites, les données migrées, et les deux outils n'offrent pas exactement les mêmes fonctions. En v1, **seul PocketBase est réalisé** (plus l'adaptateur fictif).
 
## 7.6 Technologies suggérées
 
À confirmer selon les compétences de l'équipe. Ce qui compte : **un seul langage pour tout le code**.
 
| Élément | Suggestion | Pourquoi |
|---|---|---|
| Langage | **TypeScript** | Les types servent de contrat entre les personnes de l'équipe |
| Site web | Un framework courant ([SvelteKit](https://svelte.dev/docs/kit/introduction), [React](https://react.dev), [Vue](https://vuejs.org)...) en mode « site statique » | Le site est ensuite servi directement par PocketBase |
| Communication avec le serveur | Outil officiel de PocketBase pour JavaScript | Simple, maintenu avec le serveur |
| Graphiques | [D3](https://d3js.org), [Observable Plot](https://observablehq.github.io/plot/), [Apache ECharts](https://echarts.apache.org/en/index.html) ou [Chart.js](https://www.chartjs.org) | D3 est très flexible mais plus long à maîtriser. À trancher par un petit essai |
| Calculs | Fonctions TypeScript simples, sans dépendance | Faciles à tester et à comprendre |
| Tests et qualité | [Vitest](https://vitest.dev) ou [Jest](https://jestjs.io/fr/), [ESLint](https://eslint.org), [Prettier](https://prettier.io), [GitHub Actions](https://github.com/features/actions?locale=fr-fr) | Tests automatiques à chaque modification |
| Installation | [Docker Compose](https://docs.docker.com/compose/), avec une alternative sans Docker | Installation reproductible |
| Connexion sécurisée | Un serveur web intermédiaire simple (comme [Caddy](https://caddyserver.com)) | HTTPS automatique |
 
## 7.7 Organisation du dépôt de code
 
```
/
├── web/                  # le site web
│   └── src/
│       ├── data-access/  # couche d'accès (seul endroit qui connaît PocketBase)
│       ├── stats/        # calculs (fonctions testables seules)
│       └── ...           # écrans et graphiques
├── questionnaires/       # un fichier par questionnaire
├── backend/              # configuration de PocketBase (structure des données, règles d'accès)
├── deploy/               # fichiers d'installation (Docker Compose, exemple de configuration)
└── README.md             # (la documentation détaillée est dans ce Wiki)
```
 
## 7.8 Décisions prises
 
| Réf. | Décision | Raison |
|---|---|---|
| DEC1 | Pas de lien avec [REDCap](https://project-redcap.org) ni [LimeSurvey](https://www.limesurvey.org/fr) ; les questionnaires sont dans la plateforme | Simplifier la technique |
| DEC2 | PocketBase comme serveur | Un seul programme, simple à entretenir, adapté à un petit nombre de personnes utilisatrices |
| DEC3 | Une installation = **une équipe et un sport**, gérée par l'équipe elle-même | Réduire la complexité et obtenir vite un prototype fonctionnel |
| DEC4 | Questionnaires standardisés fournis, **non modifiables** | Garantir des résultats valides et simplifier l'interface |
| DEC5 | Interface en **français uniquement** | Simplifier la v1 |
| DEC6 | Calculs dans le navigateur | Éviter un second programme sur le serveur |
| DEC7 | Couche d'accès qui isole le serveur utilisé | Permettre un changement futur (TrailBase, Supabase...) |
| DEC8 | Pas d'IA, de saisie hors connexion ni d'alertes en v1 | Limiter la v1 |