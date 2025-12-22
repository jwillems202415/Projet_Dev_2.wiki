# Validation individuelle

---

## Nom de l’étudiant

Willems Julien

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

> Quelles parties du cahier des charges avez-vous rédigées ?

J'ai rédigé les parties suivantes du cahier des charges :

- Contexte et définition du problème

- Périmètre et limites

- Fonctionnalités attendues

- Données, stockage et intégration

- Critères de validation / acceptation (avec l'aide d'un IA générative, Le Chat de Mistral)

> Les avez-vous relues, complétées et corrigées ?

Oui, un feedback avait été fourni par Mme. Van den Schrieck et les corrections ont été apportées.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

> À quelles parties du diagramme de classes avez-vous collaboré ?

Je n'ai pas énormément contribué à la conception du diagramme UML. En équipe, nous avions discuté de potentielles classes à ajouter mais la conception du schéma a été déléguée à Jeremie.

J'ai quelques fois émis des commentaires sur une classe qui posait potentiellement problème pour être implantée dans le code et posé des questions afin de clarifier certains incompréhensions, mais là se limite mon implication dans l'affaire du diagramme UML.

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO

> Principes orienté-objet : définir, instancier et utiliser.
> → Ajouter le lien GitHub correspondant.

<u>Définition</u> : [Projet_Dev_2/libs/restaurant.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/libs/restaurant.py#L7)

Veuillez s'il vous plaît noter que cette classe, ainsi que la plupart des autres, avait été initialement créée par Gildas puis fortement retravaillée par Jeremie, qui a défini la grande majorité de son contenu. Je ne m'approprie pas la définition de cette dernière, bien que je comprenne celle-ci.

<u>Instanciation</u> :

- [Projet_Dev_2/main.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/main.py#L42)

- [Projet_Dev_2/actions.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/actions.py#L187) (encore mieux que le premier)

<u>Utilisation</u> : C'est assez compliqué de juste montrer un point dans du code mais en gros la variable `bonne_fourchette`, instance de la [classe *Restaurant*](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/libs/restaurant.py) est [initialisée](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/main.py#L42), puis elle est utilisée dans un [dictionnaire chargé de « gérer » les commandes entrées](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/main.py#L44) pour invoquer des fonctions qui y sont liées, stockées dans le fichier [*actions.py*](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/actions.py). Ces dernières vont ensuite utiliser les différents méthodes de la classe *Restaurant*, comme par exemple [ici](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/actions.py#L202).

### 4. Séance 2 — @property

> @property :utilisation des getters et setters.
> → Ajouter le lien GitHub correspondant.

Un <u>getter</u> de la classe *Reservation* : [Projet_Dev_2/libs/reservation.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/libs/reservation.py#L76)

Un <u>setter</u> de la classe *Reservation* : [Projet_Dev_2/libs/reservation.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/libs/reservation.py#L81)

Veuillez une nouvelle fois prendre connaissance du fait que ces deux éléments référencés ont été réalisés par Jeremie. Je comprends ce que font ces deux éléments (le getter permet de renvoyer la valeur d'un attribut d'une instance de la classe *Reservation* tandis que le setter permet sa modification) et ne m'approprie pas leur définition dans notre code.

### 5. Séance 2 — Containers

> Structures de données en Python (listes, dictionnaires, ensembles, tuples…).
> → Ajouter le lien GitHub correspondant.

Un <u>dictionnaire</u>, celui qui s'occupe d'associer des commandes entrées à des fonctions : [Projet_Dev_2/main.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/main.py#L44)

Une <u>liste</u> : [Projet_Dev_2/actions.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/actions.py#L99)

### 6. Séance 2 — Exception

> Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.
> → Ajouter le lien GitHub correspondant.

Une ancienne exception que j'avais définie qui n'est plus existante dans les récentes versions du projet car ce qu'elle était chargée de détecter est à présent dans la classe Restaurant : [Reworked the app. · jwillems202415/Projet_Dev_2@dc98a83 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/commit/dc98a83398acf91e1ba7644bbf9b31522d2687d2#diff-b10564ab7d2c520cdd0243874879fb0a782862c3c902ab535faabe57d5a505e1L10-R57)

### 7. Séance 2 — Avancé

> Utilisation d’au moins trois fonctionnalités parmi :
> 
> - expressions régulières
> 
> - filtres et maps
> 
> - fonctions lambda
> 
> - générateurs (hors property)
> 
> - décorateurs
> 
> → Ajouter trois liens GitHub correspondant.

Une <u>fonction lambda</u> : [Projet_Dev_2/main.py at 95c10ac5bd6d18be32194096cf6fabdd62f35e43 · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/95c10ac5bd6d18be32194096cf6fabdd62f35e43/main.py#L46)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

> - Deux spécifications bien rédigées.
> 
> - Deux tests unitaires pertinents.
> 
> → Ajouter le lien GitHub correspondant.

<u>Tests unitaires</u> sur la fonction action_add (pertinent car systématiquement entrer des valeurs manuellement est pénible) : [Projet_Dev_2/test_actions.py at 1bd452419fec75dece11a2ece5b4b77fcd57ea8f · jwillems202415/Projet_Dev_2 · GitHub](https://github.com/jwillems202415/Projet_Dev_2/blob/1bd452419fec75dece11a2ece5b4b77fcd57ea8f/test_actions.py#L88)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

> Expliquer votre apport dans le projet :
> 
> - en pratique

C'est-à-dire ?

> - dans l’organisation

Mise en place d'un GitHub Project et de sa configuration, du repository, d'une bonne partie des User Stories, des EPICS etc.

### 10. Séance 3 — Git

> Expliquer votre usage de Git :
> 
> - format de noms de commits

Aucun format particulier n'est utilisé pour le nommage des commits, je me contente d'un titre descriptif et étoffe les différents points dans le commentaire associé du commit.

> - nombre de commits

Voir repository.

> - utilisation de branches

J'utilise tout le temps une branche lorsque je travaille sur une fonctionnalité spécifique, de sorte à ne pas casser le code principal et ne pas interférer avec de que font les autres. Une fois ma fonctionnalité développée, je la teste (j'essaye de la faire tester par les autres membres de l'équipe et la faire valider) puis seulement elle est fusionnée dans la branche `dev`, qui ele-même sera enfin ajoutée à `main` une fois que l'application sera dans un état jugé suffisant pour l'évaluation.

> - autres éléments pertinents

---

## Bonus

> Lister et expliquer, avec liens github, les éléments valorisants, par exemple:
> 
> - Quantité de travail exceptionnelle
> 
> - Qualité du travail remarquable
> 
> - Concepts avancés bien utilisés
> 
> - Réalisation particulièrement intéressante → *ajouter lien GitHub*
> 
> - Explications claires et structurées
> 
> - Description sous forme de User Story

### *Exemples supplémentaires possibles :*

> - Application communiquant via des sockets
> 
> - Application exploitant une base de données
> 
> - Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
> 
> - Programmation concurrente
> 
> - Packaging complet d’une application (exécutable autonome)
> 
> - Mise en place d’un système de logs adéquat
> 
> - Workflow collaboratif Git (branches parallèles)
> 
> - Automatisation d’étapes DevOps (CI/CD)
> 
> - Pipeline avec GitHub Actions
> 
> - Script automatisant des tâches système
> 
> - ...

---

Dernière mise à jour : 22 décembre 2025