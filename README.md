# BuildTrack

BuildTrack est un projet pédagogique d’application de gestion et de suivi de chantiers. Son objectif est de développer les compétences nécessaires pour rejoindre une entreprise en 2027 comme développeur full stack junior, avec une spécialisation backend en C# et .NET.

La stack s’inspire des échanges avec un professionnel avec une entreprise. Les technologies seront introduites au fur et à mesure des besoins du projet.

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

## Stack cible

| Domaine                | Technologies et approches                   |
| ---------------------- | ------------------------------------------- |
| Backend                | C#, .NET 10, ASP.NET Core Web API           |
| Persistance            | Entity Framework Core, Microsoft SQL Server |
| Architecture           | Clean Architecture, DDD léger               |
| Frontend               | React, TypeScript                           |
| Tests                  | xUnit                                       |
| Versionnement et CI/CD | Git, GitHub, Azure DevOps                   |

## Démarche de développement

Chaque ticket part d’un besoin métier et de critères d’acceptation. L’approche est discutée avant l’implémentation, puis les tests et la revue de code servent à vérifier le résultat.

Le code utilise des noms explicites en anglais. Les commits suivent Conventional Commits et chaque commit porte sur un changement cohérent. Les secrets restent hors du dépôt.

## Documentation

- [ROADMAP.md](ROADMAP.md) centralise les objectifs, les tâches et leur avancement.
- [AGENTS.md](AGENTS.md) décrit le cadre pédagogique, les règles de revue de code et le déroulement des sessions.
- Le [journal de développement](docs/journal/) retrace les réalisations et les apprentissages par session.
- L’[analyse métier](docs/domain-analysis.md) présente le périmètre par acteur et par version, puis détaille la V0.
