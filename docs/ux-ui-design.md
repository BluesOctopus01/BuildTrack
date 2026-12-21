# BuildTrack — Conception UI/UX (V0)

## 1. Inventaire des écrans

| Écran               | Objectif                                            | Fonctionnalités associées                                                                                                                                                                                                                             |
| ------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fiche chantier      | Consulter et gérer un chantier                      | Afficher les détails et les jours restants, modifier le chantier, associer un client, affecter ou remplacer le chef de chantier, affecter ou retirer des équipes. Programmer, démarrer ou clôturer le chantier. Supprimer un brouillon (à confirmer). |
| Liste des chantiers | Retrouver un chantier                               | Consulter la liste, rechercher par nom, filtrer par statut, par retard ou par chef de chantier à remplacer, ouvrir une fiche et créer un chantier.                                                                                                    |
| Fiche client        | Consulter et gérer un client                        | Afficher les détails et modifier le client.                                                                                                                                                                                                           |
| Liste des clients   | Retrouver ou ajouter un client                      | Consulter la liste, rechercher par nom ou société, ouvrir une fiche client et lancer l’ajout d’un client.                                                                                                                                             |
| Fiche employé       | Consulter et gérer un employé                       | Afficher les détails, modifier ou désactiver l’employé.                                                                                                                                                                                               |
| Liste des employés  | Retrouver ou ajouter un employé                     | Consulter la liste, rechercher par nom ou prénom, filtrer par rôle ou par statut (actif ou inactif), ouvrir la fiche d’un employé et lancer la création d’un employé.                                                                                 |
| Fiche équipe        | Consulter et gérer une équipe                       | Afficher les détails, modifier ou désactiver l’équipe et gérer sa composition. Remplacer le chef d’équipe, ajouter ou retirer des ouvriers.                                                                                                           |
| Liste des équipes   | Retrouver ou ajouter une équipe                     | Consulter la liste, rechercher par nom d’équipe, filtrer par statut (active ou inactive), ouvrir la fiche d’une équipe et lancer la création d’une équipe.                                                                                            |
| Tableau de bord     | Suivre les chantiers et les remplacements à traiter | Afficher le nombre de chantiers par statut, lister chaque chantier en retard une seule fois avec le ou les types de retard, signaler les chefs de chantier et d’équipe à remplacer avec l’échéance et donner accès aux fiches concernées.             |

## 2. Parcours utilisateur

### Légende des écrans

| Tag           | Écran               |
| ------------- | ------------------- |
| `[TDB]`       | Tableau de bord     |
| `[CHANTIERS]` | Liste des chantiers |
| `[CHANTIER]`  | Fiche chantier      |
| `[CLIENTS]`   | Liste des clients   |
| `[CLIENT]`    | Fiche client        |
| `[EMPLOYÉS]`  | Liste des employés  |
| `[EMPLOYÉ]`   | Fiche employé       |
| `[ÉQUIPES]`   | Liste des équipes   |
| `[ÉQUIPE]`    | Fiche équipe        |

Sous chaque action, écris les étapes du parcours sous forme de liste numérotée. Utilise les tags pour indiquer les écrans et un verbe pour décrire chaque action de l’utilisateur.

### Chantier

#### Retrouver un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Rechercher par nom ou filtrer par statut ou retard.
3. Sélectionner un résultat pour ouvrir `[CHANTIER]`.
4. `[CHANTIER]` Consulter les détails et le nombre de jours restants lorsqu’il est disponible.

#### Créer un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Cliquer sur « Nouveau chantier » pour ouvrir le formulaire.
3. Saisir le nom dans le formulaire et cliquer sur « Enregistrer ».
4. Le chantier est créé au statut **Brouillon**. La fenêtre se ferme et la fiche `[CHANTIER]` s’ouvre.

#### Modifier les informations d’un chantier, dont ses dates prévues

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Rechercher par nom ou filtrer par statut ou retard.
3. Sélectionner un résultat pour ouvrir `[CHANTIER]`.
4. `[CHANTIER]` Cliquer sur « Modifier » pour ouvrir le formulaire.
5. Modifier les champs souhaités, puis cliquer sur « Enregistrer ».
6. La fenêtre se ferme et la fiche affiche les informations mises à jour.

#### Associer un client à un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Rechercher le chantier, puis sélectionner un résultat pour ouvrir `[CHANTIER]`.
3. `[CHANTIER]` Cliquer sur « Associer un client » pour ouvrir la fenêtre de sélection.
4. Rechercher le client par son nom ou sa société.
5. Sélectionner le client dans les résultats, puis cliquer sur « Associer ».
6. La fenêtre se ferme et la fiche `[CHANTIER]` affiche le client associé. Le statut du chantier reste identique.

