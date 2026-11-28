# Qualité, sécurité et données
 
Ces exigences ne décrivent pas une fonction, mais **la façon dont la plateforme doit se comporter** : sûre, fiable, accessible et respectueuse des données.
 
## 6.1 Protection des données personnelles
 
Les réponses (fatigue, bien-être, sommeil...) sont des **informations personnelles sensibles**, même chez des adultes. Comme la plateforme les conserve, **chaque équipe qui l'installe devient responsable de ces données**.
 
> Les règles de protection des données personnelles de l'établissement et de la juridiction s'appliquent à chaque installation.
 
| Réf. | Exigence | Priorité |
|---|---|---|
| DON1 | **Collecter seulement ce qui est utile** : uniquement les questionnaires fournis, sans question médicale détaillée | Indispensable |
| DON2 | Fournir un **texte d'information type** à présenter aux athlètes (quelles données, pourquoi, qui y accède, combien de temps) | Indispensable |
| DON3 | Permettre de **supprimer** les informations d'une personne sur demande et de lui **fournir une copie** de ses données | Important |
| DON4 | **Aucune donnée personnelle** dans les journaux techniques de l'application | Indispensable |
| DON5 | **Aucun service externe** (statistiques de visites, polices distantes, etc.) qui enverrait des informations sur les personnes utilisatrices ailleurs | Indispensable |
| DON6 | Plateforme prévue pour des **adultes** ; l'utilisation avec des personnes mineures n'est pas prise en charge | Indispensable |
| DON7 | Un document de **bonnes pratiques** pour les équipes : information et consentement des athlètes, qui peut accéder, durée de conservation | Indispensable |
| DON8 | **Données fictives uniquement** pendant le développement et les démonstrations | Indispensable |
 
> **À valider :** les règles légales dépendent du lieu (pays, province ou État, établissement). Ce document n'est pas un avis juridique : la personne responsable de la protection des données de l'établissement doit les connaître (voir [Risques et questions ouvertes](Risques-et-questions-ouvertes), QO6).
 
## 6.2 Sécurité
 
| Réf. | Exigence | Priorité |
|---|---|---|
| SEC1 | Toutes les communications passent par une **connexion chiffrée** (HTTPS) | Indispensable |
| SEC2 | Les mots de passe ne sont **jamais** conservés en clair (le serveur s'en charge) | Indispensable |
| SEC3 | Les droits d'accès sont **appliqués par le serveur** (voir [Personnes utilisatrices et droits](Personnes-et-droits)) | Indispensable |
| SEC4 | L'interface d'**administration du serveur** n'est pas accessible aux personnes utilisatrices ordinaires | Indispensable |
| SEC5 | Aucun **mot de passe ni secret** n'est écrit dans le code public | Indispensable |
| SEC6 | **Limitation des tentatives** de connexion répétées | Important |
| SEC7 | Le projet surveille ses **dépendances** (bibliothèques utilisées) et signale les failles connues | Important |
 
## 6.3 Performance et fiabilité
 
La plateforme sert **peu de monde** (quelques dizaines de personnes), donc ces objectifs sont faciles à atteindre.
 
| Réf. | Exigence | Priorité |
|---|---|---|
| PER1 | Le tableau de bord d'équipe s'affiche en **moins de 2 secondes** (une équipe, une saison de données) | Important |
| PER2 | La plateforme supporte **30 personnes connectées en même temps** sans ralentir | Important |
| PER3 | **Aucune perte de données** après l'envoi d'une réponse confirmée | Indispensable |
| PER4 | **Sauvegardes quotidiennes** automatiques, conservées plusieurs jours | Indispensable |
| PER5 | En cas d'erreur, un **message clair** s'affiche (jamais une page blanche) | Important |
 
## 6.4 Ergonomie et accessibilité
 
| Réf. | Exigence | Priorité |
|---|---|---|
| ERG1 | L'athlète qui n'a jamais utilisé la plateforme répond à un questionnaire **sans aide**, en quelques minutes | Important |
| ERG2 | Objectif d'[accessibilité](https://www.w3.org/WAI/fundamentals/accessibility-intro/fr) : respecter les règles communes (contrastes, navigation au clavier, lecteurs d'écran) | Important |
| ERG3 | Fonctionne sur les **navigateurs récents** | Indispensable |
 
## 6.5 Qualité du code et du projet
 
| Réf. | Exigence | Priorité |
|---|---|---|
| COD1 | Le code est **testé automatiquement** à chaque modification (calculs, droits, parcours principal) | Indispensable |
| COD2 | Toute modification est **relue par une autre personne** avant d'être intégrée | Indispensable |
| COD3 | Le code est **public**, avec une licence ouverte, un guide de contribution et un code de conduite | Indispensable |
| COD4 | Le code **sépare** les écrans, les calculs et la communication avec le serveur : chaque partie a son dossier | Indispensable |