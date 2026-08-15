<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-mark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/logo-mark-light.svg">
  <img src="assets/logo-mark-light.svg" width="120" alt="Logo DELSA">
</picture>

# DELSA

**Descriptive Language for System Architecture**

*Un langage propriétaire pour décrire — et vérifier mécaniquement — l'architecture d'un système logiciel.*

`Version actuelle : v2.0` · `Statut : recherche & développement actif` · `Licence : propriétaire`

*Le logo est un hexagone dont un segment est volontairement absent, marqué par un repère plutôt que laissé silencieux — le pilier de fermeture du langage, traduit en signe graphique. Détails dans [`assets/README.md`](assets/README.md).*

</div>

---

## ⚠️ À propos de ce dépôt

Ce dépôt est une **vitrine**, pas une distribution. DELSA est un langage **propriétaire**, développé en solo au sein de [RedL IA](https://github.com/garniloy), mon laboratoire technologique personnel.

Vous trouverez ici l'intention du projet, sa philosophie, son état d'avancement et quelques extraits illustratifs. Vous n'y trouverez **pas** :

- la spécification syntaxique complète,
- le compilateur ou son code source,
- de quoi reproduire le langage.

Si une notion est mentionnée dans ce dépôt, elle l'est pour donner une **intuition**, jamais une **méthode**.

---

## 1. Qu'est-ce que DELSA ?

DELSA est un langage **descriptif**, pas un langage d'exécution.

Il ne s'exécute pas : il **décrit** une architecture logicielle — comportement, données, permissions — et **vérifie mécaniquement sa cohérence et sa fermeture**, avant qu'une seule ligne de code d'implémentation ne soit écrite.

Ce que produit l'outillage après vérification (rendu visuel, langage intermédiaire, documentation générée, etc.) appartient à l'outillage — pas au langage lui-même. DELSA reste, par construction, une couche de spécification : il capture *ce que le système doit faire et sous quelles conditions*, pas *comment l'exécuter*.

## 2. Pourquoi ce projet existe

En tant que développeur solo qui porte des projets ERP de bout en bout — de l'analyse fonctionnelle jusqu'au déploiement — j'ai été confronté, projet après projet, au même point de friction : le fossé entre l'intention architecturale (« que doit faire ce système, dans quel ordre, avec quelles permissions, avec quels cas d'erreur couverts ») et son implémentation effective.

Ce fossé se comble d'habitude avec des diagrammes qui deviennent obsolètes, ou une documentation qui ment dès la première divergence avec le code. DELSA part d'un pari différent : et si l'architecture elle-même pouvait être écrite dans un langage **assez formel pour être vérifié**, mais **assez lisible pour rester un outil de conception**, indépendant de toute stack d'implémentation ?

L'objectif n'est pas de remplacer le code — c'est de garantir qu'avant d'écrire ce code, l'architecture qu'il implémente est déjà **cohérente, fermée, et sans trou non assumé**.

## 3. Les piliers du langage

DELSA repose sur un petit nombre de principes non négociables, appliqués sans exception à travers toutes les extensions ajoutées depuis la v1.0 :

| Pilier | Idée |
|---|---|
| **Fermeture** | Toute branche, toute boucle, toute opération pouvant échouer, tout événement émis doit avoir une destination déclarée. Un cas ignoré doit être *explicitement* assumé comme tel — jamais laissé dans le vide. |
| **Désucrage déterministe** | Toute forme compacte du langage possède une forme longue, unique et équivalente. Le compilateur vérifie toujours la forme longue : aucun raccourci n'introduit d'ambiguïté cachée. |
| **Vérification statique, pas contractuelle** | Les garanties de DELSA (cohérence des données, des permissions, de la fermeture des flux) sont vérifiées mécaniquement à la compilation — ce ne sont pas de simples conventions documentaires. |
| **Séparation stricte Registre / Topologie** | Ce qui *existe* dans le système (données, services, permissions, acteurs) est déclaré séparément de la façon dont ça *s'enchaîne* (flux, étapes, routage). |

Ces principes ne sont pas des slogans : ils sont vérifiés mécaniquement par le compilateur à chaque fichier, à chaque projet.

## 4. Vue d'ensemble de l'architecture d'un projet DELSA

Un projet DELSA est un ensemble de fichiers `.delsa`, organisés autour d'un point d'entrée obligatoire (`main.delsa`). Chaque fichier se structure en deux couches hermétiques, précédées d'une couche de modularité :

```
Couche 0 — Module        → identité du fichier, imports, exports
Couche 1 — Le Registre    → ce qui EXISTE : données, services, permissions, acteurs, événements
Couche 2 — La Topologie   → ce qui SE PASSE : flux, étapes, routage, orchestration
```

Cette séparation n'est pas cosmétique : elle permet au compilateur de vérifier indépendamment *que le système est bien formé* (le Registre) et *que son comportement est cohérent et fermé* (la Topologie) — puis de croiser les deux pour s'assurer qu'aucune référence n'est orpheline.

## 5. Ce que DELSA sait vérifier

Sans entrer dans le détail syntaxique, voici la nature des garanties que le compilateur DELSA apporte sur un projet, à la compilation — avant toute exécution :

- **Fermeture comportementale** — aucune branche conditionnelle, aucune boucle, aucun cas d'erreur n'est laissé sans destination déclarée.
- **Cohérence des données** — tout champ manipulé est vérifié contre un schéma de données explicite, agrégé à travers tous les fichiers du projet.
- **Cohérence des permissions** — le graphe *permission ↔ acteur ↔ action* est vérifié structurellement : pas de permission orpheline, pas d'acteur inerte, pas de garde qui référence une capacité non déclarée.
- **Cohérence modulaire** — tout élément référencé depuis un autre module doit avoir été explicitement exporté ; les imports ne sont jamais transitifs.
- **Cohérence asynchrone** — les trois formes d'asynchronisme du langage (émission d'événement, exécution parallèle jointe, tâche non-bloquante détachée) obéissent chacune à des règles de fermeture propres.

## 6. Aperçu visuel

À titre d'illustration — sans valeur d'apprentissage de la syntaxe — voici à quoi ressemble l'ouverture d'un fichier DELSA. Tout fichier commence par une docstring en langage naturel décrivant son rôle, avant toute déclaration :

```delsa
"""
Module sales — gestion des commandes de vente. Expose CreateOrder,
consomme les tables de inventory pour vérifier le stock disponible.
"""
module sales
import inventory
```

C'est volontairement le seul extrait de code présent dans ce dépôt. D'autres visuels (schémas, captures de l'outillage à venir) remplaceront progressivement ce type d'aperçu à mesure que le projet mûrit.

## 7. Historique & feuille de route

DELSA en est à sa **version 2.0**, après plusieurs itérations (v1.0 → v1.6.3 → v2.0) qui ont chacune renforcé la couverture du langage sans jamais rompre sa philosophie fondatrice. Le détail des grandes étapes est disponible dans [`docs/roadmap.md`](docs/roadmap.md).

Certains chantiers sont volontairement **hors périmètre** de la version actuelle — notamment la modélisation de structures de graphe (nœuds/arêtes, traversée relationnelle), qui entre en tension avec l'identité même du langage (orchestration de comportement borné) et mérite son propre travail de conception. Plus de détails dans [`docs/roadmap.md`](docs/roadmap.md).

## 8. Documentation

| Fichier | Contenu |
|---|---|
| [`docs/vision.md`](docs/vision.md) | La philosophie du langage, en profondeur — pourquoi ces choix, pas comment les écrire |
| [`docs/concepts.md`](docs/concepts.md) | Les grandes notions du langage, présentées conceptuellement |
| [`docs/roadmap.md`](docs/roadmap.md) | Historique des versions et chantiers ouverts |
| [`examples/apercu.md`](examples/apercu.md) | Aperçus visuels supplémentaires, sans valeur d'apprentissage |

## 9. À propos

DELSA est conçu et développé par **Garnilo**, développeur full-stack solo, au sein de **RedL IA** — laboratoire technologique personnel dédié à l'exploration d'outils et de langages réutilisables (frameworks CSS, documentation de référence, langages descriptifs).

D'autres projets RedL IA sont visibles sur [github.com/garniloy](https://github.com/garniloy).

## 10. Licence

Ce projet est **propriétaire**. Voir [`LICENSE`](LICENSE).

Ce dépôt a une vocation exclusivement démonstrative : il présente l'intention et l'état d'avancement du projet, sans exposer d'implémentation ni de spécification exploitable.
