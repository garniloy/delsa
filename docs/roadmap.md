# Historique & feuille de route

## Où en est le projet

DELSA est actuellement en **version 2.0**, en développement actif et solo au sein de RedL IA. Le langage n'est pas encore public : cette version marque une refonte structurelle importante par rapport aux itérations précédentes, sans remettre en cause sa philosophie fondatrice.

## Grandes étapes

| Version | Nature du changement |
|---|---|
| v1.0 → v1.6 | Établissement du socle du langage : Registre, Topologie, règle de fermeture, premières formes d'asynchronisme. |
| v1.6.1 – v1.6.3 | Consolidation par l'usage : ajout d'extensions ciblées (agrégation en lecture, transactions atomiques, écoute d'événements inter-modules, lecture parallèle), toutes pensées comme du sucre syntaxique désucré vers des formes déjà couvertes. |
| **v2.0** | Refonte structurelle du vocabulaire et de la syntaxe, et introduction de plusieurs notions manquantes : modélisation explicite des acteurs et des permissions (avec vérification statique du graphe permission ↔ acteur ↔ action), schéma de données explicite et vérifiable, tâche non-bloquante récurrente comme troisième forme d'asynchronisme, structure de projet et documentation de fichier formalisées. |

Chaque itération a été guidée par le même critère : une extension n'est acceptée que si elle peut être désucrée vers une forme déjà couverte par le langage, sans introduire d'ambiguïté ni de trou de vérification.

## Chantiers volontairement hors périmètre

Deux directions ont été discutées en profondeur pendant la conception de la v2.0, et volontairement laissées de côté — chacune mérite un travail de conception à part entière plutôt qu'une réponse hâtive :

- **Unité de validation réutilisable** — l'idée d'une primitive dédiée à des validations ponctuelles et répétées (ex. validation d'un champ de formulaire). La piste envisagée ne nécessiterait pas de nouvelle primitive, mais reste à formaliser.
- **Structures de graphe** — la modélisation de nœuds, d'arêtes et de traversée relationnelle. C'est le chantier le plus délicat : il touche à une tension réelle avec l'identité même du langage, pensé pour de l'orchestration de comportement borné, potentiellement en friction avec des structures cycliques. Ce sujet sera traité séparément, sans précipitation.

## Prochaines étapes

Le travail en cours porte sur la stabilisation de l'outillage autour du langage (vérification, retours d'erreur, tooling de développement) avant d'envisager une ouverture plus large du projet.
