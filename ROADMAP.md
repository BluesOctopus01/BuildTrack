# BuildTrack — Roadmap

## Objectif

Développer une application full stack de gestion et de suivi de chantiers afin d'acquérir les compétences nécessaires pour intégrer une entreprise en tant que développeur junior C#/.NET en 2027.

BuildTrack sert de projet de bachelier et prépare au stage en développement backend chez Thomas & Piron ICT en février 2027. Entity Framework Core fait l’objet d’un apprentissage séparé pour le stage.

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

**Statut : terminée**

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
- [x] Confirmer que la branche distante de test Codex n’existe plus.
- [x] Intégrer la roadmap.
- [x] Configurer la documentation de fin de session.

**Livrable :** un dépôt prêt pour le développement.

---

## Phase 1 — Analyse métier et maquettes

**Statut : en cours**

- [x] Analyser le besoin et définir les statuts et règles métier des chantiers.
- [ ] Valider les propositions de l’analyse métier, notamment sur les équipes et le tableau de bord.
- [x] Compléter le diagramme de classes et les scénarios de tests V0.
- [x] Dresser l’inventaire des écrans V0.
- [x] Décrire les parcours utilisateur de la V0.
- [x] Dessiner le wireframe de la liste des clients.
- [x] Dessiner le wireframe de la liste des chantiers.
- [x] Documenter la recherche et les filtres des listes des employés et des équipes.
- [ ] Représenter la recherche et les filtres dans les wireframes des listes des employés et des équipes.
- [ ] Créer les wireframes et les mockups des parcours V0.

**Livrable** — Des parcours et règles métier prêts à être implémentés.

---

## Phase 2 — Premier parcours Angular avec des données fictives

**Statut : à faire**

- [ ] Initialiser Angular et TypeScript, la navigation et les formulaires du premier parcours.
- [ ] Commencer par la gestion des clients. Fournir les données fictives et gérer l’état dans les services Angular.
- [ ] Utiliser `@if`, `@for` et `@switch` selon les besoins des écrans.

**Livrable** — Un parcours client utilisable avec des données fictives.

---

## Phase 3 — Première intégration Angular, .NET et SQL Server

**Statut : à faire**

- [ ] Structurer le backend ASP.NET Core/.NET 10 en API, Core et Infrastructure.
- [ ] Exposer le parcours client via l’API et persister les données dans SQL Server avec Dapper et un repository.
- [ ] Remplacer les données fictives du service Angular par des appels `HttpClient`.
- [ ] Tester le parcours et expliquer le trajet des données, du formulaire jusqu’à SQL Server et au retour dans l’interface.

**Jalon avant le stage** — Intégrer le premier parcours de bout en bout pour pratiquer C#, HTTP, l’injection de dépendances, les accès SQL et les tests.

---

## Phase 4 — Intégration progressive des autres fonctionnalités V0

**Statut : à faire**

- [ ] Enchaîner la gestion des employés, les chantiers et leur cycle de vie, les équipes et leurs affectations, puis le tableau de bord et le suivi des retards.
- [ ] Pour chaque fonctionnalité, partir des écrans et des services Angular avec des données fictives, puis intégrer le backend et vérifier les règles métier.
- [ ] Consolider C#, les collections, LINQ en mémoire, l’asynchronisme et les tests xUnit au fil des fonctionnalités. Appliquer le Light DDD aux règles métier qui le justifient.

**Livrable** — Une V0 intégrée de bout en bout.

---

## Phase 5 — Validation académique et défense

**Statut : à faire**

- [ ] Vérifier les critères d’acceptation, compléter les tests et documenter le lancement du projet.
- [ ] Préparer une démonstration et expliquer les décisions d’architecture ainsi que le parcours des données.
- [ ] Réaliser et tester une petite modification en autonomie.

**Livrable** — Une V0 documentée et prête pour la défense.

---

## Phase 6 — Sécurité et évolutions après la V0

**Statut : à faire**

Objectif : rapprocher BuildTrack d'une application professionnelle.

### Fonctionnalités

- [ ] Ajouter l'authentification.
- [ ] Gérer les utilisateurs.
- [ ] Configurer les rôles et permissions.
- [ ] Réévaluer les tâches de chantier, conservées en réserve.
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

- Phase actuelle : Phase 1.
- Prochaine phase : Phase 2.
- Dernier avancement : le wireframe de la liste des chantiers est dessiné et la recherche et les filtres des listes des employés et des équipes sont documentés dans la [conception UI/UX](docs/ux-ui-design.md).
- Prochaine tâche : ajouter la recherche et les filtres aux wireframes des listes des employés et des équipes.
- Points à vérifier ou à confirmer : rendu Mermaid, ajout de `CreatedAt`, suppression manuelle des brouillons et désactivation automatique d’une équipe après dépassement du délai de remplacement.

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
