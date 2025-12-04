# Cahier des charges – Projet Python

## 1. Contexte et définition du problème

*Décrire le client ou l'utilisateur, son activité, le problème à résoudre et l'environnement du projet.*

> ⛔ AI slop : Cette section n'a pas sollicité d'IA pour sa rédaction

Chef Gaston Gourmet est le fondateur et chef étoilé du restaurant « La Bonne Fourchette ».

Actuellement, les réservations pour ce restaurant sont gérées avec le téléphone ainsi qu'un carnet en cuir, à l'ancienne. Ce système présente cependant de limites qui impactent le bon fonctionnement du restaurant. Le carnet vieillit, perd des pages, les employés manquent parfois de rigueur et discipline en omettant de noter un nom de famille à un client qui réserve, donc il est déjà arrivé que deux réservations soient faites au même nom pour une seule table ou d'autres accidents de ce genre.

Pour résumer, le système actuel laisse aux employés la possibilité de prendre des raccourcis lors de l'enregistrement d'une réservation qui peuvent parfois créer des problèmes.

## 2. Objectifs du projet

L’application a pour objectif de simplifier la gestion des réservations de tables dans le restaurant du chef Gaston.  
Elle permet de centraliser toutes les informations de réservation (nom du client, date, heure, nombre de personnes) afin d’éviter les oublis, les erreurs ou les doubles réservations.

## 3. Périmètre et limites

*Préciser ce qui est inclus et exclu du projet, ainsi que les utilisateurs concernés.*

> ⛔ AI slop : Cette section n'a pas sollicité d'IA pour sa rédaction

Les seuls utilisateurs de ce projet seraient le chef lui-même (donc le client) ainsi que les serveurs de son restaurant, soit toute personne prenant en charge la réservation d'une table par un client.

Le projet restera exclusivement dans le restaurant « La Bonne Fourchette ». Effectivement, puisque le système prendra notamment en compte le nombre de tables du restaurant ainsi que ses horaires d'ouverture, il ne pourra pas être exporté et utilisé dans un autre restaurant puisque ces paramètres ne seront pas applicables. Le projet pourrait dans un avenir prochain utiliser des paramètres variables, qui seraient spécifiés par son utilisateur, mais dans un premier temps, nous comptons utiliser des constantes propres au restaurante « La Bonne Fourchette ».

Le système vise donc à enregistrer les réservations faites pour les tables du restaurant. Les cibles seront donc :

| Cible                  | Justification                                      |
| ---------------------- | -------------------------------------------------- |
| Employés du restaurant | Ce seront les seuls utilisateurs de l'application. |

## 4. Fonctionnalités attendues

*Lister les fonctions principales (obligatoires) et secondaires (optionnelles).  
Pour chaque fonction, décrire brièvement l'utilisateur concerné et le résultat attendu.  
Si pertinent, des maquettes peuvent aider.*

> ⛔ AI slop : Cette section n'a pas sollicité d'IA pour sa rédaction

**Fonctionnalités basiques**

- Lister l'ensemble des réservations actuellement encodées pour un certain jour dans l'application ;

- Ajouter une réservation avec les infos suivantes :
  
  - Nom complet (famille + prénom) ;
  
  - Enfants (pour chaises hautes) ;
  
  - Heures ;
  
  - Jour ;
  
  - Nombre de convives ;
  
  - Tablé éventuellement convoitée ;
  
  - Commentaire éventuel.
  
  Chaque réservation se verra attribuée un numéro qui sera automatiquement incrémenté.

- Supprimer une réservation, en spécifiant l'identifiant de celle-ci ;

- Prise en compte des allergies alimentaires d'un des convives, soit lorsqu'un employé encode une réservation, il sera invité à dresser une liste de toutes les allergies alimentaires auxquelles les convives de cette réservation sont susceptibles d'être allergiques.

**Fonctionnalités avancées**

- Prendre en compte les horaires d'ouverture du restaurant (jours et heures) lorsqu'un réservation est sur le point d'être ajouté, de sorte à ne pas en encoder une qui est hors des horaires des restaurants ;

- Tenir compte des tables déjà occupées, pour éviter qu'une table soit donc réservée à deux noms ;

- Y a-t-il encore des chaises pour enfants disponibles dans le restaurant, car ce dernier dispose d'un stock limité et doit donc être en mesure de vérifier, pour un client souhaitant en utiliser une pour son enfant, qu'il y en ait encore au moment de la réservation ;

- Une greylist qui mette en évidence les clients qui ont eu tendance à réserver pour ne finalement pas venir sans même prendre la peine d'annuler ;

- Une blacklist marquant les clients qui ne sont plus les bienvenus dans le restaurant ;

- Notes du staff sur les habitudes des clients, de sorte à pouvoir récompenser les clients fidèles.

## 5. Contraintes techniques et autres

### Contraintes techniques

- L’application doit être développée entièrement en Python ;    
- Les réservations et données doivent être enregistrées dans un format libre et ouvert, de sorte à ce que lorsque l'application est arrêtée, ces dernières ne soient pas perdues et puissent être récupérées lorsque l'application est redémarrée le lendemain ;
- Le programme doit pouvoir fonctionner sur tout ordinateur grand public, à savoir Windows, MacOS et distribution Linux basée sur la dernière version d'Ubuntu LTS ;
- Éventuellement automatiser l'installation de l'application sur n'importe quel ordinateur, de sorte à ce qu'un informaticien ne soit pas requis en cas de changement de machine.

