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

- `V0` — Application web académique couvrant la gestion des clients, des employés, des chantiers et de leur cycle de vie, des équipes et de leurs affectations, ainsi que le tableau de bord et le suivi des retards.
- `V1` — Évolutions suivant la V0.
- `V2` — Évolutions fonctionnelles futures.
- `TBD` — Version restant à déterminer.
- `OUT` — Fonctionnalité hors périmètre.

La gestion des tâches de chantier reste en réserve.

### Entrepreneur

- `V0` Introduire les données d'un chantier
- `V0` Introduire les données d'un Client
- `V0` Consulter et modifier les données d'un client
- `V0` Créer un employé
- `V0` Consulter et modifier les données d’un employé
- `V0` Rechercher un employé par nom ou prénom et filtrer la liste des employés par rôle ou par statut (actif ou inactif)
- `V0` Créer, consulter et modifier une équipe (proposition à valider pour cet acteur)
- `V0` Rechercher une équipe par nom d’équipe et filtrer la liste des équipes par statut (active ou inactive), dans le cadre de la consultation proposée pour cet acteur
- `V0` Gérer la composition et désactiver une équipe (proposition à valider pour cet acteur)
- `V0` Désactiver un employé
- `V0` Repérer les équipes qui nécessitent un nouveau chef d’équipe
- `V0` Identifier les chantiers nécessitant un nouveau chef de chantier
- `V2` Gérer les rendez vous avec le client
- `TBD` Contacter facilement les différents acteur lié au chantier (Client, chef de chantier, chef d'équipe, ouvrier)
- `V0` Affecter un chef de chantier
- `V0` Consulter les informations d'un chantier
- `V0` Modifier les informations d'un chantier
- `V0` Modifier le statut d'un chantier
- `V0` Associer un client à un chantier
- `V0` Consulter le nombre de jours restants
- `V0` Identifier les chantiers en retard
- `V0` Consulter les statistiques des chantiers dans un tableau de bord
- `V2` Consulter les notes de chantier
- `TBD` Rajouter une notes informative sur le chantier
- `TBD` Retrouver un agenda de rendez vous lié au chantier (acheminement de marchandise, rdv professionel)
- `V2` Rajouter une intempérie

### Chef de chantier

- `TBD` Contacter facilement les différents acteur lié au chantier (Client, chef d'équipe, ouvrier)
- `V0` Affecter une ou plusieurs équipes à un chantier
- `V0` Retirer une affectation (proposition à valider)
- `TBD` Retrouver les données lié aux chantiers (metrics, notes, lieux, nombre de jour restant, etc.)
- `TBD` Mettre à jour les tâches (créer, ajouter, modifier, assigner)
- `TBD` Affecter des équipes à une tache.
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

## 3. Entités métier (V0)

- `V0` — `Client`, commanditaire des travaux.
- `V0` — `Employee`, membre du personnel de l’entreprise.
- `V0` — `ConstructionSite`, chantier suivi.
- `V0` — `Team`, équipe de l’entreprise pouvant être affectée à des chantiers.

### Énumérations

- `EmployeeRole` représente les rôles au sein de l’entreprise (`SiteManager`, `TeamLeader`, `Worker`).
- `ConstructionSiteStatus` représente le statut actuel du chantier (`Pending`, `InProgress`, `Completed`,`Draft`).
- `ReplacementAlertStatus` représente le statut d’alerte calculé pour un chantier ou une équipe.

## 4. Propriétés et types (V0)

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

| Propriété     | Type C#        | Obligatoire | Défaut | Description          |
| ------------- | -------------- | ----------- | ------ | -------------------- |
| `Id`          | `int`          | oui         | -      | Identifiant unique   |
| `LastName`    | `string`       | oui         | -      | Nom                  |
| `FirstName`   | `string`       | oui         | -      | Prénom               |
| `PhoneNumber` | `string`       | oui         | -      | Numéro de téléphone  |
| `Mail`        | `string`       | oui         | -      | Email                |
| `Role`        | `EmployeeRole` | oui         | -      | Rôle de l’employé    |
| `Team`        | `Team?`        | non         | `null` | Équipe de l’ouvrier  |
| `IsActive`    | `bool`         | oui         | `true` | Employé actif ou non |

### Team

| Propriété    | Type C#    | Obligatoire | Défaut | Description          |
| ------------ | ---------- | ----------- | ------ | -------------------- |
| `Id`         | `int`      | oui         | -      | Identifiant unique   |
| `Name`       | `string`   | oui         | -      | Nom de l’équipe      |
| `TeamLeader` | `Employee` | oui         | -      | Chef d’équipe        |
| `IsActive`   | `bool`     | oui         | `true` | Activité de l’équipe |

### ConstructionSite

La colonne « Obligatoire » indique si la propriété doit avoir une valeur dès la création. Les règles de transition précisent quelles propriétés optionnelles en brouillon deviennent obligatoires ensuite.

| Propriété          | Type C#                  | Obligatoire | Défaut     | Description                       |
| ------------------ | ------------------------ | ----------- | ---------- | --------------------------------- |
| `Id`               | `int`                    | oui         | -          | Identifiant unique                |
| `Name`             | `string`                 | oui         | -          | Nom                               |
| `Note`             | `string?`                | non         | -          | Note secondaire                   |
| `Status`           | `ConstructionSiteStatus` | oui         | `Draft`    | Statut actuel du chantier         |
| `PlannedStartDate` | `DateOnly?`              | non         | `null`     | Date de début prévue              |
| `ActualStartDate`  | `DateOnly?`              | non         | `null`     | Date de début réelle              |
| `PlannedEndDate`   | `DateOnly?`              | non         | `null`     | Date de fin prévue                |
| `ActualEndDate`    | `DateOnly?`              | non         | `null`     | Date de fin réelle                |
| `SiteManager`      | `Employee?`              | non         | `null`     | Employé qui gère le chantier      |
| `Client`           | `Client?`                | non         | `null`     | Commanditaire du chantier         |
| `Location`         | `string?`                | non         | `null`     | Lieu du chantier                  |
| `Teams`            | `List<Team>`             | non         | Liste vide | Équipes affectées au chantier     |
| `IsStartDelayed`   | `bool`                   | Calculé     | -          | Indicateur de retard au démarrage |
| `IsEndDelayed`     | `bool`                   | Calculé     | -          | Indicateur de retard à la fin     |

Proposition à confirmer pour la V0. Ajouter `CreatedAt` de type `DateTimeOffset`, renseigné automatiquement en UTC à la création du chantier, dès sa création en mémoire.

### EmployeeRole

| Propriété     | Description                  |
| ------------- | ---------------------------- |
| `SiteManager` | Dirige le chantier           |
| `TeamLeader`  | Dirige une équipe d’ouvriers |
| `Worker`      | Ouvrier                      |

### ConstructionSiteStatus

| Propriété    | Description |
| ------------ | ----------- |
| `Pending`    | Programmé   |
| `InProgress` | En cours    |
| `Completed`  | Terminé     |
| `Draft`      | Brouillon   |

### ReplacementAlertStatus

| Propriété              | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| `SiteManagerToReplace` | Un chantier non terminé a un chef de chantier inactif. |
| `TeamLeaderToReplace`  | Une équipe active a un chef d’équipe inactif.          |

## 5. Relations et cardinalités (V0)

```mermaid
classDiagram
    Client "0..1" -- "0..*" ConstructionSite : possède
    Employee "0..1" -- "0..*" ConstructionSite : dirige
    Employee "1" -- "0..*" Team : dirige une équipe
    Team "0..1" -- "0..*" Employee : regroupe des ouvriers
    Team "0..*" -- "0..*" ConstructionSite : est affectée
```

Un client et un employé peuvent chacun être associés à zéro ou plusieurs chantiers. Un brouillon peut avoir zéro ou un client et zéro ou un chef de chantier. À partir du statut `Pending`, il doit avoir exactement un client et un chef de chantier. La désactivation du chef de chantier conserve l’affectation existante.

Une équipe a exactement un chef, qui peut diriger plusieurs équipes. Une équipe peut regrouper zéro ou plusieurs ouvriers. Un ouvrier appartient à zéro ou une équipe. Un chantier peut accueillir plusieurs équipes et une même équipe peut être affectée à plusieurs chantiers simultanément.

## 6. Règles métier (V0)

### Gestion des dates

- Si les deux dates prévues sont renseignées, la date de fin prévue doit être supérieure ou égale à la date de début prévue.
- Si la date de fin réelle est renseignée, la date de début réelle doit l’être aussi, et la fin doit être à la même date ou après le début.
- Les dates prévues peuvent être dans le futur.
- Les dates réelles ne peuvent pas être dans le futur.
- Un chantier peut commencer avant sa date de début prévue.

### Gestion des retards

- Un chantier est en retard au démarrage si :
  - Sa date de début réelle est postérieure à sa date de début prévue.
  - Sa date de début prévue est dépassée et le chantier n'a pas encore commencé.
- Un chantier est en retard à la livraison si :
  - Sa date de fin réelle est postérieure à sa date de fin prévue.
  - Sa date de fin prévue est dépassée et le chantier n'est pas encore terminé.
- Les indicateurs de retard sont calculés automatiquement.
- Aucun retard n'est calculé en l'absence de la date prévue correspondante.
- Les chantiers à l'état Draft ne sont pas considérés en retard.

### Tableau de bord

- Afficher les alertes « Chef de chantier à remplacer » et « Chef d’équipe à remplacer », leur date limite et un lien vers la fiche concernée. Signaler les alertes dont le délai est dépassé.
- Afficher le nombre de chantiers par statut.
- Lister les chantiers signalés par `IsStartDelayed` ou `IsEndDelayed`. Afficher chaque chantier une seule fois et indiquer les deux types de retard lorsqu’ils sont présents.
- Inclure les retards constatés après le démarrage ou la livraison en appliquant les règles de gestion des retards.

### Alertes de remplacement

- La désactivation du chef déclenche une alerte pour chaque chantier non terminé ou équipe active dont il est responsable.
- L’entrepreneur dispose de sept jours calendaires à compter de la date de désactivation pour affecter un remplaçant actif ayant le rôle requis. La date de désactivation doit être conservée pour calculer l’échéance.
- L’alerte disparaît lorsque le chef est remplacé, ou lorsque le chantier est terminé ou l’équipe désactivée. Si l’échéance est dépassée et que l’alerte est toujours ouverte, elle reste visible avec la mention « Délai dépassé ».
- Dès la désactivation du chef, le chantier concerné ne peut pas être démarré et l’équipe concernée ne peut recevoir aucune nouvelle affectation. Les affectations existantes sont conservées.

### Gestion des employés

- Seul un employé actif ayant le rôle SiteManager
  peut être affecté comme chef de chantier.
- Un employé peut être désactivé à tout moment, même s’il dirige une ou plusieurs équipes.
- Tout chantier non terminé dont le responsable est
  inactif nécessite un nouveau chef de chantier.
- Un chantier ne peut pas être démarré si son
  chef de chantier est inactif.
- Les affectations des chantiers terminés sont
  conservées pour préserver l'historique.

### Gestion des équipes

- Une équipe a un nom et un chef dès sa création. Elle peut être créée sans ouvrier.
- Seul un employé actif ayant le rôle `TeamLeader` peut être désigné comme chef d’équipe.
- Seul un employé actif ayant le rôle `Worker` peut être ajouté comme ouvrier à une équipe. Un ouvrier ne peut appartenir qu’à une seule équipe à la fois.
- La désactivation d’un employé conserve son lien avec l’équipe. Une équipe active dont le chef devient inactif reste active et conserve ses affectations existantes. Toute nouvelle affectation à un chantier est bloquée jusqu’au remplacement du chef par un employé actif.
- L’entrepreneur peut remplacer le chef ou désactiver manuellement l’équipe depuis sa fiche. La désactivation automatique après sept jours reste une proposition à valider.
- Un employé qui dirige une ou plusieurs équipes ne peut quitter le rôle TeamLeader qu’après avoir été remplacé dans chacune de ces équipes.

### Affectation des équipes aux chantiers

- Seule une équipe active ayant un chef actif peut être affectée à un chantier au statut `Pending` ou `InProgress`.
- Une même équipe ne peut être affectée qu’une fois au même chantier.
- Une affectation peut être retirée tant que le chantier est programmé ou en cours. Les affectations des chantiers terminés sont conservées.
- La désactivation d’une équipe conserve ses affectations existantes et bloque les nouvelles.
- Le passage à `Pending` ou à `InProgress` reste possible sans équipe affectée.

### Gestion des statuts

#### Draft — Brouillon

- Tout chantier est initialement créé avec le statut Draft.
- Seul le nom du chantier est obligatoire comme information métier
  à la création.
- Les autres informations peuvent être renseignées progressivement.

Proposition à confirmer pour la V0. Autoriser la suppression manuelle d’un chantier au statut `Draft`, sans expiration automatique.

#### Pending — Programmé

Pour passer au statut Pending, le chantier doit posséder :

- Un nom.
- Un client.
- Un lieu.
- Un chef de chantier actif ayant le rôle SiteManager.
- Une date de début prévue.
- Une date de fin prévue.
- Des dates cohérentes entre elles.

#### InProgress — En cours

- Seul un chantier programmé peut être démarré.
- Le démarrage nécessite l'enregistrement de la date de début réelle.

#### Completed — Terminé

- Seul un chantier en cours peut être terminé.
- La clôture nécessite l'enregistrement de la date de fin réelle.

### Transitions de statut

- Aucun retour à un statut précédent n'est autorisé.
- Aucun statut intermédiaire ne peut être ignoré.

### Gestion des permissions (hors V0)

Les règles d'autorisation et de modification des données selon
le rôle de l'utilisateur seront définies dans une version ultérieure.

## 7. Diagramme de classes (V0)

Les relations et cardinalités sont présentées dans la section 5.

### Client

```mermaid
classDiagram
    class Client {
        -int _id
        -string _lastName
        -string _firstName
        -string _phoneNumber
        -string _email
        -string? _company
        -string? _note
        +UpdateNote(note : string) void
    }
```

### Employee

```mermaid
classDiagram
    class Employee {
        -int _id
        -string _lastName
        -string _firstName
        -string _phoneNumber
        -string _mail
        -EmployeeRole _role
        -Team? _team
        -bool _isActive
        +AssignRole(_role : EmployeeRole) void
        +AddTeam(team : Team) void
        +RemoveTeam() void
        +Deactivate() void
    }
```

### Team

```mermaid
classDiagram
    class Team {
        -int _id
        -string _name
        -Employee _teamLeader
        -bool _isActive
        +ChangeTeamLeader(teamLeader : Employee) void
        +Deactivate() void
    }
```

### ConstructionSite

```mermaid
classDiagram
    class ConstructionSite {
        -int _id
        -string _name
        -string? _note
        -ConstructionSiteStatus _status
        -DateOnly? _plannedStartDate
        -DateOnly? _actualStartDate
        -DateOnly? _plannedEndDate
        -DateOnly? _actualEndDate
        -List~Team~ _teams
        -Employee? _siteManager
        -Client? _client
        -string? _location
        +UpdateNote(note : string) void
        +AssignTeam(team: Team) void
        +RemoveTeam(team: Team) void
        +AssignClient(client: Client) void
        +AssignSiteManager(siteManager : Employee) void
        +UpdateLocation(location : string) void
        +SetPlannedStartDate(plannedStartDate : DateOnly) void
        +SetPlannedEndDate(plannedEndDate : DateOnly) void
        +Start(actualStartDate : DateOnly) void
        +Complete(actualEndDate : DateOnly) void
        +Schedule() void
        +bool /isStartDelayed
        +bool /isEndDelayed
    }
```

### Enumerate

```mermaid
classDiagram
    class EmployeeRole {
        <<enumeration>>
        SiteManager
        TeamLeader
        Worker
    }

    class ConstructionSiteStatus {
        <<enumeration>>
        Pending
        InProgress
        Completed
        Draft
    }
```

## 8. Scénarios de tests (V0)

### Refuser la programmation sans client

- **Étant donné** un chantier `Draft` nommé « Rénovation de toiture », avec un lieu renseigné, un chef de chantier actif ayant le rôle `SiteManager` et des dates prévues cohérentes. Aucun client ne lui est affecté.
- **Quand** on appelle `Schedule()`.
- **Alors** la programmation est refusée et le chantier reste `Draft`.

### Programmer un brouillon sans équipe

- **Étant donné** un chantier `Draft` avec un nom, un client, un lieu, un chef de chantier actif ayant le rôle `SiteManager`, des dates prévues cohérentes et aucune équipe affectée.
- **Quand** on appelle `Schedule()`.
- **Alors** le chantier passe à `Pending` et sa liste d’équipes reste vide.

### Refuser une date de fin prévue antérieure au début prévu

- **Étant donné** un chantier `Draft` dont le début prévu est le 15 juin et dont la fin prévue est le 20 juin.
- **Quand** on tente de modifier la fin prévue au 14 juin.
- **Alors** la modification est refusée et la fin prévue reste fixée au 20 juin.

### Démarrer un chantier programmé

- **Étant donné** un chantier `Pending` dont le chef de chantier est actif.
- **Quand** on appelle `Start()` avec la date du jour.
- **Alors** le chantier passe à `InProgress` et la date du jour est enregistrée comme début réel.

### Refuser le démarrage avec un chef de chantier inactif

- **Étant donné** un chantier `Pending` dont le chef de chantier a été désactivé après la programmation.
- **Quand** on appelle `Start()` avec la date du jour.
- **Alors** le démarrage est refusé, le chantier reste `Pending` et son début réel reste vide.

### Clôturer un chantier en cours

- **Étant donné** un chantier `InProgress` qui a réellement démarré hier.
- **Quand** on appelle `Complete()` avec la date du jour.
- **Alors** le chantier passe à `Completed` et la date du jour est enregistrée comme fin réelle.

### Refuser la clôture avant le démarrage

- **Étant donné** un chantier `Pending`.
- **Quand** on appelle `Complete()` avec la date du jour.
- **Alors** la clôture est refusée, le chantier reste `Pending` et sa fin réelle reste vide.

### Affecter une équipe active à un chantier programmé

- **Étant donné** un chantier `Pending` sans équipe affectée et une équipe active dont le chef est actif.
- **Quand** on appelle `AssignTeam()` avec cette équipe.
- **Alors** la liste des équipes du chantier contient cette équipe.

### Refuser une affectation en double

- **Étant donné** un chantier `Pending` auquel une équipe active ayant un chef actif est déjà affectée.
- **Quand** on appelle de nouveau `AssignTeam()` avec cette même équipe.
- **Alors** la seconde affectation est refusée et l’équipe figure une seule fois dans la liste.

### Afficher un chantier qui cumule deux retards

- **Étant donné** un chantier `Pending` qui a dépassé hier sa date de fin prévue et dont la date de début prévue est également passée.
- **Quand** on consulte la liste des chantiers en retard dans le tableau de bord.
- **Alors** le chantier apparaît une seule fois, avec les deux indicateurs de retard, au démarrage et à la livraison.
