# Grands concepts du langage

Ce document présente, à haut niveau, les notions centrales de DELSA. Il ne détaille ni la syntaxe, ni les règles formelles de vérification associées à chaque notion — l'objectif est de donner une intuition du champ que couvre le langage, pas un guide d'écriture.

## Le Registre — ce qui existe

Chaque fichier DELSA déclare, dans son Registre, l'ensemble des éléments qui composent le système qu'il décrit :

- **Des données** — la forme des enregistrements manipulés par le système, et les tables qui les stockent. Chaque table est systématiquement rattachée à un schéma de données explicite, ce qui permet au compilateur de vérifier que tout champ utilisé ailleurs dans le projet existe réellement et est manipulé de façon cohérente avec son type.
- **Des services** — des unités de traitement, qui peuvent réussir ou échouer, ou être "pures" (sans effet de bord, sans possibilité d'échec).
- **Des événements** — des signaux émis par le système à un instant donné, destinés à être écoutés ailleurs dans le projet.
- **Des permissions et des acteurs** — DELSA modélise explicitement *qui* peut déclencher *quoi*. Une permission est toujours une capacité atomique et précise ; un acteur (humain, agent automatisé, tâche planifiée) compose librement l'ensemble des permissions dont il a besoin. Le compilateur vérifie la cohérence de ce graphe permission ↔ acteur ↔ action dans son ensemble : pas de permission qui ne serait jamais accordée à personne, pas d'acteur qui ne pourrait jamais rien déclencher, pas de vérification d'accès qui référencerait une capacité non déclarée.

## La Topologie — ce qui se passe

Une fois le Registre posé, la Topologie décrit l'enchaînement du comportement : les points d'entrée du système, les étapes qui les composent, et la façon dont chaque étape route vers la suivante en fonction de ses résultats.

Le principe directeur de la Topologie est la **fermeture** : toute bifurcation du comportement (condition, boucle, opération faillible, événement émis) doit mener quelque part — soit vers une suite du flux, soit vers une reconnaissance explicite et justifiée que ce cas n'est pas encore traité. Il n'existe pas, dans un projet DELSA valide, de chemin qui se termine dans le vide sans que ce soit une décision assumée.

## Trois formes d'asynchronisme

DELSA distingue explicitement trois façons différentes dont un comportement peut échapper à l'exécution strictement séquentielle :

1. **L'émission d'un événement**, qui termine légitimement un flux sans attendre de réponse — à charge pour un autre point du système de l'écouter.
2. **L'exécution jointe** de plusieurs opérations en parallèle, où le flux attend que l'ensemble des résultats soit disponible avant de continuer.
3. **La tâche détachée**, déclenchée sans jamais être attendue par le flux qui l'a lancée — typiquement pour des besoins de supervision périodique (heartbeat, sondage d'un service externe).

Chacune de ces trois formes a sa propre logique de fermeture : le langage ne les traite pas comme des variantes d'un même mécanisme, parce qu'elles n'offrent pas les mêmes garanties sur ce qui se passe après leur déclenchement.

## Modularité

Un projet DELSA est toujours composé d'un point d'entrée unique et d'un ensemble de modules qu'il importe. Chaque module ne rend visible que ce qu'il choisit explicitement d'exporter — tout le reste lui est strictement privé. Les imports ne sont jamais transitifs : chaque fichier doit déclarer explicitement tout ce dont il dépend, plutôt que d'hériter implicitement des dépendances d'un module qu'il importe.

Cette discipline vise un objectif précis : qu'il soit toujours possible, en lisant un seul fichier, de savoir exactement d'où vient chacun de ses éléments.

## Documentation intégrée au langage

Chaque fichier DELSA doit s'ouvrir sur une description en langage naturel de son rôle — ce qu'il représente, ce qu'il expose, ce qu'il consomme. Ce n'est pas une convention optionnelle : un fichier qui ne respecte pas cette règle est rejeté par le compilateur, au même titre qu'une incohérence structurelle. L'idée sous-jacente : un langage pensé pour décrire une architecture doit aussi s'auto-décrire, systématiquement.

## Vérification, pas exécution

Il est important de garder à l'esprit que chacune des notions ci-dessus n'a de valeur, dans DELSA, que parce qu'elle est **vérifiée mécaniquement** à la compilation. DELSA ne produit pas un système fonctionnel — il produit la garantie que la description d'un système, telle qu'écrite, est cohérente, fermée, et sans zone d'ombre non assumée. Ce qui se construit ensuite à partir de cette description (implémentation, outillage, génération) est un chantier distinct.
