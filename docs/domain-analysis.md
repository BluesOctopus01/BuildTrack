# BuildTrack — Analyse métier

## 1. Expression du besoin

### Contexte

Une entreprise familiale gère de plus en plus d’équipes et de chantiers. Elle a besoin de mieux structurer son suivi.

### Problèmes actuels

- Le suivi devient difficile. Certains chantiers sont confondus et des rendez-vous sont oubliés.
- L’agenda chargé complique l’organisation des livraisons.
- Le travail sur chantier est mal estimé.
- Le chef de chantier peine à remplacer un ouvrier absent lors des journées chargées.
- Les ouvriers se trompent parfois de chantier faute d’informations claires.

### Objectif de l’application

Centraliser le suivi des chantiers et présenter à chaque acteur les informations dont il a besoin dans son rôle.

### Bénéfices attendus

- Simplifier la gestion des chantiers et gagner du temps.
- Réduire les retards grâce à une communication plus claire.
- Mieux partager les informations entre les acteurs.

## 2. Périmètre fonctionnel

- `V0` — Prototype initial en C#, centré sur les chantiers et les clients.
- `V1` — Première application web fonctionnelle.
- `V2` — Évolutions fonctionnelles futures.
- `TBD` — Version restant à déterminer.
- `OUT` — Fonctionnalité hors périmètre.

### Entrepreneur

