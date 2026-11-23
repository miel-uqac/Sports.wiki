# Qualité, sécurité et protection des données
 
Ces exigences ne décrivent pas une fonction, mais **la façon dont la plateforme doit se comporter** : rapide, fiable, sûre, accessible et respectueuse des données.
 
## 7.1 Protection des données
 
### Pourquoi c'est important
 
Les résultats de tests, la fatigue, les blessures ou le bien-être sont des **informations personnelles sensibles**, même chez des adultes. Comme la plateforme les conserve, **chaque équipe qui l'installe devient responsable de ces données**.
 
> Ce projet n'est pas un projet de recherche. Il n'y a donc pas d'approbation d'un comité d'éthique de recherche à obtenir pour le projet lui-même. Les règles de protection des données personnelles de l'établissement et de la juridiction s'appliquent toutefois à chaque installation.
 
### Exigences
 
| Réf. | Exigence | Priorité |
|---|---|---|
| P1 | **Collecter seulement ce qui est utile.** Pas de champ « santé » ou « médical » dans les modèles fournis en v1 ; chaque équipe décide ensuite de ce qu'elle ajoute | Indispensable |
| P2 | Fournir un **texte d'information type** à présenter aux joueur·ses (quelles données, pourquoi, qui y accède, combien de temps) | Indispensable |
| P3 | Permettre de **supprimer** les informations d'une personne sur demande, et de lui **fournir une copie** de ses données | Important |
| P4 | Permettre de définir une **durée de conservation** (par exemple supprimer les données d'une saison archivée) | Souhaitable |
| P5 | **Aucune donnée personnelle** dans les journaux techniques de l'application | Indispensable |
| P6 | **Aucun service externe** (statistiques de visites, polices de caractères distantes, etc.) qui enverrait des informations sur les utilisateur·rices ailleurs | Indispensable |
| P7 | La plateforme est prévue pour des **adultes**. Utilisation avec des mineur·es non prise en charge en v1 | Indispensable |
| P8 | Un document de **bonnes pratiques** pour les équipes : consentement, qui peut accéder, durée de conservation, partage des données | Indispensable |
| P9 | **Données fictives uniquement** pendant le développement et les démonstrations, jamais de vraies données d'athlètes | Indispensable |
 
> **À valider :** la liste des règles légales applicables dépend du lieu (pays, province ou État, établissement). Ce document n'est pas un avis juridique ; la personne responsable de la protection des données de l'établissement doit le relire (voir [questions ouvertes](10-risques-et-questions-ouvertes.md)).
 
## 7.2 Sécurité
 
| Réf. | Exigence | Priorité |
|---|---|---|
| Q1 | Toutes les communications passent par une **connexion chiffrée** (HTTPS) | Indispensable |
| Q2 | Les mots de passe ne sont **jamais** conservés en clair (c'est le serveur qui s'en charge) | Indispensable |
| Q3 | Les droits d'accès sont **appliqués par le serveur** et pas seulement par l'interface (voir [document 5](05-comptes-et-droits.md)) | Indispensable |
| Q4 | L'interface d'**administration du serveur** n'est pas accessible aux utilisateur·rices ordinaires | Indispensable |
| Q5 | Aucun **mot de passe ni secret** n'est écrit dans le code public | Indispensable |
| Q6 | Le projet surveille ses **dépendances** (bibliothèques utilisées) et signale les failles connues | Important |
| Q7 | Limitation des **tentatives de connexion répétées** | Important |
| Q8 | Un **journal minimal** des connexions et des actions d'administration | Important |
 
## 7.3 Performance
 
La plateforme sert **peu de monde** (quelques dizaines de personnes), ce qui rend les objectifs faciles à atteindre.
 
| Réf. | Objectif | Priorité |
|---|---|---|
| N1 | Un tableau de bord d'équipe (40 joueur·ses, une saison de données) s'affiche en **moins de 2 secondes** | Important |
| N2 | La saisie d'un résultat est confirmée **immédiatement** (moins d'une seconde) | Important |
| N3 | La plateforme supporte **30 personnes connectées en même temps** sans ralentir | Important |
 
## 7.4 Fiabilité
 
| Réf. | Exigence | Priorité |
|---|---|---|
| F1 | **Aucune perte de données** après une saisie confirmée | Indispensable |
| F2 | Sauvegardes quotidiennes automatiques, conservées plusieurs jours | Indispensable |
| F3 | En cas d'erreur, un **message clair** s'affiche (jamais une page blanche) | Important |
 
## 7.5 Facilité d'utilisation et accessibilité
 
| Réf. | Exigence | Priorité |
|---|---|---|
| E1 | Une personne qui n'a jamais utilisé la plateforme peut **saisir ses résultats sans aide** en moins de 5 minutes | Important |
| E2 | Objectif d'accessibilité : respecter les règles **WCAG 2.1 niveau AA** (contrastes, navigation au clavier, lecteurs d'écran) | Important |
| E3 | Interface **complète en français et en anglais**, avec changement de langue en un clic ; aucun texte écrit « en dur » dans les écrans | Indispensable |
| E4 | Dates et nombres affichés selon la langue choisie | Important |
| E5 | Fonctionne sur les **navigateurs récents** (Chrome, Firefox, Safari, Edge) | Indispensable |
 
## 7.6 Qualité du code et du projet
 
| Réf. | Exigence | Priorité |
|---|---|---|
| K1 | Le code est **testé automatiquement** à chaque modification (calculs, droits, parcours principal) | Indispensable |
| K2 | Toute modification est **relue par une autre personne** avant d'être intégrée | Indispensable |
| K3 | Le code est **public** avec une licence ouverte, un guide de contribution et un code de conduite | Indispensable |
| K4 | Les décisions importantes sont **notées** dans un court document (voir [architecture](08-architecture-technique.md)) | Important |
| K5 | Le code **ne mélange pas** l'interface, les calculs et la communication avec le serveur : chaque partie a son dossier | Indispensable |