### Contraintes fonctionnelles

- Les réservations doivent être sauvegardées automatiquement, soit dans une base de données ou dans des fichiers, pour les raisons expliquées précédemment ;
- L’interface doit être simple d’utilisation et adaptée à une utilisation locale, de sorte à ce qu'un connexion internet ne soit pas requise pour opérer l'application.

### Contraintes de temps et de budget

- Le projet doit être réalisé en 4 à 6 semaines maximum.  
- Aucune dépense ne doit être engagée de la part des développeurs : Tous les outils utilisés doivent être gratuits ou open source. L'accent sera donc particulièrement mis sur l'utilisation de technologies libres plutôt que propriétaires gratuites, de sorte à ne pas dépendre des décisions d'une entreprise externe.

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

> 🐱 [Le Chat](https://chat.mistral.ai/) a été utilisé pour rédiger ces scénarios ainsi que la plupart de leurs critères de validation.

1. Réservation standard : *« Un client appelle pour réserver une table pour 4 personnes un samedi soir à 20h. »*
   
   - [ ] L’application doit permettre d’enregistrer la réservation avec :
     
     - Nom du client.
     - Nombre de personnes (4).
     - Date et heure (samedi 20h).
     - Table disponible (capacité ≥ 4).

2. Réservation avec contraintes alimentaires : *« Un client réserve une table pour 2 personnes et indique une allergie aux noix et une préférence végétarienne. »*
   
   - [ ] Les contraintes alimentaires doivent être enregistrées et visibles par le personnel.
   
   - [ ] Le système doit permettre d’ajouter plusieurs allergies.
   
   - [ ] Les contraintes doivent apparaître sur la fiche de détail de la réservation.

3. Réservation pour un événement spécial : « *Un client réserve pour un anniversaire avec 10 personnes et demande une table spécifique (près de la fenêtre) et un menu spécial. »*
   
   - [ ] Le type de réservation ("Anniversaire") doit être enregistré.
   
   - [ ] Le commentaire ("près de la fenêtre") doit être visible.
   
   - [ ] Le système doit vérifier la disponibilité d’une table pour 10 personnes.

4. Annulation de réservation : *« Un client annule sa réservation 24h avant l’heure prévue. »*
   
   - [ ] Le système doit permettre d’annuler une réservation existante.
   
   - [ ] La table doit être libérée et disponible pour d’autres réservations.
   
   - [ ] Le client doit recevoir une confirmation d’annulation.

5. Réservation en heure de pointe : *« Un client tente de réserver une table pour 6 personnes un vendredi soir à 20h, alors que le restaurant est presque complet. »*
   
   - [ ] Le système doit indiquer les tables disponibles (ou l’indisponibilité).
   
   - [ ] Si aucune table n’est disponible, le système doit proposer des alternatives (ex: 19h ou 21h).

6. Réservation avec enfants : *« Un client réserve une table pour 2 adultes et 3 enfants, et demande un siège bébé. »*
   
   - [ ] Le nombre d’enfants doit être enregistré.
   
   - [ ] Le commentaire ("siège bébé") doit être visible.
   
   - [ ] Le système doit vérifier la capacité totale (2 + 3 = 5 personnes).

7. Réservation par un client habitué : *« Un client habitué (déjà dans la base de données) réserve une table et demande sa table préférée (n°7). »*
   
   - [ ] Le système doit reconnaître le client et proposer sa table préférée (n°7).
   
   - [ ] Si la table est disponible, elle doit être attribuée automatiquement.

8. Réservation en double : *« Un employé essaie d’enregistrer une réservation pour une table déjà réservée à la même heure. »*
   
   - [ ] Le système doit détecter le conflit et afficher un message d’erreur.
   
   - [ ] La réservation ne doit pas être enregistrée.

9. Réservation sans contraintes : *« Le système doit permettre une réservation "minimale" (sans allergies, commentaires, etc.). »*
   
   - [ ] Le système doit permettre une réservation "minimale" (sans allergies, commentaires, etc.).
   
   - [ ] La réservation doit être enregistrée correctement.

10. Réservation avec heure invalide : *« Un client tente de réserver une table à 23h, alors que le restaurant ferme à 22h30. »*
    
    - [ ] Le système doit refuser la réservation et afficher un message clair.
    
    - [ ] Les horaires d’ouverture doivent être vérifiés automatiquement.

11. Réservation pour un groupe important : *« Un client réserve pour un groupe de 15 personnes et demande une configuration spéciale (tables regroupées). »*
    
    - [ ] Le système doit vérifier la capacité totale du restaurant.
    
    - [ ] Si possible, le système doit proposer une configuration de tables adaptée.

12. Réservation avec modification : « Un client modifie sa réservation (changement d’heure ou de nombre de personnes). »
    
    - [ ] Le système doit permettre de modifier une réservation existante.
    
    - [ ] Les modifications doivent être enregistrées et confirmées.

13. Réservation sans client : *« Un employé oublie d’enregistrer le nom du client. »*
    
    - [ ] Le système doit exiger un nom de client pour valider la réservation.
    
    - [ ] Un message d’erreur doit s’afficher si le champ est vide.

14. 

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