#### Affecter ou remplacer le chef d’un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Rechercher le chantier, puis sélectionner un résultat pour ouvrir `[CHANTIER]`.
3. `[CHANTIER]` Cliquer sur « Affecter un chef de chantier » ou « Remplacer le chef de chantier » pour ouvrir la fenêtre de sélection.
4. Rechercher par nom parmi les employés actifs ayant le rôle de chef de chantier.
5. Sélectionner le chef de chantier dans les résultats, puis cliquer sur « Associer ».
6. La fenêtre se ferme et la fiche `[CHANTIER]` affiche le chef de chantier associé. Le statut du chantier reste identique.

#### Repérer les chantiers qui nécessitent un nouveau chef de chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Activer le filtre « Chef de chantier à remplacer ».
3. Sélectionner un chantier dans les résultats pour ouvrir `[CHANTIER]`.

#### Affecter une équipe à un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Rechercher le chantier, puis sélectionner un résultat pour ouvrir `[CHANTIER]`.
3. `[CHANTIER]` Cliquer sur « Affecter une équipe » pour ouvrir la fenêtre de sélection.
4. Rechercher par nom d’équipe ou par nom du chef parmi les équipes actives qui ont un chef actif et qui ne sont pas déjà affectées au chantier.
5. Sélectionner l’équipe dans les résultats, puis cliquer sur « Affecter ».
6. La fenêtre se ferme et l’équipe apparaît dans la liste des équipes affectées sur `[CHANTIER]`. Le statut du chantier reste identique.

Ce parcours est disponible pour les chantiers **Programmés** ou **En cours**.

#### Retirer l’affectation d’une équipe

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Rechercher le chantier, puis sélectionner un résultat pour ouvrir `[CHANTIER]`.
3. `[CHANTIER]` Repérer l’équipe dans la liste des équipes affectées.
4. Cliquer sur « Retirer » à côté de cette équipe, puis confirmer.
5. La liste est mise à jour et l’équipe en est retirée. Le statut du chantier reste identique.

Ce parcours est disponible pour les chantiers **Programmés** ou **En cours**.

#### Programmer un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Filtrer par statut « Brouillon » et sélectionner le chantier.
3. `[CHANTIER]` Si des informations manquent, compléter les champs via « Modifier » et utiliser les actions d’association du client ou d’affectation du chef de chantier si nécessaire. Le chantier reste au statut **Brouillon**.
4. `[CHANTIER]` Cliquer sur « Programmer ».
5. Le système vérifie que le chantier a un nom, un client, un lieu, un chef de chantier actif et des dates prévues cohérentes.
6. Si les conditions sont remplies, la fiche affiche le statut **Programmé**. Sinon, elle indique les éléments à corriger et le chantier reste **Brouillon**.

#### Démarrer un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Filtrer par statut « Programmé » et sélectionner le chantier.
3. `[CHANTIER]` Cliquer sur « Démarrer ».
4. La date de début réelle est préremplie avec la date du jour. L’utilisateur peut la corriger avant de confirmer le démarrage.
5. Si la date est valide et que le chef de chantier est actif, la fiche affiche le statut **En cours**. Sinon, elle indique le motif du refus et le chantier reste **Programmé**.

#### Clôturer un chantier

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Filtrer par statut « En cours » et sélectionner le chantier.
3. `[CHANTIER]` Cliquer sur « Clôturer ».
4. La date de fin réelle est préremplie avec la date du jour. L’utilisateur peut la corriger avant de confirmer la clôture.
5. Si la date de fin réelle est comprise entre la date de début réelle et aujourd’hui, dates incluses, la fiche affiche le statut **Terminé**. Sinon, elle indique le motif du refus et le chantier reste **En cours**.

#### Supprimer un chantier au statut **Brouillon**

Parcours proposé, à confirmer pour la V0.

1. `[TDB]` Ouvrir la rubrique « Chantiers ».
2. `[CHANTIERS]` Filtrer par statut « Brouillon » et sélectionner le chantier.
3. `[CHANTIER]` Cliquer sur « Supprimer » et confirmer.
4. Le brouillon est supprimé. La liste `[CHANTIERS]` s’affiche de nouveau, avec le filtre « Brouillon » toujours actif et un message de confirmation.

---

### Client

#### Consulter la liste des clients

1. `[TDB]` Ouvrir la rubrique « Clients ».
2. `[CLIENTS]` Consulter la liste. Si nécessaire, rechercher un client par nom ou par société.

#### Ajouter un client

