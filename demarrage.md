Pour démarrer le projet, il faut tout d'abord avoir installé:
- npm 
- expo 
- node js

npm est le node package manager de node.Js. Il faut se rendre sur le site de node.Js pour l'installer. Une fois npm installé, on peut installer expo en faisant la commande suivante : 
```npm
npm install -g expo-cli
```
<br>
Je peux ensuite vérifier qu'ils sont bien installés en faisant les commandes: 

```npm
npm -v
expo --version  ou expo whoami
``` 

Puis pour créer un projet avec typescript, j'utilise expo qui me facilite le travail en lancant la commande : 
```npm
expo init rappelAnniversaires
```

Puis mon projet est crée avec les fichiers de bases tels que App.tsx, babel.config.js, tsconfig.json et package.json...

Je me déplace ensuite dans mon projet et je lance le serveur de développement : 

```npm 
cd ./rappel-anniversaires
expo start
``` 
Puis 2 solutions s'offrent à moi : 

- Je peux lancer le projet sur un émulateur en passant par Android Studio en appuyant sur a, cela lancera l'application automatiquement sur l'émulateur
- Je peux lancer le projet sur mon téléphone.
<br>
Pour me connecter à mon téléphone,je dois télécharger l'application expo go, puis je scan le QR code, cela lance l'application sur mon téléphone <br>
Puis je lance : 

<br>
Pour pouvoir débuguer et développer facilement, je peux utiliser React-devtools. 
D'abord il faut l'installer, puis activer le mode débogage en cliquant sur "Enable Remote Debugging" (Activer le débogage à distance). Ceci ouvrira une nouvelle fenêtre de navigateur Chrome et je peux ensuite aller dans la console et voir les messages de logs.

<br><br>
J'ai désormais un projet React-native avec Typescript que je peux lancer sur un émulateur ou sur mon propre téléphone, et profiter du hot reload et du debugger pour développer plus efficacement et rapidement.
