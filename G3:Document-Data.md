# Organisation des données contenues dans la *bpdcc*

```
Authors : Cédric Prezelin
Version : 1.0
```

## Besoins 
Les deux besoins sont :  
• la communication inter-nœuds pour l'ajout et l'approbation d'un nouveau document  
• La définition de la structure de la section *data* au sein d'un bloc  

## Développement

### Communication inter-nœuds

#### Objectifs
La communication inter-nœuds doit permettre de :  
1. Soumettre un nouveau document à la *blockchain*
2. Valider la conformité du document soumis

#### Développement
Soit **n** le nombre total de nœuds au sein d'un réseau privé.    
Soit **v** la liste des voisins d'un nœud.

Soit **n1** un nœud du réseau, **n1** souhaite soumettre un document au réseau pour l'intégrer à la *blockchain*.  



### Structure de la section *data*

#### Objectifs
La section `data` doit permettre :   
* l'expression de l'intégrité des documents.
* L'expression de l'accès aux documents.  

#### Développement
Liste des éléments :  
• `title` : Titre du document  
• `hash`: Correspond au hash du document voulant être intégré à la *blockchain*  
• `source`: enregistrement DNS A permettant d'accéder au document  