1. `[TDB]` Ouvrir la rubrique « Clients ».
2. `[CLIENTS]` Cliquer sur « Nouveau client » pour ouvrir le formulaire.
3. Renseigner le nom, le prénom, le numéro de téléphone et l’adresse e-mail. La société et la note sont facultatives.
4. Cliquer sur « Enregistrer ». Si un champ obligatoire est vide, le formulaire indique le champ à compléter et conserve la saisie.
5. Si l’enregistrement réussit, la fenêtre se ferme et la fiche `[CLIENT]` s’ouvre.

#### Consulter la fiche d’un client

1. `[TDB]` Ouvrir la rubrique « Clients ».
2. `[CLIENTS]` Sélectionner un client, après une recherche si nécessaire.
3. `[CLIENT]` Consulter les coordonnées du client ainsi que sa société et sa note si elles sont renseignées.

#### Modifier les informations d’un client

1. `[TDB]` Ouvrir la rubrique « Clients ».
2. `[CLIENTS]` Rechercher le client par nom ou par société si nécessaire.
3. Sélectionner un résultat pour ouvrir `[CLIENT]`.
4. `[CLIENT]` Cliquer sur « Modifier » pour ouvrir le formulaire prérempli.
5. Modifier les champs souhaités, puis cliquer sur « Enregistrer ». Si un champ obligatoire est vide, le formulaire indique le champ à compléter et conserve la saisie.
6. Si l’enregistrement réussit, la fenêtre se ferme et la fiche `[CLIENT]` affiche les informations mises à jour.

---

### Employé

#### Consulter la liste des employés

1. `[TDB]` Ouvrir la rubrique « Employés ».
2. `[EMPLOYÉS]` Consulter la liste. Si nécessaire, rechercher un employé par nom ou prénom.
3. Si nécessaire, filtrer la liste par rôle ou par statut (actif ou inactif).

#### Créer un employé

1. `[TDB]` Ouvrir la rubrique « Employés ».
2. `[EMPLOYÉS]` Cliquer sur « Nouvel employé » pour ouvrir le formulaire.
3. Renseigner le nom, le prénom, le numéro de téléphone et l’adresse e-mail, puis choisir un rôle parmi « Chef de chantier », « Chef d’équipe » et « Ouvrier ».
4. Cliquer sur « Enregistrer ». Si une information obligatoire manque, le formulaire indique le champ à compléter et conserve la saisie.
5. Si l’enregistrement réussit, la fenêtre se ferme et la fiche `[EMPLOYÉ]` s’ouvre. L’employé est actif.

#### Consulter la fiche d’un employé

1. `[TDB]` Ouvrir la rubrique « Employés ».
2. `[EMPLOYÉS]` Sélectionner un employé, après une recherche ou un filtrage si nécessaire.
3. `[EMPLOYÉ]` Consulter ses coordonnées, son rôle et son statut actif ou inactif. Pour un ouvrier, consulter son équipe si elle est renseignée.

#### Modifier les informations d’un employé

1. `[TDB]` Ouvrir la rubrique « Employés ».
2. `[EMPLOYÉS]` Sélectionner un employé pour ouvrir `[EMPLOYÉ]`.
3. `[EMPLOYÉ]` Cliquer sur « Modifier » pour ouvrir le formulaire prérempli.
4. Modifier les champs souhaités, puis cliquer sur « Enregistrer ». Si une information obligatoire manque, le formulaire indique le champ à compléter et conserve la saisie.
5. Si l’employé dirige encore des équipes, tout changement de son rôle de chef d’équipe est refusé. Le formulaire indique qu’il faut d’abord le remplacer dans chacune de ces équipes.
6. Si l’enregistrement réussit, la fenêtre se ferme et la fiche affiche les informations mises à jour.

#### Désactiver un employé

1. `[TDB]` Ouvrir la rubrique « Employés ».
2. `[EMPLOYÉS]` Sélectionner un employé actif pour ouvrir `[EMPLOYÉ]`.
3. `[EMPLOYÉ]` Cliquer sur « Désactiver ». La fenêtre de confirmation indique les équipes actives dont l’employé est chef. Confirmer la désactivation.
4. La fiche affiche le statut **Inactif**. Les affectations existantes sont conservées.
5. Si l’employé dirige des chantiers non terminés ou des équipes actives, le tableau de bord affiche les alertes de remplacement correspondantes. Les chantiers concernés sont aussi accessibles depuis le filtre « Chef de chantier à remplacer ».

---

### Équipe

#### Consulter la liste des équipes

1. `[TDB]` Ouvrir la rubrique « Équipes ».
2. `[ÉQUIPES]` Consulter la liste. Si nécessaire, rechercher une équipe par son nom.
3. Si nécessaire, filtrer la liste par statut (active ou inactive).

