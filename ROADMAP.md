# BuildTrack — Roadmap

## Objectif

Développer une application full stack de gestion et de suivi de chantiers afin d'acquérir les compétences nécessaires pour intégrer une entreprise en tant que développeur junior C#/.NET en 2027.

Le projet s'inspire de l'environnement technique de Thomas & Piron.

L'objectif prioritaire est l'apprentissage et l'autonomie du développeur, et non la rapidité de livraison.

## Vision du produit

BuildTrack doit progressivement permettre à une entreprise de construction de :

- Créer et gérer ses chantiers.
- Identifier les clients.
- Suivre les dates et l'avancement des travaux.
- Gérer les tâches et leurs échéances.
- Gérer les équipes et leurs affectations.
- Identifier les chantiers en retard.
- Consulter des statistiques et des tableaux de bord.
- Gérer les utilisateurs et leurs permissions.

## Principes de développement

- Appliquer le principe KISS.
- Introduire les technologies lorsqu'elles deviennent nécessaires.
- Travailler sur une fonctionnalité à la fois.
- Comprendre avant d'implémenter.
- Tester les comportements métier.
- Utiliser des branches Git et des Pull Requests.
- Refactoriser progressivement.
- Documenter les connaissances acquises.
- Privilégier l'autonomie plutôt que la quantité de code produit.

---

## Phase 0 — Initialisation

**Statut : en cours de finalisation**

Objectif : disposer d'un environnement de développement opérationnel.

- [x] Installer le SDK .NET 10.
- [x] Configurer global.json.
- [x] Initialiser Git et GitHub.
- [x] Configurer le .gitignore.
- [x] Rédiger le README.md.
- [x] Configurer AGENTS.md.
- [x] Configurer Codex dans VS Code.
- [x] Tester les branches et les Pull Requests.
- [x] Tester la revue manuelle Codex sur GitHub.
- [ ] Nettoyer la branche distante de test si elle existe encore.
- [x] Intégrer la roadmap.
- [x] Configurer la documentation de fin de session.

**Livrable :** un dépôt prêt pour le développement.

---

## Phase 1 — C# et logique métier

**Statut : en cours**

Objectif : consolider les connaissances C# et découvrir LINQ à travers une application métier simple.

### Fonctionnalités

- [x] Analyser le besoin métier et délimiter le périmètre fonctionnel de la V0.
- [ ] Créer la solution et le premier projet .NET.
- [ ] Modéliser l'entité ConstructionSite.
- [ ] Définir les statuts et les règles métier.
- [ ] Créer des tests unitaires.
- [ ] Gérer une collection de chantiers en mémoire.
- [ ] Ajouter et consulter des chantiers.
- [ ] Modifier leur état.
- [ ] Rechercher et filtrer avec LINQ.
- [ ] Trier et regrouper les résultats.
- [ ] Calculer des statistiques simples.

### Compétences à travailler

- Structure d'un projet .NET.
- Classes et constructeurs.
- Encapsulation.
- Interfaces.
- Enums.
- Types nullable.
- Exceptions.
- Collections génériques.
- Expressions lambda.
- LINQ.
- Tests unitaires avec xUnit.

**Livrable :** une application console fonctionnelle et testée.

---

## Phase 2 — ASP.NET Core Web API

**Statut : à faire**

Objectif : transformer la logique métier existante en une API REST.

### Fonctionnalités

- [ ] Créer un projet ASP.NET Core Web API.
- [ ] Exposer les chantiers via des endpoints HTTP.
- [ ] Permettre leur création et leur modification.
- [ ] Gérer les changements de statut.
- [ ] Ajouter la recherche et le filtrage.
- [ ] Valider les données reçues.
- [ ] Gérer correctement les erreurs HTTP.
- [ ] Documenter et tester l'API.

### Compétences à travailler

- HTTP et REST.
- Controllers et routing.
- DTOs.
- Services.
- Injection de dépendances.
- Middleware.
- Validation.
- Codes de statut HTTP.
- Async / Await.
- CancellationToken.
- OpenAPI.

**Livrable :** une API REST fonctionnelle utilisant des données en mémoire.

---

## Phase 3 — Entity Framework Core et SQL Server

**Statut : à faire**

Objectif : introduire la persistance des données.

### Fonctionnalités

- [ ] Configurer une instance SQL Server accessible depuis l'environnement de développement.
- [ ] Connecter l'API à SQL Server.
- [ ] Configurer Entity Framework Core.
- [ ] Créer les premières migrations.
- [ ] Persister les chantiers.
- [ ] Ajouter la gestion des clients.
- [ ] Ajouter la gestion des tâches.
- [ ] Configurer les relations entre les entités.
- [ ] Effectuer les recherches en base de données.
- [ ] Introduire la pagination.

### Compétences à travailler

- ORM.
- DbContext et DbSet.
- Migrations.
- Relations et cardinalités.
- LINQ to Entities.
- IEnumerable et IQueryable.
- Change tracking.
- Requêtes asynchrones.
- Transactions.
- Index et performances SQL.

**Livrable :** une API connectée à une base de données relationnelle.

---

## Phase 4 — Clean Architecture et Light DDD

**Statut : à faire**

Objectif : apprendre à structurer une application maintenable en refactorisant le code existant.

### Fonctionnalités techniques

