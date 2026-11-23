# Architecture technique
 
[← Qualité, sécurité et données](07-qualite-securite-donnees.md) · [Retour à l'accueil](README.md) · [Suivant : Équipe et planning →](09-equipe-et-planning.md)
 
> **Pour qui ?** Surtout l'équipe de développement. Chaque notion technique est expliquée en une phrase pour que les autres lecteur·rices puissent suivre.
 
## 8.1 Vue d'ensemble
 
La plateforme se compose de **deux éléments seulement** :
 
1. **Le serveur PocketBase**, un programme unique qui gère les comptes, la base de données et les règles d'accès.
2. **Le site web**, qui est l'interface que les gens utilisent dans leur navigateur.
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
 │   └── conserve les données (base de données) │
 └──────────────────────────────────────────────┘
```
 
**Pourquoi PocketBase ?** C'est un logiciel libre qui regroupe, dans **un seul fichier à lancer**, une base de données, la gestion des comptes, une interface d'administration et un moyen de communication avec le site web. Il est donc simple à installer et à entretenir, ce qui correspond à l'objectif du projet. Il est publié sous licence **MIT** (très permissive).
 
> **À vérifier au démarrage du projet :** PocketBase a longtemps été signalé comme « encore en développement », sans garantie de compatibilité complète entre les versions avant sa version 1.0. L'équipe devra consulter la page des versions officielles pour connaître son état actuel, choisir **une version précise** et la **figer** dans le projet.
 
## 8.2 Où se font les calculs ?
 
Les statistiques (moyennes, variations, etc.) sont calculées **dans le navigateur**, à partir des résultats que le serveur envoie. Vu le petit nombre de données, c'est largement assez rapide et cela évite d'ajouter un second programme sur le serveur.
 
Conséquence : le navigateur ne reçoit **que** les données que la personne a le droit de voir. Le serveur filtre avant d'envoyer, selon la [matrice de droits](05-comptes-et-droits.md). C'est aussi pour cela que le ou la joueur·se ne voit pas, en v1, la comparaison avec le reste de l'équipe.
 
## 8.3 Les données conservées
 
Description simple de ce que la base de données contient.
 
| Ensemble de données | Contenu principal |
|---|---|
| **Comptes** | nom, courriel, rôle (administrateur·rice, staff, joueur·se) |
| **Équipes** | nom, sport, saison |
| **Appartenances** | quel compte (staff) est rattaché à quelle équipe |
| **Joueur·ses** | fiche : nom, poste, équipe ; lien facultatif avec un compte |
| **Tests** | nom, description, sport, état (actif ou archivé) |
| **Questions** | texte, type, unité, sens de lecture, options, ordre, test d'appartenance |
| **Séances** | date, équipe, test(s) passé(s), commentaire |
| **Résultats** | joueur·se, séance, question, valeur, statut (réalisé, non réalisé), personne qui l'a saisi, date de saisie |
 
```
Équipe ──< Joueur·se ──< Résultat >── Question >── Test
   │                         │
   └──< Séance ──────────────┘
Compte (staff) >──< Équipe
Compte (joueur·se) ── Joueur·se (facultatif)
```
 
(`──<` signifie « un à plusieurs » ; `>──<` signifie « plusieurs à plusieurs ».)
 
## 8.4 Rendre l'outil remplaçable
 
Le besoin : **pouvoir changer de serveur plus tard** (par exemple pour Supabase) sans reprogrammer tout le site.
 
### Principe : une « prise » unique
 
Tout le site passe par **une couche d'accès**, un seul dossier du code qui sait parler à PocketBase. Le reste du site (écrans, graphiques, calculs) ne connaît pas PocketBase : il demande des choses en termes simples (« donne-moi les résultats de l'équipe X »).
 
```
Écrans et graphiques  ──►  Couche d'accès (interfaces)  ──►  PocketBase
                              ▲
                              └──  (plus tard) Supabase
```
 
Cette couche expose deux ensembles de fonctions :
 
| Ensemble | Exemples de fonctions |
|---|---|
| **Authentification** | se connecter, se déconnecter, obtenir la personne connectée, créer un compte, changer un rôle |
| **Données** | lister les équipes, lister les joueur·ses, créer un test, enregistrer un résultat, obtenir les résultats d'une équipe |
 
### Règles à respecter
 
| Réf. | Règle |
|---|---|
| B1 | **Aucun appel direct à PocketBase** en dehors du dossier de la couche d'accès (vérifié automatiquement) |
| B2 | Les **types de données** (ce qu'est un résultat, une séance…) sont définis une fois, de façon indépendante du serveur |
| B3 | Un **adaptateur fictif** (données en mémoire) permet de développer et tester les écrans sans serveur |
| B4 | Les **règles d'accès** sont décrites dans la [matrice](05-comptes-et-droits.md), indépendamment de PocketBase |
| B5 | Le guide de développement explique **comment écrire un second adaptateur** (Supabase, par exemple) |
 
### Limites à connaître
 
Cette couche **réduit** l'effort d'un changement de serveur, elle ne le supprime pas :
 
- les **règles d'accès** devront être réécrites dans le nouvel outil (d'où la matrice indépendante) ;
- les **données existantes** devront être migrées ;
- les deux outils n'offrent pas exactement les mêmes fonctions (par exemple pour les courriels ou les sauvegardes).
En v1, **un seul adaptateur est réalisé : PocketBase** (plus l'adaptateur fictif). Un adaptateur Supabase n'est pas prévu, mais le chemin pour en ajouter un doit être documenté.
 
## 8.5 Technologies suggérées
 
À confirmer selon les compétences de l'équipe. Ce qui compte : **un seul langage pour tout le code**, pour que chacun·e puisse relire le travail des autres.
 
| Élément | Suggestion | Pourquoi |
|---|---|---|
| Langage | **TypeScript** | Les types servent de contrat entre les personnes de l'équipe |
| Site web | Un framework courant (SvelteKit, React, Vue…) en mode « site statique » | Le site est ensuite servi directement par PocketBase |
| Communication avec le serveur | Outil officiel de PocketBase pour JavaScript | Simple et maintenu avec le serveur |
| Graphiques | D3, Observable Plot, Apache ECharts ou Chart.js | D3 est très flexible mais plus long à maîtriser ; les autres vont plus vite. À trancher par un petit essai |
| Calculs | Fonctions TypeScript simples, sans dépendance | Faciles à tester et à comprendre |
| Traduction | Bibliothèque d'internationalisation du framework | Français et anglais dès le premier écran |
| Tests et qualité | Vitest ou Jest, ESLint, Prettier, GitHub Actions | Tests automatiques à chaque modification |
| Installation | Docker Compose, plus un guide sans Docker | Une installation reproductible, avec une alternative pour les personnes qui préfèrent lancer le programme directement |
| Connexion sécurisée | Un serveur web intermédiaire simple (comme Caddy) | HTTPS automatique |
 
## 8.6 Organisation du dépôt de code
 
```
/
├── web/                  # le site web (écrans, graphiques)
│   └── src/
│       ├── data-access/  # la couche d'accès (seul endroit qui connaît PocketBase)
│       ├── stats/        # les calculs (fonctions simples, testables seules)
│       ├── i18n/         # traductions français et anglais
│       └── ...
├── backend/              # configuration de PocketBase (structure des données, règles d'accès)
├── templates/            # modèles de tests (hockey.json, volleyball.json…)
├── deploy/               # fichiers d'installation (Docker Compose, exemple de configuration)
├── docs/                 # guides, décisions d'architecture
└── README.md
```
 
## 8.7 Décisions prises
 
Pour garder la mémoire du projet, les décisions importantes sont résumées ici. Chacune peut être détaillée dans un court fichier du dossier `docs/`.
 
| # | Décision | Raison |
|---|---|---|
| D-1 | Pas de lien avec REDCap ni LimeSurvey. Les questionnaires sont intégrés à la plateforme | Simplifier radicalement la technique |
| D-2 | PocketBase comme serveur | Un seul programme, simple à entretenir, adapté à un petit nombre d'utilisateur·rices |
| D-3 | Une installation par structure, gérée par chaque équipe | Pas de service central à financer ni à maintenir |
| D-4 | Calculs dans le navigateur | Évite un second programme sur le serveur |
| D-5 | Couche d'accès qui isole le serveur utilisé | Permettre un changement futur (Supabase) |
| D-6 | Pas d'IA, pas de saisie hors connexion, pas d'alertes en v1 | Limiter la v1 |
| D-7 | Données sensibles : pas de champ santé dans les modèles fournis | Réduire les risques |