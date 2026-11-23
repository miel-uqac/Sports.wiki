# Tableaux de bord
  
Les tableaux de bord sont **la raison d'être** de la plateforme : ils doivent se lire en quelques secondes, sans formation.
 
## 4.1 Deux écrans principaux
 
| Écran | Question à laquelle il répond | Pour qui |
|---|---|---|
| **Tableau de bord d'équipe** | « Où en est mon équipe sur ce test ? » | Staff, administrateur·rice |
| **Fiche joueur·se** | « Comment évolue cette personne ? » | Staff, administrateur·rice ; le ou la joueur·se (pour sa propre fiche) |
 
## 4.2 Tableau de bord d'équipe
 
| Réf. | Ce qui est affiché | Priorité |
|---|---|---|
| D1 | Choix de l'équipe, du test et de la période | Indispensable |
| D2 | **Classement** des joueur·ses sur un test, avec la moyenne de l'équipe | Indispensable |
| D3 | **Répartition** des résultats (comment les valeurs se répartissent autour de la moyenne) | Indispensable |
| D4 | Filtre par **poste** ou par groupe | Important |
| D5 | **Tableau en couleurs** : une ligne par joueur·se, une colonne par test, la couleur indique si le résultat est au-dessus ou en dessous de la moyenne | Important |
| D6 | Taux de participation à la dernière séance (combien de joueur·ses ont un résultat) | Important |
 
## 4.3 Fiche joueur·se
 
| Réf. | Ce qui est affiché | Priorité |
|---|---|---|
| D7 | Dernières valeurs et **tendance** : en hausse, stable ou en baisse | Indispensable |
| D8 | **Courbe d'évolution** dans le temps pour chaque test | Indispensable |
| D9 | **Comparaison avec la moyenne de l'équipe** (réservée au staff en v1, voir remarque ci-dessous) | Indispensable |
| D10 | **Meilleure performance personnelle** et sa date | Important |
| D11 | Graphique **en toile d'araignée** résumant le profil de la personne | Souhaitable |
| D12 | Comparaison de deux joueur·ses ou de deux périodes | Souhaitable |
 
> **Remarque sur la vue du ou de la joueur·se :** en v1, une personne qui se connecte comme joueur·se voit **sa fiche** (ses valeurs, ses courbes, sa meilleure performance), mais **pas la comparaison avec le reste de l'équipe**. Afficher cette comparaison obligerait la plateforme à utiliser les résultats des autres, ce qui demande un traitement supplémentaire pour protéger leur confidentialité. C'est noté pour plus tard.
 
## 4.4 Aspects communs
 
| Réf. | Exigence | Priorité |
|---|---|---|
| D13 | Interface complète en **français et en anglais** | Indispensable |
| D14 | Affichage correct sur **ordinateur et tablette**, lisible sur téléphone | Important |
| D15 | **Accessibilité** : chaque graphique a une version en tableau, et la couleur n'est jamais la seule information | Important |
| D16 | **Messages clairs** quand il n'y a pas encore de données (« Aucun résultat pour cette période ») | Indispensable |
| D17 | **Télécharger** ce qui est affiché au format tableur (CSV) | Souhaitable |
 
## 4.5 Les calculs
 
Les calculs sont faits automatiquement à partir des résultats enregistrés. Ils sont **simples et expliqués à l'écran** (une petite infobulle indique ce que signifie chaque chiffre).
 
| Réf. | Calcul | En clair | Priorité |
|---|---|---|---|
| C1 | **Moyenne** | La valeur « typique » d'un groupe | Indispensable |
| C2 | **Médiane** | La valeur du milieu : la moitié des gens est au-dessus, l'autre en dessous | Important |
| C3 | **Minimum et maximum** | Les valeurs extrêmes | Indispensable |
| C4 | **Écart-type** | Mesure si les résultats sont proches de la moyenne ou très dispersés | Important |
| C5 | **Rang** d'une personne | Sa place dans le classement | Indispensable |
| C6 | **Variation** entre deux séances | De combien le résultat a monté ou baissé, en valeur et en pourcentage | Indispensable |
| C7 | **Meilleure performance personnelle** | Le meilleur résultat de la personne, en tenant compte du sens de lecture (un petit temps est meilleur) | Important |
| C8 | **Tendance** | Direction générale de l'évolution sur plusieurs séances | Important |
| C9 | **Repérage des valeurs inhabituelles** | Signale, sans supprimer, une valeur très éloignée des autres | Souhaitable |
 
### Règles de calcul
 
- Un test **non réalisé** ou un résultat **manquant** n'est **jamais** compté comme zéro : il est simplement ignoré dans les calculs.
- Le **sens de lecture** d'un test est toujours pris en compte (pour un sprint, un temps plus court est un meilleur résultat).
- Les calculs doivent être **vérifiables** : une même série de valeurs donne toujours le même résultat, et des exemples de calcul sont fournis dans les tests automatiques.
> **Intelligence artificielle :** pas dans la v1. Les calculs se limitent à des formules classiques, plus faciles à comprendre et à vérifier. L'idée est reprise dans les [idées pour plus tard](01-presentation.md).
