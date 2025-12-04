# Cahier des charges – Projet Python

Rappel ; Pour clone le wiki en local :

```shell
git clone git@github.com:jwillems202415/Projet_Dev_2.wiki.git
```

## 1. Contexte et définition du problème

*Décrire le client ou l'utilisateur, son activité, le problème à résoudre et l'environnement du projet.*

> ⛔ AI slop : Cette section n'a pas sollicité d'IA pour sa rédaction

Chef Gaston Gourmet est le fondateur et chef étoilé du restaurant « La Bonne Fourchette ».

Actuellement, les réservations pour ce restaurant sont gérées avec le téléphone ainsi qu'un carnet en cuir, à l'ancienne. Ce système présente cependant de limites qui impactent le bon fonctionnement du restaurant. Le carnet vieillit, perd des pages, les employés manquent parfois de rigueur et discipline en omettant de noter un nom de famille à un client qui réserve, donc il est déjà arrivé que deux réservations soient faites au même nom pour une seule table ou d'autres accidents de ce genre.

Pour résumer, le système actuel laisse aux employés la possibilité de prendre des raccourcis lors de l'enregistrement d'une réservation qui peuvent parfois créer des problèmes.

## 2. Objectifs du projet

L’application a pour objectif de simplifier la gestion des réservations de tables dans le restaurant du chef Gaston.  
Elle permet de centraliser toutes les informations de réservation (nom du client, date, heure, nombre de personnes) afin d’éviter les oublis, les erreurs ou les doubles réservations.

La cible de l’application est unique : il s’agit du chef Gaston, seul utilisateur du système.  
L’interface est donc conçue pour être simple, intuitive et adaptée à ses besoins quotidiens, sans nécessiter de compétences techniques particulières.

## 3. Périmètre et limites

*Préciser ce qui est inclus et exclu du projet, ainsi que les utilisateurs concernés.*

> ⛔ AI slop : Cette section n'a pas sollicité d'IA pour sa rédaction

Les seuls utilisateurs de ce projet seraient le chef lui-même (donc le client) ainsi que les serveurs de son restaurant, soit toute personne prenant en charge la réservation d'une table par un client.

Le projet restera exclusivement dans le restaurant « La Bonne Fourchette ». Effectivement, puisque le système prendra notamment en compte le nombre de tables du restaurant ainsi que ses horaires d'ouverture, il ne pourra pas être exporté et utilisé dans un autre restaurant puisque ces paramètres ne seront pas applicables. Le projet pourrait dans un avenir prochain utiliser des paramètres variables, qui seraient spécifiés par son utilisateur, mais dans un premier temps, nous comptons utiliser des constantes propres au restaurante « La Bonne Fourchette ».

Le système vise donc à enregistrer les réservations faites pour les tables du restaurant. Les cibles seront donc :

| Cible                               | Justification                                                                                                                                                                                            |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tables                              | L'application doit tenir compte du nombre de tables occupées et disponibles du restaurant pour pouvoir donner suite ou non à une réservation.                                                            |
| Convives                            | Le système doit aussi prendre en compte le nombre de convives pour pouvoir déterminer quelles tables ont suffisamment de chaises/places pour pouvoir accueillier tout le monde.                          |
| Enfants                             | Le restaurant dispose d'un nombre limité de chaises hautes. Il faut prendre cette donnée en compte.                                                                                                      |
| Préférences                         | Le système devrait stocker pour chaque client une éventuelle préférence de table.                                                                                                                        |
| Occasions spéciales                 | Si une réservation est faite pour une occasion particulière qui implique une modification du service (comme une demande en mariage, un anniversaire etc.), il faut que le système prenne cela en compte. |
| Contraintes alimentaires            | Il est indispensable que pour une réservation, on puisse enregistrer les contraintes alimentaires, telles que les allergies ou intolérances éventuelles pour un convive particulier.                     |
| Serveur en charge                   | Quel serveur sera en charge de la table, de sorte à vérifier qu'il y ait suffisamment de personnel pour assurer un service performant pour l'ensemble des clients.                                       |
| Serveur ayant encodé la réservation | Le nom du serveur ayant encodé la réservation devrait être indiqué.                                                                                                                                      |

## 4. Fonctionnalités attendues

*Lister les fonctions principales (obligatoires) et secondaires (optionnelles).  
Pour chaque fonction, décrire brièvement l'utilisateur concerné et le résultat attendu.  
Si pertinent, des maquettes peuvent aider.*

> ⛔ AI slop : Cette section n'a pas sollicité d'IA pour sa rédaction

**Fonctionnalités basiques**

- Ajouter une réservation avec les infos suivantes :
  
  - Nom complet (famille + prénom) ;
  
  - Enfants (pour chaises hautes) ;
  
  - Heures ;
  
  - Jour ;
  
  - Nombre de convives ;
  
  - Tablé éventuellement convoitée ;
  
  - Commentaire éventuel.

