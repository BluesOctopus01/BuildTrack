# BuildTrack — Analyse métier

## 1. Expression du besoin

### Contexte

Une entreprise familiale commence à multiplier ses équipes et ses chantiers, et à besoin de plus de structure.

### Problématique actuelle

- Les chantiers se mutiplient et le suivi devient difficile, certains chantiers sont confondus et certain rdv sont oubliés.
- L'agenda est trop chargé, la mauvaise organisation rends difficile le bon acheminement des marchandises.
- Le travail sur chantier est mal estimé.
- Le chef de chantier aimerait gérer plus efficacement ses équipes pour remplacer les ouvriers malades lors de grosses journé.
- Les ouvriers se trompe de chantier, manque d'information clair.

### Objectif de l'application

```
Centraliser la gestion de chantier dans une application, disponible à chaque niveau (`Entrepreneur`,`Chef de chantier`, `Chef d'équipe`,`Ouvrier`) et adapter à l'utilisation de chacun.
```

### Bénéfices attendu

- Meilleurs gestion de chantier
- Moins de retard car communication plus clair.
- Plus de compréhension à tout les niveaux.
- Gain de temps sur la gestion.

## 2. Périmètre fonctionnel

- `V0` — Prototype initial en C#, centré sur les chantiers et les clients.
- `V1` — Première application web fonctionnelle.
- `V2` — Évolutions fonctionnelles futures.
- `TBD` — Version restant à déterminer.
- `OUT` — Fonctionnalité hors périmètre.

### Entrepeneur

- `V0` Introduire les données d'un chantier
- `V0` Introduire les données d'un Client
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

## 3. Entités métier (V0 uniquement)

Client : Commanditaire des travaux
Employee : Représente un membre du personnel de l'entreprise
ConstructionSite : Représente le chantier suivi
Team : Equipe affecté au chantier

Enumération
EmployeeRole : Représente les rôles aux seins de l'entreprises (SiteManager, TeamLeader, Worker)
ConstructionSiteStatus : Représente le status actuel du chantier (Pending, Started, LateStart, Late, Draft)

## 4. Propriétés et types (V0 uniquement)

### Client

| Propriété   | Type C# | Obligatoire | Défaut | Description        |
| ----------- | ------- | ----------- | ------ | ------------------ |
| Id          | int     | oui         | -      | identifiant unique |
| Name        | string  | oui         | -      | nom                |
| FirstName   | string  | oui         | -      | prénom             |
| PhoneNumber | string  | oui         | -      | num téléphone      |
| Mail        | string  | oui         | -      | Email              |
| Compagny    | string  | non         | -      | Société            |
| Note        | string? | non         | -      | Note secondaire    |

### Employee

| Propriété   | Type C# | Obligatoire | Défaut | Description          |
| ----------- | ------- | ----------- | ------ | -------------------- |
| Id          | int     | oui         | -      | identifiant unique   |
| Name        | string  | oui         | -      | nom                  |
| FirstName   | string  | oui         | -      | prénom               |
| PhoneNumber | string  | oui         | -      | num téléphone        |
| Mail        | string  | oui         | -      | Email                |
| IsActive    | bool    | oui         | true   | Employé actif ou non |

### Team

| Propriété | Type C# | Obligatoire | Défaut | Description          |
| --------- | ------- | ----------- | ------ | -------------------- |
| Id        | int     | oui         | -      | identifiant unique   |
| Name      | string  | non         | -      | nom d'équipe         |
| IsActive  | bool    | oui         | true   | Activité de l'équipe |

### ConstructionSite

| Propriété         | Type C#                | Obligatoire | Défaut  | Description                      |
| ----------------- | ---------------------- | ----------- | ------- | -------------------------------- |
| Id                | int                    | oui         | -       | identifiant unique               |
| Name              | string                 | oui         | -       | nom                              |
| Note              | string?                | non         | -       | Note secondaire                  |
| Status            | ConstructionSiteStatus | oui         | 'Draft' | Status actuel du chantier        |
| StartDatePlanned  | DateOnly               | oui         | -       | Date Prévue de debut de chantier |
| StartDate         | DateOnly?               | non         | now     | Date de debut de chantier        |
| FinishDatePlanned | DateOnly               | oui         | -       | Date Prévue de fin de chantier   |
| FinishDate        | DateOnly?               | non         | now     | Date de fin de chantier          |
| SiteManager       | SiteManager            | oui         | -       | Employé qui gère le chantier     |

## 5. Relations et cardinalités (V0 uniquement)

## 6. Règles métier (V0 uniquement)

- Un chantier doit avoir un chef de chantier affecté pour passer de Brouillon à Programmé.

## 7. Diagramme de classes (V0 uniquement)

## 8. Scénarios de tests (V0 uniquement)
