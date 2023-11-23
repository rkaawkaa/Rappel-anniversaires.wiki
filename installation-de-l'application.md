# SOMMAIRE
1. Introduction
2. Création du build sur Android 
3. Téléchargement et installation de l'application sur Android
4. Bonus: Installation sur IOS et déploiement sur les stores
5. Conclusion

# 1. Introduction

Cette documentation explique comment installer une application React Native développée avec Expo et Expo Application Services (EAS) sur un téléphone réel en utilisant le fichier APK.
Nous expliquerons aussi rapidement comment déployer notre application sur les stores dans une partie Bonus.

# 2. Création du build sur Android

## Etapes préliminaires : 

Il faut avoir node.js, npm, expo-cli et eas-cli d'installer sur notre machine.
Puis il faut se déplacer dans le répertoire de notre projet  puis se connecter à eas et à expo en renseignant les commandes : 
```npm
eas login
expo login
```
et en renseignant son nom de compte et mot de passe.

Puis, lancer la commande : 
```npm
eas build --platform android
```

Ensuite, le build peut prendre une bonne quinzaine de minutes. A la suite de ça, expo nous fournit dans le terminal un lien pour télécharger le fichier aab. 

Un fichier AAB (Android App Bundle) est un format de fichier utilisé par Google pour empaqueter une application Android. Il contient toutes les ressources et le code de l'application, organisés de manière modulaire. Lorsqu'un utilisateur télécharge une application depuis le Google Play Store, ce dernier génère un APK (Android Package) spécifique à l'appareil de l'utilisateur à partir du fichier AAB.

L'AAB est plus avantageux que l'APK traditionnel, car il permet une distribution plus efficace et une réduction de la taille de l'application pour l'utilisateur final. Il optimise la distribution en ne fournissant que les ressources (telles que les images, les fichiers de langue et les bibliothèques natives) qui sont nécessaires pour un appareil spécifique. Ainsi, les utilisateurs téléchargent uniquement les parties de l'application dont ils ont besoin pour leur propre appareil, ce qui réduit la taille de l'application et accélère le processus de téléchargement et d'installation.

# 3. Téléchargement et installation de l'application sur Android

Pour pouvoir convertir notre fichier aab en un fichier APKS qui nous permet à la fin de télécharger notre application, il faut :
1. Télécharger le bundletool (jar) à partir de l'adresse suivante: https://github.com/google/bundletool/releases.
2. Récupérer le fichier AAB généré à la fin du build.
3. Exécuter la commande suivante pour générer un fichier APKS à partir de l'AAB :
```powershell
bundletool build-apks --bundle=chemin_vers_votre_fichier_aab --output=chemin_vers_votre_fichier_apks
```
4. Pour générer un APK spécifique à un appareil, connecter votre téléphone à l'ordinateur puis exécuter la commande suivante :
```powershell
bundletool get-device-spec --output=/chemin/de/sortie/fichier-de-configuration.json
```
Puis faire la commande : 
```powershell
 bundletool install-apks --apks=chemin_vers_votre_apks --device-spec=chemin_vers_votre_fichier_json. 
```

5. Pour générer des APK pour tous les ppareils, utiliser l'option --mode-universal comme ceci :
```powershell
bundletool build-apks --bundle=chemin_vers_votre_aab --output=chemin_vers_votre_apks --mode=universal
```

6. Finalement, changer l'extension des fichiers APKS générés en .zip puis dézippez-le pour récupérer le ou les fichiers APK.

7. Connectez le téléphone à votre ordinateur via un câble USB et transférer l'APK sur votre téléphone.

8. Sur le téléphone, naviguer vers le fichier APK transféré et lancer l'installation.

# 4. Bonus: Installation sur IOS et déploiement sur les stores

## Installation sur iOs

1. Se connecter à eas et expo, puis exécuter la commande : 
```npm
eas build --platform ios
```
2. Récupérez le fichier IPA généré lors de la construction.
3. Installez Apple Configurator 2 sur votre Mac.
4. Connectez votre iPhone à votre Mac via un câble USB.
5. Ouvrez Apple Configurator 2 et sélectionnez votre iPhone.
6. Faites glisser le fichier IPA sur l'icône de votre iPhone dans Apple Configurator 2 pour lancer l'installation de l'application.


## Déploiement sur les stores

### App Store 
1. Connectez-vous à votre compte développeur Apple Developer Console et accédez à l'App Store Connect.
2. Créez une nouvelle application ou sélectionnez une application existante.
3. Allez dans la section "Préparer pour la soumission" et téléchargez le fichier IPA généré précédemment.
4. Remplissez les informations requises sur la page des détails du produit, comme le titre de l'application, la description, les captures d'écran, etc.
5. Configurez le prix et la distribution de l'application.
6. Soumettez l'application pour examen. Une fois approuvée, l'application sera publiée sur l'Apple App Store.

### Play Store

Pour déployer une application React Native avec Expo et EAS sur le Google Play Store, vous devez suivre les étapes ci-dessous :

1. Créez un build Android : Exécutez la commande suivante pour lancer le build EAS pour Android : eas build --platform android.

2. Récupérez le fichier AAB (Android App Bundle) généré lors de la construction.

3. Connectez-vous à votre compte développeur sur la Google Play Console.

Si vous n'avez pas encore créé votre application sur la Google Play Console, cliquez sur "Créer une application" et remplissez les informations requises (nom de l'application, langue par défaut, etc.). Sinon, sélectionnez l'application existante pour laquelle vous souhaitez déployer la nouvelle version.

4. Allez dans la section "Gestion des versions" et sélectionnez l'onglet "Android App Bundles et APK" ou "Gestion des artefacts" selon la version de la console.

5. Cliquez sur le bouton "Créer une nouvelle version" ou "Créer une version" pour créer une nouvelle version de l'application.

6. Faites glisser et déposez le fichier AAB généré précédemment dans la zone prévue pour les téléchargements, ou cliquez sur "Parcourir les fichiers" pour sélectionner le fichier AAB sur votre ordinateur.

7. Remplissez les informations requises pour cette version, comme les notes de version et les modifications apportées.

8. Allez dans la section "Store Listing" ou "Fiche de l'application" et remplissez les informations requises, telles que le titre, la description, les captures d'écran, les vidéos promotionnelles, etc.

9. Configurez le prix et la distribution de l'application en accédant à la section "Prix et distribution". Sélectionnez les pays où vous souhaitez que votre application soit disponible et définissez le prix ou choisissez "Gratuit".

10. Une fois que vous avez complété toutes les informations requises et que vous êtes prêt à soumettre votre application pour examen, allez dans la section "Gestion des versions" et cliquez sur "Examen" ou "Soumettre pour examen" en haut à droite.

11. L'équipe de Google Play examinera votre application et, une fois approuvée, elle sera publiée sur le Google Play Store.

Assurez-vous de respecter les directives et les exigences de Google Play Store lors du déploiement de votre application pour éviter les retards ou les problèmes de rejet.

# 5. Conclusion

Cette documentation a expliqué comment installer une application React Native développée avec Expo et EAS sur un téléphone réel en utilisant le fichier APK pour Android et le fichier IPA pour iOS. De plus, elle a fourni des instructions pour déployer l'application sur les stores Google Play et Apple App.


**Retournez au [sommaire](Home)**