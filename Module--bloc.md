
	Authors : Frédéric Lauzin, Léa Deschamps, Camille Orgambide
	Version : 0.1

Ce document spécifie les différentes fonctions liées aux blocs et leurs utilités. 

## Structure d'un bloc

Un bloc contient les informations suivantes : 

- Un index
- Un timestamp pour stocker la date de création 
- Le hash du précédent bloc
- Des données stockées au sein du bloc
- Le hash du bloc courant permettant de garantir l'intégrité de son contenu 


## Définition de la classe 

Ci-après les différents attributs à créer pour la création d'un bloc. 

| Nom de l'attribut | Type  |
|--|--|
| index | Integer |
| timestamp | long |
| hash | String |
| previousHash | String |
| data | String |
| nonce | Integer |




## Fonctions

- run() 
> Boucle principale de la classe. Permet de lancer des tâches à intervalles réguliers.

- test() 
> Permet de faire des tests d'auto-vérification. 

- add(block) 
> Permet d'ajouter un bloc 

- del(block)
> Permet de supprimer un bloc

- get_info (hash, date, clé précédente, clé actuelle) 
> bloc/bloc+1 [WIP] :  Les blocks en cours de validation

- validate() 
> Valide un paquet 

- reject() 
> Rejette un paquet 

- list() 
> Permet de lister tous les documents 

- sign() 
> Permet de signer un document 


