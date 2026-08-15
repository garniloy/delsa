# Vision & Philosophie

## Le problème de départ

Concevoir un système — un ERP, une plateforme métier, n'importe quel logiciel avec des règles, des rôles et des flux — commence presque toujours par une phase de conception informelle : diagrammes, notes, échanges. Cette phase produit une intention claire dans la tête de son auteur, mais rarement un artefact qui reste fiable dans le temps.

Deux problèmes récurrents en découlent :

1. **La dérive documentation/code.** Un diagramme d'architecture décrit un système à un instant T. Le code évolue. Le diagramme, lui, ne bouge pas — ou bouge en retard, ou pas du tout. Six mois plus tard, la documentation ment.
2. **Les trous silencieux.** Une conception informelle laisse presque toujours des cas non traités — une branche d'erreur oubliée, une permission jamais vérifiée, un événement émis mais jamais écouté. Ces trous ne se révèlent souvent qu'en production.

DELSA est une réponse structurelle à ces deux problèmes — pas un outil de diagramme de plus, mais un langage dont l'unique rôle est de rendre l'architecture **vérifiable mécaniquement**, avant que l'implémentation ne commence.

## Un langage descriptif, pas un langage d'exécution

C'est la distinction la plus importante à comprendre sur DELSA : **il ne s'exécute pas**. Un fichier `.delsa` n'est jamais interprété pour produire un comportement en production. Il est **compilé pour être vérifié** — sa valeur est dans la garantie qu'il apporte sur la cohérence d'une architecture, pas dans une quelconque exécution.

Ce choix est délibéré. Un langage d'exécution doit faire des compromis entre expressivité et performance. Un langage purement descriptif n'a pas cette contrainte : il peut être strict, exhaustif, et intransigeant sur la fermeture — parce que son seul travail est de dire "cette architecture est cohérente" ou "voici précisément où elle ne l'est pas".

## Fermeture : le pilier central

Le principe le plus structurant de DELSA est celui de **fermeture**. Toute branche conditionnelle, toute boucle, toute opération pouvant échouer, tout événement émis, doit avoir une destination déclarée — explicitement couverte, ou explicitement marquée comme un cas volontairement non traité, avec une justification.

Ce deuxième cas — le trou accepté, justifié — est aussi important que le premier. DELSA ne force pas à tout traiter immédiatement : il force à **rendre visible et assumé** ce qui n'est pas encore traité. La différence est fondamentale. Un système réel a toujours des zones grises, des décisions reportées, des cas jugés hors périmètre pour l'instant. Le problème n'est pas que ces zones existent — c'est qu'elles restent invisibles. DELSA les rend impossibles à ignorer sans les nommer.

## Désucrage déterministe : pas de magie cachée

Le langage autorise des formes syntaxiques compactes pour les patterns fréquents — mais chacune de ces formes possède une **forme longue équivalente et unique**, et c'est toujours cette forme longue que le compilateur vérifie. Il n'existe aucun raccourci qui introduirait un comportement caché ou ambigu : le sucre syntaxique est une commodité d'écriture, jamais une source d'incertitude sémantique.

Cette discipline vaut pour toutes les extensions ajoutées au fil des versions : chaque nouvelle facilité d'écriture est pensée avec sa désucrage avant d'être acceptée dans le langage.

## Vérification statique, pas discipline documentaire

Beaucoup d'outils de conception produisent des artefacts qui *ressemblent* à des garanties — un diagramme de permissions, un schéma de données — sans qu'aucune machine ne vérifie réellement leur cohérence. DELSA prend le parti inverse : chaque garantie qu'il affiche (cohérence des données, des permissions, fermeture des flux, cohérence modulaire) est vérifiée mécaniquement à la compilation. Ce n'est pas une convention que l'auteur du fichier s'engage à respecter — c'est une règle que le compilateur applique.

## Séparation Registre / Topologie

Un projet DELSA distingue toujours strictement **ce qui existe** dans le système (données, services, permissions, acteurs, événements — le Registre) de **ce qui se passe** (flux, étapes, routage — la Topologie). Cette séparation permet de raisonner sur chacune indépendamment : on peut vérifier qu'un système est bien formé sans encore savoir comment il s'enchaîne, puis vérifier que son comportement est cohérent avec ce qui existe réellement.

## Ce que DELSA ne cherche pas à être

DELSA ne cherche pas à remplacer le code d'implémentation, ni à devenir un langage de programmation général. Il ne modélise pas non plus, pour l'instant, des structures de données relationnelles complexes comme des graphes — une tension réelle existe entre l'identité du langage (orchestration de comportement borné et vérifiable) et les structures potentiellement cycliques d'un graphe, et ce chantier reste volontairement ouvert plutôt que résolu à la hâte.

L'ambition de DELSA est plus modeste et plus précise : être la couche de vérité, vérifiable, entre l'intention architecturale et son implémentation.
