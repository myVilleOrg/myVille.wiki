# Frontend
Notre architecture frontend se base sur le framework Angularjs, de ce fait nous avons décidé de scinder l'application en controlleur et vue.
Nous avons décidé d'organiser l'application qu'on peut schématiser simplement comme ceci :
```
myVille
│   README.md  
│
└─app
   │   index.html
   │
   └───script
       │   app.js
       └───controllers
       |
       └───directives
       |
       └───services
```
Le fichier app.js sert à effectuer le routage, mais également d'injecter les dépendances dans les différents controlleurs.
Dans le dossier controllers, pour chaque vue nécessitant un controlleur : on l'on ajoute dans ce dossier, le controlleur le plus important est main.js, c'est ce dernier qui gère l'interactivité avec la carte.
Dans le dossier directives, nous avons nos propres balises HTML pour simplifier celle que l'on utilise le plus souvent.
Dans le dossier services, on a le service qui gère l'authentification mais également tout le lien avec l'API du backend.

#Backend