#### Créer une équipe

1. `[TDB]` Ouvrir la rubrique « Équipes ».
2. `[ÉQUIPES]` Cliquer sur « Nouvelle équipe » pour ouvrir le formulaire.
3. Renseigner le nom et choisir un chef parmi les employés actifs ayant le rôle de chef d’équipe.
4. Cliquer sur « Enregistrer ». Si le nom ou le chef manque, le formulaire le signale et conserve la saisie.
5. La fenêtre se ferme et la fiche `[ÉQUIPE]` s’ouvre. L’équipe est active et peut être créée sans ouvrier.

#### Consulter la fiche d’une équipe

1. `[ÉQUIPES]` Sélectionner une équipe pour ouvrir `[ÉQUIPE]`, après une recherche ou un filtrage si nécessaire.
2. Consulter son nom, son statut actif ou inactif, son chef et la liste de ses ouvriers.

#### Modifier les informations d’une équipe

1. `[ÉQUIPE]` Cliquer sur « Modifier » pour ouvrir le formulaire prérempli.
2. Modifier le nom de l’équipe, puis cliquer sur « Enregistrer ». Si le nom est vide, le formulaire le signale.
3. Si l’enregistrement réussit, la fenêtre se ferme et la fiche affiche le nom mis à jour.

#### Remplacer le chef d’équipe

1. `[ÉQUIPE]` Cliquer sur « Remplacer le chef d’équipe ».
2. Sélectionner le remplaçant parmi les employés actifs ayant le rôle de chef d’équipe, puis confirmer.
3. La fiche affiche le nouveau chef et l’alerte de remplacement disparaît si elle était présente.

#### Ajouter un ouvrier à une équipe

1. `[ÉQUIPE]` Cliquer sur « Ajouter un ouvrier ».
2. Sélectionner un employé actif ayant le rôle d’ouvrier et qui n’appartient à aucune équipe, puis confirmer.
3. L’ouvrier apparaît dans la liste des membres de l’équipe.

#### Retirer un ouvrier d’une équipe

1. `[ÉQUIPE]` Repérer l’ouvrier dans la liste des membres.
2. Cliquer sur « Retirer » à côté de son nom, puis confirmer.
3. La fiche affiche la liste mise à jour. L’ouvrier peut être ajouté à une autre équipe s’il est actif.

#### Désactiver une équipe

1. `[ÉQUIPE]` Cliquer sur « Désactiver », puis confirmer.
2. La fiche affiche le statut **Inactive**. Les affectations existantes sont conservées et toute nouvelle affectation est bloquée.

---

### Tableau de bord

#### Consulter le nombre de chantiers par statut

1. `[TDB]` Consulter le nombre de chantiers pour chaque statut (**Brouillon**, **Programmé**, **En cours** et **Terminé**).

#### Consulter les chantiers en retard et identifier, pour chacun, le retard au démarrage, à la livraison ou les deux

1. `[TDB]` Consulter la liste des chantiers en retard et lire le type de retard indiqué pour chaque chantier.
2. Sélectionner un chantier en retard pour ouvrir sa fiche `[CHANTIER]`.

#### Repérer les équipes qui nécessitent un nouveau chef d’équipe

1. `[TDB]` Consulter les alertes « Chef d’équipe à remplacer » et la date limite de remplacement. Si les sept jours sont écoulés, l’alerte indique « Délai dépassé ».
2. Sélectionner une équipe concernée pour ouvrir sa fiche `[ÉQUIPE]`.
3. Depuis la fiche, remplacer le chef par un employé actif ayant le rôle de chef d’équipe ou désactiver l’équipe.
4. L’alerte disparaît quand le remplacement ou la désactivation est enregistré.

#### Repérer les chantiers qui nécessitent un nouveau chef de chantier

1. `[TDB]` Consulter les alertes « Chef de chantier à remplacer » et la date limite de remplacement. Si les sept jours sont écoulés, l’alerte indique « Délai dépassé ».
2. Sélectionner un chantier concerné pour ouvrir sa fiche `[CHANTIER]`.
3. Affecter un chef de chantier actif. L’alerte disparaît après l’enregistrement.

## 3. Wireframes

### Liste des clients

![Wireframe de la liste des chantiers](./assets/Chantiers%20-%20liste.png)
![Wireframe de la liste des clients](./assets/Clients%20-%20liste.png)
![Wireframe de la liste des employés](./assets/Employés%20-%20liste.png)
![Wireframe de la liste des équipes](./assets/Équipes%20-%20liste.png)

## 4. Mockups

## 5. Prototype