- [ ] Identifier les problèmes de couplage.
- [ ] Séparer les responsabilités.
- [ ] Isoler le domaine métier.
- [ ] Structurer les cas d'utilisation.
- [ ] Isoler la persistance.
- [ ] Organiser les dépendances entre les projets.
- [ ] Améliorer la testabilité.
- [ ] Vérifier que les fonctionnalités existantes restent opérationnelles.

### Compétences à travailler

- Principes SOLID.
- Clean Architecture.
- Inversion des dépendances.
- Domain.
- Application.
- Infrastructure.
- Presentation.
- Entités.
- Value Objects.
- Invariants métier.
- Agrégats.
- Repository Pattern lorsque justifié.
- Refactoring.

**Livrable :** un backend correctement structuré et maintenable.

---

## Phase 5 — Frontend React et TypeScript

**Statut : à faire**

Objectif : rendre l'application accessible depuis un navigateur.

### Fonctionnalités

- [ ] Initialiser le projet frontend.
- [ ] Créer une interface de navigation.
- [ ] Afficher la liste des chantiers.
- [ ] Afficher le détail d'un chantier.
- [ ] Créer et modifier un chantier.
- [ ] Gérer les clients.
- [ ] Gérer les tâches.
- [ ] Ajouter la recherche et les filtres.
- [ ] Créer un tableau de bord simple.

### Compétences à travailler

- JavaScript moderne.
- TypeScript.
- React.
- Composants.
- Props et state.
- Hooks.
- Routing.
- Formulaires.
- Appels API.
- Gestion des erreurs.
- Gestion des chargements.

**Livrable :** une première version full stack utilisable.

---

## Phase 6 — Sécurité, fonctionnalités avancées et qualité

**Statut : à faire**

Objectif : rapprocher BuildTrack d'une application professionnelle.

### Fonctionnalités

- [ ] Ajouter l'authentification.
- [ ] Gérer les utilisateurs.
- [ ] Configurer les rôles et permissions.
- [ ] Gérer les équipes et leurs affectations.
- [ ] Identifier les chantiers en retard.
- [ ] Enrichir le tableau de bord.
- [ ] Ajouter des tests d'intégration.
- [ ] Mettre en place la journalisation.
- [ ] Vérifier la sécurité de l'application.

### Compétences à travailler

- Authentification et autorisation.
- Gestion des secrets.
- Sécurité des API.
- Tests d'intégration.
- Logging.
- Gestion centralisée des erreurs.
- Maintenabilité.
- Refactoring.

**Livrable :** une application métier multi-utilisateur, sécurisée et testée.

---

## Phase 7 — Docker et Azure DevOps

**Statut : à faire**

Objectif : comprendre le cycle de livraison d'une application professionnelle.

### Fonctionnalités techniques

- [ ] Conteneuriser le backend.
- [ ] Conteneuriser le frontend.
- [ ] Configurer les services nécessaires.
- [ ] Comprendre les environnements de développement et de production.
- [ ] Configurer un pipeline Azure DevOps.
- [ ] Automatiser la compilation.
- [ ] Automatiser les tests.
- [ ] Mettre en place un déploiement.

### Compétences à travailler

- Docker.
- Docker Compose.
- Images et conteneurs.
- Variables d'environnement.
- YAML.
- Azure DevOps.
- Continuous Integration.
- Continuous Delivery.
- Déploiement.

**Livrable :** une application déployable avec un pipeline automatisé.

---

## Phase 8 — Autonomie professionnelle

**Statut : à faire**

Objectif : vérifier la capacité à travailler comme développeur junior avec une assistance limitée.

- [ ] Concevoir une nouvelle fonctionnalité en autonomie.
- [ ] Implémenter cette fonctionnalité.
- [ ] Écrire les tests correspondants.
- [ ] Identifier et corriger des bugs.
- [ ] Effectuer une code review.
- [ ] Expliquer les décisions architecturales.
- [ ] Reproduire certaines étapes du projet sans assistance.
- [ ] Réévaluer les compétences techniques.
- [ ] Finaliser le projet portfolio.
- [ ] Préparer les entretiens techniques.

**Livrable :** un projet portfolio fonctionnel et un bilan des compétences acquises.

---

## Suivi actuel

- Phase actuelle : Phase 1, avec la vérification de la branche distante de test encore ouverte en phase 0.
- Prochaine phase : Phase 2.
- Dernier avancement : première description des entités, de leurs propriétés et des statuts dans [l’analyse métier](docs/domain-analysis.md). La gestion des équipes est repérée en V2.
- Prochaine tâche : préciser dans l’analyse métier les champs et les conditions de passage de Brouillon à Programmé, puis vérifier cette règle sur un chantier complet et un chantier auquel il manque une donnée obligatoire.
- Ensuite, formaliser les règles de démarrage, de fin et de retard avec des scénarios datés.

## Gestion de la roadmap

Cette roadmap est évolutive.

À chaque fin de session :

- Cocher uniquement les tâches réellement terminées.
- Actualiser le statut de la phase si nécessaire.
- Indiquer la prochaine tâche concrète.
- Signaler les compétences restant à consolider.

Ne pas modifier les objectifs ou l'ordre des phases sans validation du développeur.

Les détails d'implémentation seront définis progressivement.

Aucune échéance stricte n'est imposée. La progression dépend de la compréhension et de l'autonomie acquises.
