# Organisation des données contenues dans la *bpdcc*

```
Authors : Cédric Prezelin
Version : 1.0
```
## Contexte
L'utilisation de **bpdcc** est réservée à une blockchain privée.  
Nous développons ici les communications inter-nœuds permettant de :  
1. Soumettre un nouveau document à la *blockchain*
2. Valider la conformité du document soumis

## Besoins et objectif
Ce document vise à décrire la structure de la section **data** d'un bloc au sein de la *bpdcc*.  
Le besoin s'exprime en deux points primordiaux :  
* l'expression de l'intégrité des documents à travers la blockchain.
* L'expression de l'accès aux documents.

L'objectif est d'implémenter une structure de données permettant de répondre aux besoins primordiaux.

## Description de la section *data* d'un bloc
Décrire primitives de 