- Supprimer une réservation ;

- Message de confirmation de réservation ;

- Prise en compte des allergies alimentaires d'un des convives.

**Fonctionnalités avancées**

- Prendre en compte les horaires d'ouverture du restaurant (jours et heures) ;

- Tenir compte des tables déjà occupées ;

- Y a-t-il encore des chaises pour enfants ;

- Warning pour les clients qui ne sont pas venues a leurs réservations passées ;

- Notes du staff sur les habitudes des clients ;

## 5. Contraintes techniques et autres

### Contraintes techniques

- L’application doit être développée entièrement en Python (≥ 3.10).    
- Les données seront stockées à l’aide d’une base de données intégrée.  
- Le programme doit pouvoir fonctionner sur tout ordinateur équipé de Python sans dépendances externes.

### Contraintes fonctionnelles

- Les réservations doivent être sauvegardées automatiquement dans une base de données.   
- L’interface doit être simple d’utilisation et adaptée à une utilisation locale.

### Contraintes de temps et de budget

- Le projet doit être réalisé en 4 à 6 semaines maximum.  
- Aucune dépense ne doit être engagée : tous les outils utilisés doivent être gratuits ou open source.

### Contraintes de maintenance

- Le code doit être bien commenté et organisé pour faciliter les mises à jour futures.  
- L’application doit être portable, c’est-à-dire exécutable sur tout poste disposant de Python ≥ 3.10.  
- Les fichiers de configuration et la base de données doivent être facilement modifiables sans intervention technique complexe.

## 6. Données, stockage et intégration

*Décrire les types de données, formats (CSV, JSON, base de données) et éventuelles intégrations externes.*

> ⛔ AI slop : Cette section n'a pas sollicité d'IA pour sa rédaction

Le stockage des données se fera dans un premier temps avec l'aide de fichier JSON, puisque c'est un format qui est très répandu et facile à exploiter. Cependant, s'il s'avère que la quantité de données explose rapidement, il ne sera pas à exclure qu'une base de données rudimentaire relationnelle (SQL) sera mise en place de sorte à grandement faciliter le stockage des informations.

## 7. Livrables et échéances

### **Livrables attendus**

À la fin du projet, plusieurs éléments devront être remis afin d’assurer la bonne compréhension, la maintenance et l’utilisation de l’application :

1. **Code source complet**
   
   - Ensemble des fichiers Python du projet.
   - Structure claire et code commenté pour faciliter la lecture et la maintenance.
   - Base de données préconfigurée avec quelques exemples de réservations.

2. **Documentation technique**
   
   - Explication de la structure du code.
   - Description des modules, classes et fonctions.
   - Guide d’installation et d’exécution de l’application sur un autre poste.

3. **Documentation utilisateur**
   
   - Manuel d’utilisation simple expliquant les étapes pour utiliser le programme (ajouter, supprimer, modifier, afficher une réservation).
   - Explications des messages d’erreur possibles.

4. **Rapport de projet**
   
   - Présentation du contexte, des objectifs et du déroulement du projet.
   - Explication des choix techniques (langage, outils, architecture).
   - Résumé des difficultés rencontrées et des améliorations possibles.

5. **Démonstration fonctionnelle**
   
   - Présentation pratique du fonctionnement de l’application.
   - Tests de toutes les fonctionnalités principales devant l’évaluateur ou le client (chef Gaston).

### **Échéances et jalons du projet**

**En cours d'écriture...**

| Étape     | Description                                                                     | Durée estimée    | Date prévisionnelle |
| --------- | ------------------------------------------------------------------------------- | ---------------- | ------------------- |
| Semaine 1 | Analyse du besoin et rédaction du cahier des charges et diagramme de classe UML | 7 jours          | Mardi 11/11/2025    |
| Semaine 2 | ...............................                                                 | ................ | …                   |
| Semaine 3 | ...............................                                                 | ................ | …                   |
| Semaine 4 | ...............................                                                 | ................ | …                   |
| Semaine 5 | ...............................                                                 | ................ | …                   |
| Semaine 6 | ...............................                                                 | ................ | …                   |

### **Remarque**

Les dates exactes seront ajustées en fonction de l’avancement du développement. Chaque jalon correspond à une étape de validation du projet avant de passer à la suivante.

## 8. Critères de validation / acceptation

*Préciser les critères permettant de juger le projet terminé et conforme.  
Exemples : rapidité, clarté, exactitude des résultats, conformité aux besoins.*

## 9. Ressources et responsabilités

*Indiquer qui fait quoi, quels outils sont utilisés et les ressources disponibles (temps, matériel, etc.).*

**Ressources disponible**

- Python ;

- VSCode / PyCharm ;

- SupaBase ;

- Draw.io ;

- Librairies Python :
  
  - datetime ;

## 10. Annexes

*Ajouter ici les maquettes, diagrammes, schémas, ou tout document complémentaire utile.*
