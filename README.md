# BuildTrack

BuildTrack est un projet personnel et académique indépendant, sans affiliation avec Thomas & Piron ICT. L’application porte sur la gestion et le suivi de chantiers. Son objectif est de développer les compétences nécessaires pour rejoindre une entreprise en 2027 comme développeur full stack junior, avec une spécialisation backend en C# et .NET.

Le projet sert aussi de préparation au stage en développement backend chez Thomas & Piron ICT en février 2027.

## Fonctionnalités prévues

- Créer et gérer les chantiers, suivre leurs dates, leur statut et l’avancement des travaux.
- Gérer les clients, les tâches et leurs échéances, ainsi que l’affectation des équipes.
- Repérer les chantiers en retard et consulter des statistiques dans un tableau de bord.
- Gérer les utilisateurs, leurs rôles et leurs permissions.

## État du projet

Le dépôt est en phase d’initialisation. Le fichier `global.json` fixe la version de référence du SDK à `10.0.100` et autorise une bande de fonctionnalités plus récente de .NET 10.0 via `latestFeature`. L’application et les tests restent à créer.

Pour vérifier que le SDK attendu est disponible, lance cette commande depuis la racine du dépôt.

```bash
dotnet --version
```

## Stack technique

| Domaine | Technologies et approches |
| --- | --- |
| Frontend | Angular, TypeScript |
| Backend | ASP.NET Core Web API, .NET 10 |
| Accès aux données | Dapper et repositories |
| Base de données | Microsoft SQL Server |
| Architecture backend | Clean Architecture avec API, Core et Infrastructure, Light DDD lorsque pertinent |
| Versionnement | Git et GitHub |
| CI/CD | Azure DevOps dans une phase ultérieure |

BuildTrack utilise la syntaxe Angular `@if`, `@for` et `@switch`, les services Angular pour gérer l’état et `HttpClient` pour appeler l’API. Les contraintes académiques excluent Entity Framework Core, NgRx et Redux. L’étude d’Entity Framework Core relève de la préparation au stage. BuildTrack utilise une seule application Angular.

## Démarche de développement

Après l’analyse métier et les maquettes, chaque fonctionnalité commence dans Angular avec des données fictives fournies par des services. L’intégration progressive avec l’API C# et SQL Server commence dès la première fonctionnalité pour travailler le backend avant le stage.

Chaque ticket part d’un besoin métier et de critères d’acceptation. L’approche est discutée avant l’implémentation, puis les tests et la revue de code servent à vérifier le résultat.

Le code utilise des noms explicites en anglais. Les commits suivent Conventional Commits et chaque commit porte sur un changement cohérent. Les secrets restent hors du dépôt.

## Documentation

- [ROADMAP.md](ROADMAP.md) centralise les objectifs, les tâches et leur avancement.
- [AGENTS.md](AGENTS.md) décrit le cadre pédagogique, les règles de revue de code et le déroulement des sessions.
- Le [journal de développement](docs/journal/) retrace les réalisations et les apprentissages par session.
- L’[analyse métier](docs/domain-analysis.md) présente le périmètre par acteur et par version, puis détaille la V0.
- La [conception UI/UX](docs/ux-ui-design.md) recense les écrans de la V0 et accueillera les parcours utilisateur et les maquettes.
