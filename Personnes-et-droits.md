# Personnes utilisatrices et droits
 
Cette page explique **qui utilise la plateforme**, comment on se connecte et **qui a le droit de faire quoi**.
 
## 2.1 Les trois rôles
 
Chaque compte a **un seul rôle**. Comme une installation correspond à une seule équipe, il n'y a pas de notion d'« équipe » à gérer dans les droits.
 
| Rôle | Qui c'est | Ce que cette personne peut faire |
|---|---|---|
| **Personne administratrice** | La personne qui gère la plateforme | Créer les comptes, modifier les paramètres, voir toutes les données |
| **Personnel** | Une personne entraîneuse, assistante, préparatrice physique, analyste | Planifier des séances, remplir un questionnaire pour une personne joueuse, consulter les résultats de **toutes les personnes joueuses** |
| **Personne joueuse** | Une personne de l'équipe | Remplir ses questionnaires, consulter **ses propres résultats** uniquement |
 
Précisions :
 
- Une personne joueuse peut avoir une **fiche sans compte** : le personnel remplit ses questionnaires, et elle ne se connecte jamais.
- Un compte peut être **désactivé** sans perdre l'historique des résultats.
- **Personne** ne peut créer ou modifier un nouveau type de questionnaire (voir [Questionnaires et saisie](Questionnaires-et-saisie)).
- Les **paramètres** de la plateforme sont : le nom de l'équipe, le sport et la liste des postes.

## 2.2 Qui peut faire quoi
 
Cette matrice est **la règle de référence**. Elle est appliquée **par le serveur** : cacher un bouton dans l'interface ne suffit pas.
 
| Action | Personne administratrice | Personnel | Personne joueuse |
|---|:---:|:---:|:---:|
| Créer et gérer les comptes et les fiches de personnes joueuses | ✅ | ❌ | ❌ |
| Modifier les paramètres de la plateforme | ✅ | ❌ | ❌ |
| Planifier des séances | ✅ | ✅ | ❌ |
| Remplir un questionnaire pour une personne joueuse | ✅ | ✅ | ❌ |
| Remplir son propre questionnaire | ❌ | ❌ | ✅ |
| Voir les résultats de l'équipe | ✅ | ✅ | ❌ |
| Voir les résultats d'une personne joueuse | ✅ | ✅ | ✅ (les siens) |
| Corriger une réponse | ✅ | ✅ | ❌ |
| Créer ou modifier un questionnaire | ❌ | ❌ | ❌ |
 
## 2.3 Comptes et accès
 
| Réf. | Exigence | Priorité |
|---|---|---|
| ACC1 | Se connecter avec une adresse courriel et un mot de passe | Indispensable |
| ACC2 | Se déconnecter ; la session expire après une période d'inactivité | Indispensable |
| ACC3 | L'administrateur·rice crée un compte et lui attribue un rôle | Indispensable |
| ACC4 | Changer son propre mot de passe | Indispensable |
| ACC5 | Réinitialiser un mot de passe oublié (voir la remarque ci-dessous) | Important |
| ACC6 | Désactiver un compte sans perdre l'historique | Important |
| ACC7 | Supprimer un compte, une fiche et les informations associées, sur demande | Important |
| ACC8 | Le premier compte administrateur·rice se crée pendant l'installation | Indispensable |
| ACC9 | Une personne joueuse n'accède **jamais** aux résultats d'une autre personne, même en modifiant une adresse dans son navigateur | Indispensable |
| ACC10 | Les droits sont **appliqués par le serveur**, pas seulement par l'interface | Indispensable |
| ACC11 | Chaque ligne de la matrice a au moins **un test automatique** | Indispensable |
| ACC12 | La matrice reste **écrite dans cette page**, indépendamment de l'outil utilisé, pour pouvoir la reproduire si l'on change d'outil | Important |
 
> **Courriels :** envoyer des courriels (réinitialisation de mot de passe) demande de configurer un service d'envoi. Pour garder l'installation simple, **ce service est optionnel**. Sans lui, l'administrateur·rice crée les comptes avec un mot de passe temporaire et réinitialise un mot de passe à la main.
 
### Deux types de personne « administratrice »
 
| Terme | Ce que c'est |
|---|---|
| **Personne administratrice de la plateforme** | Un rôle de l'application : gère les comptes, les fiches et les paramètres. |
| **Personne administratrice technique** | La personne qui installe et entretient le serveur. Elle utilise l'interface d'administration de PocketBase, **réservée** à elle seule. |
 
## 2.4 Scénarios d'utilisation
 
| Réf. | En tant que… | Je veux… | Pour… | Priorité |
|---|---|---|---|---|
| SC1 | Personne entraîneuse | voir en un coup d'œil les réponses de l'équipe au dernier questionnaire | adapter ma séance | Indispensable |
| SC2 | Personne assistante | classer les personnes joueuses sur un score | repérer qui a besoin d'attention | Indispensable |
| SC3 | Personne préparatrice physique | suivre l'évolution d'une personne joueuse d'une séance à l'autre | juger de sa progression | Indispensable |
| SC4 | Personne joueuse | remplir mon questionnaire en quelques minutes | informer le personnel sans effort | Indispensable |
| SC5 | Personne joueuse | consulter mes résultats et mon évolution | comprendre mes progrès | Indispensable |
| SC6 | Personnel | remplir un questionnaire à la place d'une personne joueuse | ne pas oublier ceux qui n'ont pas de compte | Important |
| SC7 | Personne administratrice | créer des comptes et donner un rôle | contrôler les accès | Indispensable |
| SC8 | Équipe qui veut s'en servir | installer la plateforme en suivant un guide | ne pas dépendre de personne expertes | Indispensable |