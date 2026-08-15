# Aperçus visuels

Ces extraits sont présentés uniquement pour donner une texture visuelle au langage. Ils ne constituent pas une documentation d'apprentissage : aucune règle de syntaxe, de vérification ou de composition n'est expliquée ici.

## Point d'entrée d'un projet

Tout projet DELSA s'organise autour d'un point d'entrée unique, qui liste les modules qui composent le système :

```delsa
"""
Point d'entrée du projet — commerce. Importe l'ensemble des modules
métier : inventaire, ventes, dettes clients, dépenses, rapports.
"""
module main
import inventory
import sales
import debts
import expenses
import reporting
```

## Un module métier

Chaque module s'ouvre sur sa propre description, avant de déclarer ce qu'il expose et ce qu'il consomme :

```delsa
"""
Module sales — gestion des commandes de vente. Expose CreateOrder,
consomme les tables de inventory pour vérifier le stock disponible.
"""
module sales
import inventory
```

---

*D'autres aperçus (schémas d'architecture, captures de l'outillage) viendront enrichir cette page à mesure que le projet avance.*
