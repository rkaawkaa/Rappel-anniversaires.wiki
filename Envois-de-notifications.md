# SOMMAIRE
1. Installation des dépendances
2. Configuration de l'application  
3. Expo Development Client
4. Création et configuration du projet Firebase
5. Envoi de notifications 
6. Conclusion

# 1. Installation des dépendances

Il faut tout d'abord installer firebase app et messaging en effectuant les commandes : 
```npm
npm install --save @react-native-firebase/app
npm install --save @react-native-firebase/messaging
```

# 2. Configuration de l'application

a. Demande de permission

Puis, dans le fichier App.tsx, nous pouvons importer et écrire ce code suivant : 
```
import messaging from '@react-native-firebase/messaging';
import { Alert } from 'react-native';

const requestUserPermission = async () => {
    const authStatus = await messaging().requestPermission();
    const enabled =
      authStatus === messaging.AuthorizationStatus.AUTHORIZED ||
      authStatus === messaging.AuthorizationStatus.PROVISIONAL;

    if (enabled) {
      console.log('Authorization status:', authStatus);
    }
``` 

C'est une fonction asynchrone qui demande la permission de l'utilisateur pour recevoir des notifications. Elle vérifie si les notifications sont autorisées ou provisoirement autorisées et, dans ce cas, elle affiche le statut d'autorisation dans la console.

b. Gestion des notifications

Puis on écrit dans le useEffect le code suivant : 
```npm
 const handlePermissionAndNotif = async () => {
      await requestUserPermission();
      messaging()
        .getToken()
        .then((token) => {
          console.log(token);
        });
      messaging()
        .getInitialNotification()
        .then((remoteMessage) => {
          if (remoteMessage) {
            console.log(
              'Notification caused app to open from quit state:',
              remoteMessage.notification,
            );
          }
        });

      messaging().onNotificationOpenedApp(async (remoteMessage) => {
        console.log(
          'Notification caused app to open from background state:',
          remoteMessage.notification,
        );
      });
      messaging().setBackgroundMessageHandler(async (remoteMessage) => {
        console.log('Message handled in the background!', remoteMessage);
      });
     const unsubscribe = messaging().onMessage(async (remoteMessage) => {
        Alert.alert(
          'A new FCM message arrived!',
          JSON.stringify(remoteMessage),
        );
      });

      return unsubscribe;
    };
handlePermissionAndNotif()
```

await requestUserPermission(); : demande la permission de l'utilisateur pour les notifications et attend qu'elle soit résolue.
messaging().getToken().then((token) => {console.log(token);}); : récupère le token FCM pour l'appareil et l'affiche dans la console.
getInitialNotification: Cette fonction est utilisée pour récupérer la notification qui a lancé l'application lorsqu'elle était complètement fermée (état "quitté"). Si l'utilisateur clique sur une notification et que cela ouvre l'application, vous pouvez utiliser cette fonction pour récupérer les données de la notification et effectuer des actions en conséquence.

onNotificationOpenedApp: Cette fonction est un gestionnaire d'événements qui est déclenché lorsque l'application est en arrière-plan et que l'utilisateur clique sur une notification entrante. Cette fonction vous permet de gérer les actions à effectuer lorsque l'application est ramenée au premier plan à la suite d'une interaction de l'utilisateur avec une notification.

setBackgroundMessageHandler: Cette fonction est un gestionnaire d'événements qui est déclenché lorsque l'application est en arrière-plan et qu'un message est reçu. Cette fonction vous permet de gérer et de traiter les messages reçus lorsque l'application est en arrière-plan. Notez que cette fonction est spécifique à React Native Firebase et ne fait pas partie de la bibliothèque Expo.

const unsubscribe: Ceci est une fonction de nettoyage qui est retournée par messaging().onMessage(). Lorsque vous vous abonnez à un gestionnaire d'événements, il est important de vous désabonner de cet événement lorsque vous n'en avez plus besoin (par exemple, lorsque le composant est démonté). Cela permet d'éviter des problèmes de performances et des fuites de mémoire. En assignant la fonction de désabonnement à const unsubscribe, vous pouvez ensuite appeler unsubscribe() pour vous désabonner de l'événement lorsque cela est nécessaire. Dans le contexte de useEffect, cela se fait généralement en retournant la fonction de nettoyage à l'intérieur de useEffect.


