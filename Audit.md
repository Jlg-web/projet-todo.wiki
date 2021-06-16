## Analyse du site concurrent TodoListMe

### Fonctionnement du site : 
Une application de todo-liste permettant de réaliser plusieurs actions :
- Créer des listes de tâches à effectuer et de les classer par catégories
- Ajouter, supprimer ou éditer des tâches
- Filtrer les tâches de la liste par ordre alphabétique, aléatoirement ou par top
- Un système de drag and drop permettant de glisser les todos dans 2 catégories « tomorrow » et « later »

### Frameworks utilisés :
Ce site utilise les frameworks javascript suivants :
- jQuery
- jQuey UI
- List.js

## Outils chrome - analyse de la performance

### Onglet Network

![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/img-1.jpg)
Affichage complet du site : **8.05 secondes**

![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/img-2.jpg)
Affichage complet du site (version slow 3G) : **32.77 secondes**


Le fichier le plus long à charger est le fichier « texture.png » qui correpsond à la texture
en background du site. Le fichier se charge en 0,45 secondes .
![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/img-3.jpg)

### Onglet Performance

**Ajout d'un item**
![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/img-4.jpg)

**Filtrer**
![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/img-5.jpg)


***


## Analyse de notre site Todos

### Fonctionnement du site : 

Une application de todo-liste permettant de réaliser plusieurs actions :
- Entrez un premier élément dans l’input de création de todo
- Ajouter ou supprimer des tâches de manière intuitive et claire
- Éditer une tâche en double cliquant sur celle-ci
- Filtrer les différentes tâches par tâche active, complétée ou voir 
l’ensemble des tâches
- Sélectionner plusieurs tâches et les supprimer en un clique

## Outils chrome - analyse de la performance

### Onglet Network

![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/todos-img-1.jpg)
Affichage complet du site : **6.38 secondes**

![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/todos-img-2.jpg)
Affichage complet du site (version slow 3G) : **12.92 secondes**

Le fichier le plus long à charger est le fichier « bootstrap-tour-standalone.css » 
Le fichier se charge en 0,06 secondes .
![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/todos-img-3.jpg)

### Onglet Performance

**Ajout d'un item**
![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/todos-img-4.jpg)

**Suppression d’un item**
![DESCRIPTION DE L'IMAGE](https://github.com/Jlg-web/projet-todo/blob/main/wiki/img/audit/todos-img-5.jpg)



# Conclusion
**Application concurrente**
- Application plutôt lente 
- Non optimisé ( poids des images …)
- Plusieurs fonctionnalités intéressantes ( système de filtres
et classement par catégories par exemple )

**Notre application**
- Rapide et optimisé
- Site intuitif
- L’ajout de différentes catégories comme sur
 l’application concurrente pourrait être intéreressant.
- Le code pourrait être amélioré (utilisation de javascript ES6, 
notation classe et constructor)


