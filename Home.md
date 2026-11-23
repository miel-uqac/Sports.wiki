# PlateformeSport : suivi d'une équipe sportive
 
> *PlateformeSport* est un nom de travail, à remplacer.
 
Une plateforme Web **simple, gratuite et ouverte** pour les équipes sportives. Les personnes joueuses ou le personnel remplissent des questionnaires standardisés ; le personnel voit les résultats sous forme de graphiques et de tableaux.
 
| Élément | Valeur |
|---|---|
| **Version du cahier des charges** | 0.4 (brouillon) |
| **Date** | 23 novembre 2026 |
| **Type de projet** | Projet académique, libre et gratuit |
| **Principe de base** | Une installation = **une équipe** et **un sport** |
| **Sports au départ** | Hockey (principal) ou volleyball, choisi à l'installation |
| **Niveau** | Universitaire |
| **Langue** | Français |
  
## L'idée en 30 secondes
 
1. La plateforme fournit **quelques questionnaires standardisés et validés**. Personne ne peut les modifier.
2. Le personnel ouvre une **séance** (une date et un questionnaire). Les personnes joueuses répondent, ou le personnel répond à leur place.
3. Le personnel consulte le **tableau de bord de l'équipe** et la **fiche de chaque personne joueuse**.
4. Chaque personne joueuse voit **ses propres résultats**, et seulement les siens.
Chaque équipe installe **sa propre copie** sur un petit serveur, en suivant un guide pas à pas. Il n'y a pas de service central.
 
## Les pages de ce Wiki
 
| Page | Contenu |
|---|---|
| [Présentation](Presentation) | Pourquoi ce projet, ce que fait la v1, idées pour plus tard |
| [Utilisateurs et droits](Utilisateurs-et-droits) | Les trois rôles, les comptes et qui peut faire quoi |
| [Questionnaires et saisie](Questionnaires-et-saisie) | Les questionnaires fournis, les séances et l'enregistrement des réponses |
| [Tableaux de bord](Tableaux-de-bord) | Ce que l'on voit à l'écran et les calculs |
| [Installation et maintenance](Installation-et-maintenance) | Ce qu'une équipe doit pouvoir faire pour installer et entretenir sa copie |
| [Qualité, sécurité et données](Qualite-securite-et-donnees) | Protection des données, sécurité, fiabilité, accessibilité |
| [Architecture technique](Architecture-technique) | Comment la plateforme est construite (surtout pour l'équipe de développement) |
| [Équipe et planning](Equipe-et-planning) | Qui fait quoi pendant les 4 mois, et le calendrier |
| [Risques et questions ouvertes](Risques-et-questions-ouvertes) | Ce qui peut mal tourner et ce qu'il reste à décider |
| [Glossaire](Glossaire) | Définition des termes techniques |
 
> Si vous découvrez le projet, lisez [Présentation](Presentation), [Utilisateurs et droits](Utilisateurs-et-droits), [Questionnaires et saisie](Questionnaires-et-saisie) et [Tableaux de bord](Tableaux-de-bord).
 
---
 
## Comment lire les références
 
Chaque exigence porte une référence composée d'un **préfixe** (lettres) et d'un **numéro**. Par exemple, `SAI4` est la quatrième exigence de la série « Séances et saisie ». Ces préfixes sont propres à ce projet (ce n'est pas une norme) ; ils servent à désigner précisément une exigence dans les discussions et les tickets.
 
| Préfixe | Signification | Page |
|---|---|---|
| **SC** | Scénarios d'utilisation | [Utilisateurs et droits](Utilisateurs-et-droits) |
| **ACC** | Accès : comptes et droits | [Utilisateurs et droits](Utilisateurs-et-droits) |
| **QUE** | Questionnaires | [Questionnaires et saisie](Questionnaires-et-saisie) |
| **SAI** | Séances et saisie des réponses | [Questionnaires et saisie](Questionnaires-et-saisie) |
| **TAB** | Tableaux de bord | [Tableaux de bord](Tableaux-de-bord) |
| **CAL** | Calculs | [Tableaux de bord](Tableaux-de-bord) |
| **INS** | Installation et maintenance | [Installation et maintenance](Installation-et-maintenance) |
| **DON** | Données personnelles | [Qualité, sécurité et données](Qualite-securite-et-donnees) |
| **SEC** | Sécurité | [Qualité, sécurité et données](Qualite-securite-et-donnees) |
| **PER** | Performance et fiabilité | [Qualité, sécurité et données](Qualite-securite-et-donnees) |
| **ERG** | Ergonomie et accessibilité | [Qualité, sécurité et données](Qualite-securite-et-donnees) |
| **COD** | Qualité du code et du projet | [Qualité, sécurité et données](Qualite-securite-et-donnees) |
| **ARC** | Règles d'architecture | [Architecture technique](Architecture-technique) |
| **DEC** | Décisions prises | [Architecture technique](Architecture-technique) |
| **RIS** | Risques | [Risques et questions ouvertes](Risques-et-questions-ouvertes) |
| **QO** | Questions ouvertes | [Risques et questions ouvertes](Risques-et-questions-ouvertes) |
 
### Priorités
 
| Priorité | Sens |
|---|---|
| **Indispensable** | Sans cela, la plateforme ne sert à rien |
| **Important** | Très utile, à faire si possible |
| **Souhaitable** | Agréable, à faire seulement s'il reste du temps |
 
Si le temps manque, on sacrifie d'abord les « souhaitables », puis les « importants ».