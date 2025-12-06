# Page principale du projet

*Pour chacun des points, expliquer ce que vous avez réalisé et compléter de manière adéquate.*

---

Rappel ; Pour clone le wiki en local :

```shell
git clone git@github.com:jwillems202415/Projet_Dev_2.wiki.git
```

## Infos

### Membres du groupe

- Étudiant 1 — Gildas Kockerols
- Étudiant 2 — Jeremie Nsenda
- Étudiant 3 — Maxime Timmermans
- Étudiant 4 — Julien Willems

### Sujet du groupe

Le projet consiste à développer une application destinée à gérer les réservations de tables dans les restaurants du groupe dirigé par le chef Gaston. Cette application vise à faciliter l’organisation, optimiser l’occupation des tables et améliorer l’expérience des clients en simplifiant le processus de réservation.

---

## Validations individuelles

- [Validation Étudiant 1 – Gildas Kockerols](https://github.com/jwillems202415/Projet_Dev_2/wiki/Validation_Etudiant1)

- [Validation Étudiant 2 – Jeremie Nsenda](https://github.com/jwillems202415/Projet_Dev_2/wiki/Validation_Etudiant2)

- [Validation Étudiant 3 – Maxime Timmermans](https://github.com/jwillems202415/Projet_Dev_2/wiki/Validation_Etudiant3)

- [Validation Étudiant 4 – Julien Willems](https://github.com/jwillems202415/Projet_Dev_2/wiki/Validation_Etudiant4)  

---

## Projet

### 1. Rédiger un cahier des charges fonctionnel

#### 1.1 Cahier des Charges

Le client veut un outil lui permettant de rédiger et gérer les réservations de tables dans son restaurant. L'outil doit être efficace 
et simple d'utilisation.
 
[Lien vers le cahier des charges](https://github.com/jwillems202415/Projet_Dev_2/wiki/Cahier_des_charges)

#### Fournir le texte de la conversation réalisée avec le chatbot !

*Intégrer la conversation utilisée pour élaborer le cahier des charges. Il y  un bouton "partager en haut à gauche de la page de chat qui permet de télécharger la conversation.*  
→ *[Échange avec le bot](./Echange_Bot.md)*

---

### 2. Concevoir et modéliser une solution sur base d’un cahier des charges

#### 2.1 Diagrammes de classes

<img width="1214" height="673" alt="Dev II UML V3 drawio" src="https://github.com/user-attachments/assets/48fd3e4e-7bc8-4d22-bc39-d2e8d3503e25" />

#### 2.2 EPIC / User stories

*(+) L’application est découpée en EPIC et User Stories.*

| EPIC                         | Objectif                                                                                                                                                             |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gestion des réservations     | Remplacer le cahier physique par un système numérique pour créer, modifier et annuler des réservations.                                                              |
| Gestion des tables           | Visualiser et gérer les tables disponibles, leurs capacités et leurs emplacements.                                                                                   |
| Gestion du personnel         | Intégrer la disponibilité du staff pour optimiser l’attribution des réservations et des services.                                                                    |
| Tableau de bord et analytics | Fournir des insights pour améliorer la gestion du restaurant.                                                                                                        |
| Interface graphique          | Fournir une interface graphique à l'utilisateur facile à prendre en main, intuitive et fonctionnelle plutôt, de sorte à ne pas avoir recours à la ligne de commande. |

#### 2.3 Application obtenue

*(+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli).*

---

### 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques

*(+) Respect des bonnes pratiques : choix des variables, style PEP8, structures de contrôle claires, mise en page…*

#### 3.2 IDE et Linter

*(+) Utilisation d’un IDE avec un linter adéquatement configuré.*

#### 3.3 MVP

*(+) Un MVP a été réalisé.*

Le MVP visé est une application qui fonctionnerait, dans un premier temps, dans une ligne de commande. L'utilisateur lancerait l'application et plusieurs commandes lui seraient proposées pour intéragir avec l'application. Cette application doit être en mesure de réaliser les mêmes actions que le système précédent (un cahier en papier), à savoir :

- Montrer une liste de toutes les réservations ;

- Ajouter une nouvelle réservation avec des données ;

- Annuler (donc supprimer) une réservation.

#### 3.4 Interface console

*(+++) Programme Python interactif avec interface en ligne de commande claire et documentée.*

L'application sera effectivement réalisée dans un premier temps dans une interface de ligne de commande.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-04-11-10-15-image.png)

#### 3.5 Cohérence

*(+) Le code correspond aux diagrammes de classes.*

#### 3.6 Interface GUI

*(+++) Programme Python interactif avec interface graphique claire et ergonomique.*

#### 3.7 Fichiers

*(++) Manipulation de fichiers.*

Le MVP manipulera des fichiers JSON dans un premier temps plutôt que d'avoir recours à une base de donnée.

#### 3.8 Qualité

*(+++) Application de qualité : technique, stable, sans bug.*

---

### 4. Valider le code produit

#### 4.1 Testing

*(++) Tests réalisés, politique de tests et code coverage.*

---

### 5. Comprendre et participer à l’organisation d’un projet informatique

#### 5.1 Projet

*(++) Lister ce que vous avez réalisé ou non pour chacune des étapes d’un projet informatique :*  

1. *Analyse*  
2. *Planning*  
3. *Design*  
4. *Développement*  
5. *Testing*  
6. *Déploiement*  
7. *Maintenance*  
8. *Évaluation*

---

*Dernière mise à jour : 4 décembre 2025*
