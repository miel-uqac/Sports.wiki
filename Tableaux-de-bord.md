# Tableaux de bord
 
Les tableaux de bord sont **la raison d'être** de la plateforme : ils doivent se lire en quelques secondes, sans formation.
 
## 4.1 Deux écrans principaux
 
| Écran | Question à laquelle il répond | Pour qui |
|---|---|---|
| **Tableau de bord de l'équipe** | « Où en est l'équipe sur ce questionnaire ? » | Personnel, personne administratrice |
| **Fiche d'athlète** | « Comment évolue cette personne ? » | Personnel, personne administrice ; l'athlète pour sa propre fiche |
 
## 4.2 Tableau de bord de l'équipe
 
| Réf. | Ce qui est affiché | Priorité |
|---|---|---|
| TAB1 | Choix du **questionnaire** (et du score) et de la **période** | Indispensable |
| TAB2 | **Classement** des athlètes sur un score, avec la moyenne de l'équipe | Indispensable |
| TAB3 | **Participation** : combien d'athlètes ont répondu à la dernière séance | Important |
| TAB4 | **Répartition** des résultats autour de la moyenne | Important |
| TAB5 | **Tableau en couleurs** : une ligne par athlète, une colonne par score, la couleur indique si le résultat est au-dessus ou en dessous de la moyenne | Important |
| TAB6 | Filtre par **poste** | Souhaitable |
 
## 4.3 Fiche athlète
 
| Réf. | Ce qui est affiché | Priorité |
|---|---|---|
| TAB7 | Dernières valeurs et **tendance** : en hausse, stable ou en baisse | Indispensable |
| TAB8 | **Courbe d'évolution** dans le temps pour chaque score | Indispensable |
| TAB9 | **Comparaison avec la moyenne de l'équipe** (vue du personnel seulement) | Important |
 
> **Vue des athlètes :** en v1, une personne connectée comme athlète voit **sa fiche** (valeurs et courbes), mais **pas la comparaison avec l'équipe**. L'afficher obligerait la plateforme à utiliser les résultats des autres, ce qui demande un traitement supplémentaire pour protéger leur confidentialité.
 
## 4.4 Aspects communs
 
| Réf. | Exigence | Priorité |
|---|---|---|
| TAB10 | **Messages clairs** quand il n'y a pas encore de données (« Aucune réponse pour cette période ») | Indispensable |
| TAB11 | Affichage correct sur **ordinateur et tablette**, lisible sur téléphone | Important |
| TAB12 | **Accessibilité** : chaque graphique a une version en tableau, et la couleur n'est jamais la seule information | Important |
 
## 4.5 Les calculs
 
Les calculs sont faits automatiquement à partir des réponses. Ils sont **simples** et **expliqués à l'écran** (une infobulle indique ce que signifie chaque chiffre).
 
| Réf. | Calcul | En clair | Priorité |
|---|---|---|---|
| CAL1 | **Moyenne** | La valeur « typique » d'un groupe | Indispensable |
| CAL2 | **Minimum et maximum** | Les valeurs extrêmes | Indispensable |
| CAL3 | **Rang** d'une personne | Sa place dans le classement | Indispensable |
| CAL4 | **Variation** entre deux séances | De combien le score a monté ou baissé, en valeur et en pourcentage | Indispensable |
| CAL5 | **Médiane** | La valeur du milieu : la moitié est au-dessus, l'autre en dessous | Important |
| CAL6 | **Tendance** | Direction générale de l'évolution sur plusieurs séances | Important |
| CAL7 | **Écart-type** | Indique si les résultats sont proches de la moyenne ou très dispersés | Souhaitable |
| CAL8 | **Repérage des valeurs inhabituelles** | Signale, sans supprimer, une valeur très éloignée des autres | Souhaitable |
 
### Règles de calcul
 
- Une séance **non réalisée** ou une réponse **manquante** n'est **jamais** comptée comme zéro : elle est ignorée dans les calculs.
- Le **sens du score** est défini par le questionnaire. Par exemple, un score de fatigue élevé est défavorable, alors qu'un score de bien-être élevé est favorable. L'affichage (couleurs, tendance) en tient compte.
- Les calculs sont **vérifiables** : une même série de valeurs donne toujours le même résultat, et des exemples de calcul sont fournis dans les tests automatiques.
- Les **scores propres à chaque questionnaire** (total, sous-scores) suivent leur méthode officielle (voir [Questionnaires et saisie](Questionnaires-et-saisie), QUE3).
 