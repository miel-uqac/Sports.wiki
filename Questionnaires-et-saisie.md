# Questionnaires et saisie
 
Cette page décrit **les questionnaires fournis**, comment on **planifie une séance** et comment on **enregistre des réponses**.
 
## 3.1 Principe : des questionnaires fournis, non modifiables
 
Dans la v1, la plateforme propose **2 ou 3 questionnaires standardisés et validés**. **Personne** (administrateur·rice, staff ou joueur·se) ne peut créer un questionnaire, ni modifier ses questions, ses échelles ou son calcul de score.
 
**Pourquoi ?**
 
- Un questionnaire validé ne garde sa valeur que si sa formulation et son calcul restent **identiques**. Modifier une question, c'est perdre cette garantie.
- Les résultats restent **comparables** entre séances et entre équipes.
- L'interface est beaucoup plus simple : pas d'éditeur de questionnaires à construire.
On peut en revanche **administrer un questionnaire à tout moment** : le staff crée une séance à la date voulue, y compris le jour même.
 
> Ajouter un nouveau questionnaire se fait par l'équipe de développement (un fichier à ajouter au projet), dans une nouvelle version de la plateforme. Permettre aux utilisateur·rices de le faire eux-mêmes est une idée pour plus tard (voir [Présentation](Presentation)).
 
## 3.2 Les mots clés
 
| Terme | Signification |
|---|---|
| **Questionnaire** | Une série de questions standardisée, fournie avec la plateforme. |
| **Question** | Un élément à renseigner : une note de 1 à 10, un choix, etc. |
| **Séance** | Un moment précis où un questionnaire est proposé : une date et un questionnaire. |
| **Réponse** | La valeur enregistrée pour une personne, à une séance, pour une question. |
| **Score** | Le résultat calculé à partir des réponses, selon la méthode officielle du questionnaire. |
 
## 3.3 Les questionnaires fournis
 
La liste exacte reste à décider avec le staff (voir [Risques et questions ouvertes](Risques-et-questions-ouvertes), QO1). À titre d'**exemples seulement**, les familles de questionnaires courantes en sport sont : bien-être quotidien, fatigue et récupération, effort perçu après une séance.
 
Chaque questionnaire choisi doit respecter ces critères :
 
- validé scientifiquement, avec une **version française validée** ;
- **droit d'utilisation vérifié** (certains questionnaires demandent une autorisation) ;
- **court** (quelques minutes au plus) ;
- pertinent pour un sport d'équipe universitaire ;
- sans question médicale détaillée.
| Réf. | Exigence | Priorité |
|---|---|---|
| QUE1 | La plateforme fournit 2 ou 3 questionnaires standardisés | Indispensable |
| QUE2 | Aucun utilisateur ne peut modifier les questions, les échelles ni le calcul des scores | Indispensable |
| QUE3 | Les scores sont calculés **selon la méthode officielle** de chaque questionnaire | Indispensable |
| QUE4 | Chaque questionnaire affiche son **nom, sa source** (référence scientifique) et sa **version** | Important |
| QUE5 | Chaque questionnaire est décrit dans **un fichier lisible du projet** ; en ajouter un revient à ajouter un fichier | Important |
| QUE6 | Les réponses enregistrent le **questionnaire et sa version**, pour que l'historique reste exact si une version est mise à jour | Important |
 
### Types de questions pris en charge
 
Ces types sont ceux que la plateforme sait afficher. Les utilisateur·rices ne choisissent pas : ils sont définis dans les fichiers des questionnaires.
 
| Type | Exemple | Affiché dans les graphiques ? |
|---|---|---|
| **Échelle numérique** | Niveau de fatigue : 7 sur 10 | Oui |
| **Nombre** (avec unité) | Heures de sommeil : 7,5 | Oui |
| **Choix unique** | Qualité du sommeil : bonne / moyenne / mauvaise | Dans les tableaux seulement |
| **Oui / Non** | Douleur ressentie : non | Dans les tableaux seulement |
| **Texte court** | Commentaire libre | Dans les tableaux seulement |
 
## 3.4 Séances et saisie
 
| Réf. | Exigence | Priorité |
|---|---|---|
| SAI1 | Créer une **séance** avec une date et un questionnaire choisi parmi ceux fournis | Indispensable |
| SAI2 | Modifier ou supprimer une séance **qui n'a pas encore de réponse** | Indispensable |
| SAI3 | Voir **qui a répondu et qui n'a pas encore répondu** à une séance | Important |
| SAI4 | Un·e **joueur·se remplit son questionnaire** depuis son compte | Indispensable |
| SAI5 | Un membre du **staff remplit le questionnaire à la place d'un·e joueur·se** | Important |
| SAI6 | Un·e joueur·se ne peut remplir que **ses propres** questionnaires | Indispensable |
| SAI7 | Les **questions obligatoires** doivent être remplies avant l'envoi | Indispensable |
| SAI8 | Marquer une séance comme **non réalisée** pour une personne (absente, blessée…), ce qui est différent d'un score de zéro | Important |
| SAI9 | Une réponse **corrigée** garde une trace : qui l'a modifiée et quand | Important |
| SAI10 | Un écran de saisie **utilisable sur téléphone**, avec de grandes zones à toucher | Important |
 
> **Pas de mode hors connexion en v1** : il faut une connexion internet (ou un réseau local) pour répondre.
 
## 3.5 Ce qui est conservé
 
La plateforme enregistre :
 
- les **comptes** et les **fiches de joueur·ses** (nom, poste) ;
- les **séances** ;
- les **réponses**, avec la date et la personne qui les a saisies ;
- les **paramètres** de l'installation (nom de l'équipe, sport, postes).
Les règles de protection des informations sont décrites dans [Qualité, sécurité et données](Qualite-securite-et-donnees).
 