Ces fonctions sont donc utiles si nous souhaitons effectuer des actions spécifiques lors de l'ouverture des notifications. Dans notre cas, nous ne voulons rien faire de particuliers.

Nous pouvons simplement laisser la fonction affichant le token. 

# 3. Expo Development Client

Puis il faut utiliser expo-dev-client avec la commande : 
```npm
npm install expo-dev-client
```
Expo Development Client est un outil qui vous permet de construire et de tester rapidement des applications React Native avec Expo tout en ayant la possibilité d'utiliser des modules natifs personnalisés. Avec Expo Development Client, vous pouvez créer une version de développement de votre application qui peut être installée sur des appareils iOS et Android pour tester et itérer rapidement.
Contrairement à l'application Expo Go, qui ne prend en charge que les API Expo, le client de développement Expo vous permet d'utiliser des modules natifs personnalisés en plus des API Expo.
Pour tester les FCM, il faut donc utiliser expo-dev-client.

Ensuite, il faut se créer un compte ou se connecter à son compte expo.
Puis il faut installer l'expo eas-cli avec la commande : 
```npm
npm install eas-cli
```

eas-cli est une interface de ligne de commande pour utiliser les services EAS (Expo Application Services) d'Expo. Elle vous permet donc d'interagir directement avec les services et outils d'expo via votre terminal.

Puis, il faut se placer dans son projet et se logger sur son compte expo en écrivant la commande : 
```npm
eas login
```
Cette authentification est nécessaire pour que les services EAS puissent associer les builds et les déploiements à votre compte et à vos projets.

Puis nous pouvons enfin lancer la commande :
```npm
eas build --profile development --platform android
```
Cette commande sert à créer un build de développement de votre application pour la plateforme Android en utilisant les services de build EAS. 
La commande utilise le profil de build spécifié (development dans ce cas) pour déterminer les paramètres de configuration appropriés pour votre application. Les profils de build sont définis dans le fichier eas.json de votre projet, puis envoie le code de votre application et les paramètres de configuration aux serveurs EAS, qui créent un fichier APK (Android) ou IPA (iOS) de votre application en utilisant les outils de build appropriés. Pour les builds Android, EAS utilise généralement Gradle, tandis que pour les builds iOS, il utilise Xcode.
Une fois le build terminé, la commande vous fournira un lien de téléchargement pour récupérer le fichier APK ou IPA généré. Vous pouvez utiliser ce fichier pour installer l'application sur des appareils de test ou le soumettre aux magasins d'applications (Google Play Store pour Android ou App Store pour iOS).

Durant cette phase, nous créeons un android keystore : 
c'est un système de stockage de clés cryptographiques spécifique à Android. Il est utilisé pour stocker et gérer les clés cryptographiques qui sont utilisées pour signer les applications Android avant leur distribution et leur installation sur les appareils. La signature d'une application garantit l'intégrité du code et confirme l'identité de l'auteur de l'application.

Lorsque vous créez une application Android, vous devez générer une clé de signature (aussi appelée clé privée) et l'enregistrer dans un fichier keystore. Le fichier keystore contient également un certificat associé à la clé privée (clé publique). Ce certificat est utilisé pour vérifier la signature de l'application.

# 4. Création et configuration du projet Firebase

Puis sur Firebase, nous pouvons créer un nouveau projet Android si nous voulons tester notre code sur Android. Nous donnons le même Android Package Name que celui de notre "app.json" ou de notre "app.config.js". Puis, pour fournir les certificats SHA-1, il faut se mettre dans notre projet, être loggé sur expo et lancer la commande : 
```npm
eas credentials
```
Ensuite, sélectionner Android ou IOS ( ici, Android), puis development ou production (ici development), puis selectionner Keystore. 
On voit désormais s'afficher 2 clés SHA1 FingerPrint, que nous renseignons dans notre projet Firebase Android App.
Les credentials sont des informations d'identification telles que les clés de signature, les certificats, les identifiants API, etc., nécessaires pour construire et déployer votre application. La commande eas credentials vous permet d'afficher, de créer, de mettre à jour et de supprimer les credentials pour votre application sur les plateformes iOS et Android.