- `V0` Introduire les données d'un chantier
- `V0` Introduire les données d'un Client
- `V0` Créer un employé
- `V2` Gérer les rendez vous avec le client
- `TBD` Contacter facilement les différents acteur lié au chantier (Client, chef de chantier, chef d'équipe, ouvrier)
- `V0` Affecter un chef de chantier
- `V0` Consulter les informations d'un chantier
- `V0` Modifier les informations d'un chantier
- `V0` Modifier le statut d'un chantier
- `V0` Associer un client à un chantier
- `V0` Consulter le nombre de jours restants
- `V0` Identifier les chantiers en retard
- `V1` Consulter les statistiques des chantiers
- `V2` Consulter les notes de chantier
- `TBD` Rajouter une notes informative sur le chantier
- `TBD` Retrouver un agenda de rendez vous lié au chantier (acheminement de marchandise, rdv professionel)
- `V2` Rajouter une intempérie

### Chef de chantier

- `TBD` Contacter facilement les différents acteur lié au chantier (Client, chef d'équipe, ouvrier)
- `V2` Affecter une ou plusieurs équipes
- `TBD` Retrouver les données lié aux chantiers (metrics, notes, lieux, nombre de jour restant, etc.)
- `TBD` Mettre à jour les tâches (créer, ajouter, modifier, assigner)
- `V2` Affecter des équipes à une tache.
- `TBD` Valider l'avancement d'une tache.
- `TBD` Accéder à l'agenda du chantier
- `V2` Rajouter une intempérie

### Chef d'équipe

- `TBD` Prendre les présences des ouvriers
- `TBD` Prendre contact avec le chef de chantier
- `V2` Consulter les taches attribué à son équipe
- `TBD` Répartir le travail entre ses ouvriers
- `TBD` Signaler l'avancement de ses tâches
- `TBD` Consulter les échéances
- `TBD` Laisser une notes pour le chef de chantier (problème technique, manque de main-d'oeuvre, etc, blessures, demande de matériel)
- `V2` Vérifier son affectation (à un chantier, lieux, etc..)

### Ouvrier

- `V2` Vérifier son affectation (à un chantier, lieux, etc..)
- `TBD` Prendre contact avec le chef d'équipe

## 3. Entités métier (V0 et V2)

- `V0` — `Client`, commanditaire des travaux.
- `V0` — `Employee`, membre du personnel de l’entreprise.
- `V0` — `ConstructionSite`, chantier suivi.
- `V2` — `Team`, équipe affectée au chantier.

### Énumérations

- `EmployeeRole` représente les rôles au sein de l’entreprise (`SiteManager`, `TeamLeader`, `Worker`).
- `ConstructionSiteStatus` représente le statut actuel du chantier (`Pending`, `InProgress`, `Completed`,`Draft`).

## 4. Propriétés et types (V0 et V2)

### Client

| Propriété     | Type C#   | Obligatoire | Défaut | Description         |
| ------------- | --------- | ----------- | ------ | ------------------- |
| `Id`          | `int`     | oui         | -      | Identifiant unique  |
| `LastName`    | `string`  | oui         | -      | Nom                 |
| `FirstName`   | `string`  | oui         | -      | Prénom              |
| `PhoneNumber` | `string`  | oui         | -      | Numéro de téléphone |
| `Email`       | `string`  | oui         | -      | Email               |
| `Company`     | `string?` | non         | -      | Société             |
| `Note`        | `string?` | non         | -      | Note secondaire     |

### Employee

| Propriété     | Type C#        | Obligatoire | Défaut | Description                |
| ------------- | -------------- | ----------- | ------ | -------------------------- |
| `Id`          | `int`          | oui         | -      | Identifiant unique         |
| `LastName`    | `string`       | oui         | -      | Nom                        |
| `FirstName`   | `string`       | oui         | -      | Prénom                     |
| `PhoneNumber` | `string`       | oui         | -      | Numéro de téléphone        |
| `Mail`        | `string`       | oui         | -      | Email                      |
| `Role`        | `EmployeeRole` | oui         | -      | Rôle de l’employé          |
| `Team`        | `Team?`        | non         | `null` | `V2` — Équipe de l’employé |
| `IsActive`    | `bool`         | oui         | `true` | Employé actif ou non       |

### Team (V2)

| Propriété    | Type C#    | Obligatoire | Défaut | Description                  |
| ------------ | ---------- | ----------- | ------ | ---------------------------- |
| `Id`         | `int`      | oui         | -      | Identifiant unique           |
| `TeamLeader` | `Employee` | oui         | -      | Identifiant du chef d’équipe |
| `IsActive`   | `bool`     | oui         | `true` | Activité de l’équipe         |

### ConstructionSite

| Propriété          | Type C#                  | Obligatoire | Défaut  | Description                          |
| ------------------ | ------------------------ | ----------- | ------- | ------------------------------------ |
| `Id`               | `int`                    | oui         | -       | Identifiant unique                   |
| `Name`             | `string`                 | oui         | -       | Nom                                  |
| `Note`             | `string?`                | non         | -       | Note secondaire                      |
| `Status`           | `ConstructionSiteStatus` | oui         | `Draft` | Statut actuel du chantier            |
| `PlannedStartDate` | `DateOnly`               | oui         | -       | Date de début prévue                 |
| `ActualStartDate`  | `DateOnly?`              | non         | `null`  | Date de début réelle                 |
| `PlannedEndDate`   | `DateOnly`               | oui         | -       | Date de fin prévue                   |
| `ActualEndDate`    | `DateOnly?`              | non         | `null`  | Date de fin réelle                   |
| `SiteManager`      | `Employee?`              | non         | `null`  | Employé qui gère le chantier         |
| `Client`           | `Client`                 | oui         | -       | Commanditaire du chantier            |
| `Location`         | `string`                 | oui         | -       | Lieu du chantier                     |
| `Teams`            | `List<Team>`             | non         | -       | `V2` — Équipes affectées au chantier |
| `IsStartDelayed`   | `bool`                   | non         | -       | Indicateur de retard au démarrage    |
| `IsEndDelayed`     | `bool`                   | non         | -       | Indicateur de retard à la fin        |

### EmployeeRole

| Propriété     | Description                  |
| ------------- | ---------------------------- |
| `SiteManager` | Dirige le chantier           |
| `TeamLeader`  | Dirige une équipe d’ouvriers |
| `Worker`      | Ouvrier                      |

### ConstructionSiteStatus

| Propriété    | Description |
| ------------ | ----------- |
| `Pending`    | En attente  |
| `InProgress` | En cours    |
| `Completed`  | Fini        |
| `Draft`      | Brouillon   |

## 5. Relations et cardinalités (V0)

## 5. Relations et cardinalités (V0)

```mermaid
classDiagram
    Client "1" -- "0..*" ConstructionSite : possède
    Employee "0..1" -- "0..*" ConstructionSite : dirige
```

## 6. Règles métier (V0)

## 7. Diagramme de classes (V0)

## 8. Scénarios de tests (V0)
