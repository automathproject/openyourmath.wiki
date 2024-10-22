# Description et objectifs

Cette application est destinée à l'usage des professeurs de mathématiques et des élèves / étudiants. Elle a pour objectif de regrouper un grand nombre de ressources de type "exercice de maths" sous de multiples formats.

## LaTeX

Les enseignant-es utilisent généralement un éditeur Wysiwyg (Word ou OpenOffice par exemple) ou LaTeX. Le format le plus fonctionnel et interopérable étant sans nul doute LaTeX pour écrire des formules mathématiques, c'est le point d'entrée qui a été choisi ici. 

## Base d'exercices

Chaque exercice est contenu dans un fichier nommé sous la forme `uuid.tex` non compilable et stocké notamment sur ce [dépôt](https://github.com/smaxx73/Exercices). Chaque uuid est une chaîne de 4 caractères a priori unique.

Une structure particulière est utilisée. 

- elle est utilisable directement en LaTeX via les preambules proposés sur ce même [dépôt](https://github.com/smaxx73/Exercices). Un simple appel à l'identifiant uuid permet d'ajouter l'exercice dans sa feuille d'exercices.
- elle permet un export aisé sous un format manipulable par une application web. 

## Formatage en JSON

Un script convertit chaque fichier `uuid.tex`en `uuid.json` contenant les informations nécessaires à la description de l'exercice : quelques métadonnées (titre, auteur, thème...) et le contenu sous forme de texte et de formules. 

Chaque fichier JSON peut être exploité pour un affichage HTML.

## Affichage

Chaque exercice peut être affiché par un navigateur internet dans une page web. L'application Openyourmath a pour objectif de gérer efficacement ces ressources dans une logique "enseignant" qui cherche des sources d'exercice pour construire ses supports pédagogiques et une logique "étudiant" qui cherche des exercices, avec ou sans solutions, pour travailler en autonomie. 

## Export et multimodalité

L'application doit pouvoir permettre d'afficher chaque ressource de manière lisible pour l'utilisateur depuis n'importe quel navigateur internet, sur petit ou grand écran. Elle favorise également le partage des sources pour pouvoir les modifier ou les personnaliser. Elle doit aussi offrir un maximum de flexibilité pour un export ou conversion dans un format différent qui conviendra à l'utilisateur. 