Dans le contexte du développement d'applications Android, le certificat de signature de débogage SHA-1 est utilisé pour identifier de manière unique les applications lorsqu'elles sont construites en mode débogage. Google utilise ces empreintes digitales pour s'assurer que l'application qui accède à ses services (tels que Google Maps, Firebase, etc.) est autorisée à le faire. 

Puis, il faut télécharger le google-services.json de notre application Android de Firebase et placer ce fichier à la racine de notre projet.
Puis, dans notre app.json, ajouter dans la section android le code suivant :
```javascript
"googleServicesFile": "./google-services.json"
```
 Il contient des informations d'identification et des paramètres de configuration pour les différents services Firebase que vous utilisez dans votre application, tels que l'authentification, les notifications push, Firestore, etc.

Ce fichier permet à votre application Android de se connecter à votre projet Firebase et d'utiliser ses services. Il contient des informations telles que l'ID de l'application, l'ID du projet Firebase, l'URL de la base de données, l'ID de l'API, etc. Il est essentiel d'inclure ce fichier dans votre projet pour que les services Firebase fonctionnent correctement avec votre application.

Dans le fichier app.json, la ligne "googleServicesFile": "./google-services.json" indique à Expo où trouver le fichier google-services.json dans votre projet. Expo utilise cette information pour configurer automatiquement les services Firebase dans votre application Android lors de la construction de l'APK ou de l'AAB.

Finalement, nous devons relancer le build après ces modifications avec la commande ; 
```npm
eas build --profile development --platform android
```
Puis, en suivant le lien, nous pouvons télécharger l'apk de notre application pour installer notre application sur le téléphone.

Puis, nous devons mettre en place notre server_key pour pouvoir envoyer des notifications : 
Dans les paramètres du projet Firebase, dans cloud messaging, il faut activer le cloud API messaging, puis récupérer la clé de serveur. Puis il faut la lier à notre serveur expo avec la commande : 
```npm
expo push:android:upload --api-key <notre_clé_server>
```

La commande expo push:android:upload --api-key <notre_clé_server> est utilisée pour configurer les notifications push Expo pour les applications Android. Cette commande télécharge la clé serveur FCM (Firebase Cloud Messaging) de votre projet Firebase sur les serveurs Expo. Lorsque vous utilisez les notifications push Expo, les serveurs Expo envoient les notifications à vos utilisateurs via FCM en utilisant cette clé.

La clé serveur FCM est utilisée pour authentifier les demandes auprès des services FCM. En téléchargeant votre clé serveur FCM sur les serveurs Expo, vous permettez à Expo d'envoyer des notifications push en votre nom à l'aide de Firebase Cloud Messaging.


Puis nous pouvons enfin lancer la commande 
```npm
expo start --dev-client
```
Puis, il faut renseigner l'url de metro et la renseigner dans notre version téléchargée précedemment avec le apk.

# 5. Envoi de notifications 

Nous pouvons enfin envoyé des notifications, il suffit d'aller dans notre projet Firebase, dans la section **Engager**, **Messaging**, puis **Créer une campagne.**
Nous pouvons ensuite renseigner un titre, un texte, éventuellement une image et un nom de notification.
Puis pour l'envoyer, il faut renseigner le token : c'est celui que nous avons logger ici :
```npm
     await requestUserPermission();
      messaging()
        .getToken()
        .then((token) => {
          console.log(token);
        });
```
Nous le récupérons et l'insérons dans FireBase. 
Nous pouvons désormais envoyer les notifications et tester leur fonctionnement.

# 6. Conclusion

En conclusion, l'utilisation des notifications push est un moyen efficace pour les applications mobiles de communiquer des informations importantes aux utilisateurs et d'augmenter l'engagement. Dans cet exemple, nous avons exploré la manière d'intégrer Firebase Cloud Messaging (FCM) dans une application React Native pour envoyer et recevoir des notifications push. Nous avons également vu comment gérer les autorisations et les différentes étapes pour créer et envoyer des notifications aux utilisateurs. Il est crucial de bien comprendre ces concepts et de les adapter aux besoins spécifiques de votre application afin d'optimiser l'expérience utilisateur et d'atteindre les objectifs de votre projet.


**Vous pouvez revenir au [sommaire.](Home)**