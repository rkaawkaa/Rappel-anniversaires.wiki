# SOMMAIRE

## 1. Introduction
## 2. Architecture générale du projet
### 1. Technologies et outils utilisés
### 2. Structure du projet
### 3. Architecture de l'application
### 4. Flux des données
### 5. Navigation
### 6. Sécurité et authentification
## 3. Schéma de l'application
## 4. Conclusion

# 1. Introduction

RappelsAnniversaires est une application de gestion de rappels d'anniversaires, développée dans le cadre d'un projet tutoré de fin de licence professionnelle en développement mobile à l'IUT de La Rochelle. L'objectif principal de cette application est de faciliter la vie des utilisateurs en leur offrant un outil simple et pratique pour se souvenir des dates d'anniversaires de leurs proches et ne jamais manquer de leur souhaiter un joyeux anniversaire.

L'application est conçue pour être accessible et utile à un large public, quel que soit leur âge, leur classe sociale ou leur sexe. Les fonctionnalités principales de RappelsAnniversaires comprennent la création de contacts avec leurs dates de naissance, l'envoi automatisé de messages SMS pour rappeler les anniversaires. D'autres fonctionnalités sont en cours de développement ou prévues pour l'avenir, telles que la possibilité d'associer des cadeaux et lieux d'anniversaires préférés à chaque contact, la création d'événements d'anniversaires avec des listes d'invités, et bien plus encore.

Cette documentation a pour objectif de présenter l'architecture générale du projet RappelsAnniversaires, en décrivant les différents dossiers, fichiers et composants qui composent le code source de l'application. Elle permettra aux développeurs et aux personnes intéressées de mieux comprendre le fonctionnement de l'application et de faciliter son évolution et sa maintenance.


# 2. Architecture générale du projet

## 1. Technologies et outils utilisés

Dans cette section, nous allons présenter les principales technologies, bibliothèques, services externes et outils utilisés pour le développement de l'application RappelsAnniversaires.

### 2.1. Technologies et bibliothèques

Le projet RappelsAnniversaires a été développé en utilisant les technologies et bibliothèques suivantes :

- React Native : un framework de développement d'applications mobiles multiplateformes basé sur JavaScript et React.
- Expo : un ensemble d'outils et de services pour la création et la publication d'applications React Native sans avoir à manipuler directement les projets natifs.
- TypeScript : un langage de programmation qui étend JavaScript en ajoutant des types statiques, améliorant ainsi la qualité et la maintenabilité du code.
- Expo SDK : un ensemble de bibliothèques et de modules pour faciliter le développement d'applications React Native avec Expo, y compris expo-notifications, expo-image-picker, etc.
- AsyncStorage : une bibliothèque pour stocker et gérer les données de manière asynchrone sur le dispositif de l'utilisateur.
- Moment.js : une bibliothèque pour manipuler les dates et les heures dans JavaScript.
- Une multitude d'autres librairies tierces pour un développement plus rapide.

### 2.2 Services externes et API

L'application RappelsAnniversaires utilise plusieurs services externes et API pour étendre ses fonctionnalités :

- Firebase Realtime Database : un service de base de données en temps réel fourni par Google pour stocker et synchroniser les données entre les clients et le serveur.
- Firebase Cloud Messaging : un service de messagerie pour envoyer des notifications et des messages entre l'application et le serveur.
- Twilio : un service de communication qui permet d'envoyer des SMS et d'effectuer des appels téléphoniques via des API.
- Firebase Admin : un SDK pour intégrer les fonctionnalités de Firebase dans les applications côté serveur.
- Firebase Cloud Function : un service serverless qui permet d'exécuter du code à fréquences régulières ou en réponse à des évènements. 

### 2.3 Outils de développement

Les outils de développement utilisés pour le projet RappelsAnniversaires incluent :

- VS Code : un éditeur de code polyvalent avec des extensions pour faciliter le développement d'applications React Native.
- GitLab : une plateforme de gestion de code source et de développement collaboratif basée sur Git.
- Trello : un outil de gestion de projet pour organiser les tâches, les priorités et les responsabilités au sein de l'équipe.
- Miro : un tableau blanc en ligne pour la collaboration visuelle, utilisé pour les critères d'acceptation, les User Stories, le story mapping, etc.
- Figma : un outil de design et de prototypage pour créer des maquettes et des interfaces utilisateur.

### 2.4 Plateformes cibles
L'application RappelsAnniversaires a été conçue pour fonctionner sur les plateformes suivantes :

- Android : l'application a été optimisée pour les smartphones et les tablettes Android.
- iOS : l'application a été optimisée pour les iPhones et les iPads.


## 2. Structure du projet

Le projet est organisé en plusieurs dossiers et fichiers principaux qui sont décrits ci-dessous :

- .expo : Dossier généré automatiquement par Expo, contenant des fichiers de configuration spécifiques à Expo.
- assets : Dossier contenant toutes les images utilisées dans l'application.
- functions : Dossier généré automatiquement après l'exécution de la commande firebase init avec Cloud Functions. Il contient les fonctions Firebase Cloud Functions.
- node_modules : Dossier contenant toutes les dépendances du projet installées via npm ou yarn.<br><br>

Dans le dossier src, on retrouve les sous-dossiers suivants :

- components : Dossier contenant les composants réutilisables dans l'application, tels que BirthCard, ContactCard, MainTitle, BottomNavigationBar, CustomButton, CustomInputText, etc.
- screens : Dossier contenant les écrans navigables de l'application : ContactForm, - ContactScreen, HomeScreen et SettingsScreen.
- models : Dossier contenant les modèles de données, comme le type exporté "Contact".
- constants : Dossier contenant des constantes utilisées dans l'application, comme les genres, les catégories possibles pour les contacts, et des couleurs réutilisées à différents endroits.
- firebase : Dossier contenant des fonctions exportées pour interagir avec la base de données Realtime Database et la configuration pour la base de données Firebase.
- stack : Dossier contenant le fichier décrivant la stack pour l'écran Contact (avec ContactScreen et ContactForm).<br><br>

Les fichiers importants du projet sont les suivants :

- .env : Fichier contenant les données sensibles pour se connecter à la base de données Firebase.
- .firebaserc : Fichier de configuration pour Firebase.
- .gitignore : Fichier indiquant les dossiers et fichiers à ignorer par Git.
- app.config.js : Fichier de configuration de l'application Expo, contenant des informations sur le projet et des données sensibles pour se connecter à la base de données Firebase.
- app.json : Fichier de configuration de l'application Expo, contenant des informations sur le nom, l'icône, le style de l'interface utilisateur, les plugins, etc.
- app.tsx : Fichier principal de l'application, où est initialisée la navigation et la synchronisation des données.
- eas.json : Fichier de configuration pour Expo Application Services (EAS), définissant les paramètres pour les environnements de développement, de prévisualisation et de production.
- firebase.json : Fichier de configuration pour les fonctions Firebase, spécifiant les fichiers à ignorer.
- metro.config.js : Fichier de configuration pour le packager Metro, permettant d'ajouter des extensions de fichiers spécifiques.
- package.json et package-lock.json (ou yarn.lock) : Fichiers contenant les informations sur les dépendances du projet et leurs versions.
- tsconfig.json : Fichier de configuration pour TypeScript, définissant les options de compilation et les chemins d'inclusion.

L'ensemble de ces dossiers et fichiers forme la structure de base du projet React Native avec Expo, permettant une organisation claire et une compréhension aisée de l'architecture du projet. Cette structure facilite le développement et la maintenance de l'application au fil du temps.


## 3. Architecture de l'application

L'application Rappel Anniversaires possède une architecture bien organisée qui se compose de plusieurs composants, services, librairies et modules interagissant entre eux. Voici une description de ces éléments et de leurs interactions.

### 3.1. Ecrans de l'application :

- Homescreen : Écran des anniversaires qui liste les prochains anniversaires des contacts par mois. Il utilise une FlatList avec des composants BirthdayCard pour afficher les anniversaires.
- Contactscreen : Écran qui liste les contacts en utilisant une FlatList et des composants ContactCard. Il permet également d'éditer ou de supprimer un contact.
- Contactform : Formulaire permettant de créer ou de modifier un contact et ses différentes propriétés.
- Settingsscreen : Écran des paramètres, actuellement vide mais prévu pour accueillir des informations utilisateur, des préférences, etc.

### 3.2. Composants de l'application :

- BottomNavigationBar : Barre de navigation pour naviguer entre les différents écrans.
- Composants réutilisables : CustomButton, CustomInputText, CustomPicker, CustomDatePicker et MainTitle sont des composants utilisés dans le ContactForm et ailleurs dans l'application pour faciliter la sélection d'options, la saisie de texte, le choix de dates, etc.
- BirthdayCard et ContactCard sont deux composants utilisées par le composant FlatList permettant d'afficher pour chaque contact une carte avec des données sur le-dit contact.

### 3.3. Services :

- Firebase Realtime Database : Utilisé pour stocker et gérer les données des contacts. Les actions de création, modification et suppression de contacts sont reflétées dans la base de données Firebase.
- Firebase Cloud Functions : Permet d'envoyer des messages via Twilio. Le fichier index.js du dossier "functions" contient le code pour récupérer les contacts ayant un anniversaire et envoyer un SMS avec Twilio.
- AsyncStorage : Utilisé pour stocker les contacts localement sur l'appareil. Les données sont synchronisées avec la base de données Firebase.

### 3.4. Rôle de TypeScript :

TypeScript est utilisé dans le projet pour apporter un typage statique, éviter les erreurs, et maintenir un code propre et maintenable. Il facilite la collaboration et la compréhension du code en ajoutant des types et en améliorant l'auto-complétion et la vérification d'erreurs dans l'éditeur de code.


En résumé, l'architecture de l'application Rappel Anniversaires est bien organisée, avec des composants clairement définis, des services intégrés et une gestion efficace des données. Les interactions entre les différents éléments assurent un fonctionnement fluide et une expérience utilisateur agréable.

## 4. Flux des données

Le flux de données dans l'application Rappel Anniversaires est géré principalement par AsyncStorage et Firebase Realtime Database. Bien que des solutions comme Redux, MobX ou le contexte de React puissent être utilisées pour gérer les données, cette application gère les données sans utiliser ces bibliothèques. Voici un aperçu du flux de données et des interactions entre les différentes parties de l'application :

### 4.1.Récupération des données :

- Les écrans Homescreen et Contactscreen récupèrent les données des contacts à partir d'AsyncStorage ou de Firebase Realtime Database.
- La fonction cloud (index.js) récupère également les données des contacts à partir de Firebase Realtime Database pour envoyer des messages de rappels d'anniversaire via Twilio.

### 4.2.Mise à jour des données :

- Lors de la création, modification ou suppression d'un contact, les actions sont effectuées à la fois dans AsyncStorage et dans Firebase Realtime Database pour assurer la synchronisation des deux sources de données.
- Les données dans AsyncStorage et Firebase Realtime Database sont également synchronisées dans le fichier App.tsx, assurant la cohérence des données entre les deux sources.

### 4.3.Passage des données aux composants :

- Les données des contacts récupérées par Homescreen et Contactscreen sont transmises aux FlatLists correspondantes, qui utilisent des composants BirthdayCard et ContactCard pour afficher les informations sur les contacts.
- Le composant ContactForm reçoit les données du contact sélectionné pour la modification et met à jour les données lors de la soumission du formulaire.

### 4.4.Stockage local et distant des données :

- AsyncStorage est utilisé pour stocker les données localement sur l'appareil, permettant un accès rapide et une persistance des données même en l'absence de connexion Internet.
- Firebase Realtime Database stocke les données dans le cloud, permettant une synchronisation en temps réel et un accès aux données depuis différents appareils ou plateformes.


En résumé, le flux de données dans l'application Rappel Anniversaires est géré efficacement grâce à l'utilisation d'AsyncStorage et de Firebase Realtime Database. Les données sont récupérées, mises à jour et transmises entre les différentes parties de l'application de manière cohérente et synchronisée, offrant ainsi une expérience utilisateur fluide et une gestion des données robuste.

## 5. Navigation

La navigation dans l'application Rappel Anniversaires est gérée principalement par React Navigation / Native. Les différentes routes, écrans et composants de navigation sont organisés de manière claire et intuitive, offrant une expérience utilisateur fluide et une navigation facile entre les différentes parties de l'application. Voici un aperçu des éléments de navigation utilisés dans l'application en se basant sur le code fourni :

### 5.1.Routes et écrans :

- HomeScreen : Écran principal de l'application qui affiche les anniversaires à venir des contacts par mois.
- ContactScreen : Écran qui liste les contacts de l'utilisateur.
- ContactForm : Formulaire permettant de créer ou de modifier un contact et ses différentes propriétés.
- SettingsScreen : Écran des paramètres, qui pourra accueillir ultérieurement des informations sur l'utilisateur, la possibilité de se déconnecter, de gérer des préférences, etc.

### 5.2.Composants de navigation :

- BottomNavigationBar : Barre de navigation située en bas de l'écran, permettant de naviguer facilement entre les écrans HomeScreen, ContactScreen et SettingsScreen. Elle utilise le composant Tab.Navigator de React Navigation / Bottom-Tabs pour organiser les différents écrans et personnaliser les icônes et labels de la barre de navigation.
- ContactStack : Ce composant est un createStackNavigator de React Navigation qui gère la navigation entre l'écran ContactScreen et l'écran ContactForm. Il permet de passer les données du contact sélectionné (le cas échéant) lors de la navigation vers l'écran ContactForm.

### 5.3. Technologies de navigation :

- React Navigation : Une bibliothèque de navigation populaire pour les applications React Native qui offre des solutions de navigation flexibles et personnalisables pour gérer les transitions entre les écrans et le passage des données.
- React-navigation/bottom-tabs : Une bibliothèque qui permet de créer facilement des barres de navigation inférieures (bottom tab navigators) avec des icônes et des libellés personnalisés. Elle offre une navigation fluide et intuitive entre les différents écrans d'une application.
- React-navigation/stack : Une bibliothèque de navigation pour créer des stack navigators, offrant une navigation basée sur des piles d'écrans. Les écrans s'empilent les uns sur les autres à mesure que l'utilisateur navigue dans l'application, et peuvent être désempilés pour revenir en arrière. Elle gère également les animations et les transitions d'écran par défaut.

Le fichier App.tsx intègre le composant BottomNavigationBar au sein du composant NavigationContainer, qui est le point d'entrée de la navigation de l'application. Le composant Toast est également inclus pour gérer les notifications à l'utilisateur.

En conclusion, la navigation dans l'application Rappel Anniversaires est gérée de manière efficace et intuitive grâce à l'utilisation de React Navigation, Bottom Nav et de React Navigation Stack. Les différentes routes, écrans et composants de navigation sont organisés de manière claire, offrant aux utilisateurs une expérience fluide et facile lorsqu'ils naviguent entre les différentes parties de l'application.

## 6. Sécurité et authentification

L'application Rappel Anniversaires ne nécessite pas d'autorisation ni d'authentification utilisateur, car elle ne permet pas encore aux utilisateurs de se connecter ni de gérer des catégories d'utilisateurs avec des autorisations spécifiques.

 Néanmoins, la sécurité des informations d'identification sensibles et des clés d'API est une préoccupation importante.

Afin de sécuriser les données sensibles, l'application utilise un fichier .env pour stocker les clés d'API et les informations d'identification de Firebase. Ce fichier .env est ajouté au fichier .gitignore, ce qui signifie qu'il n'est pas suivi par le système de contrôle de version et ne sera pas inclus dans les dépôts Git publics. Pour les informations confidentielles de Twilio par exemple, nous sommes également passé par une configuration de la cloud function pour ne pas avoir à divulguer ces informations dans le code. 
Tout cela permet de protéger les informations d'identification et les clés d'API contre l'accès non autorisé et les fuites potentielles.

En résumé, bien que l'application Rappel Anniversaires ne gère pas l'autorisation ni l'authentification utilisateur, elle prend en compte la sécurité des informations d'identification et des clés d'API en les stockant dans un fichier .env sécurisé et en les excluant du suivi dans le système de contrôle de version.


# 2. Schéma de l'application

Pour consulter le schéma de l'application sur Miro, cliquez sur [ce lien](https://miro.com/app/board/uXjVMbsIOhQ=/?moveToWidget=3458764550898934803&cot=14)
<br>

Sinon, le voici:
![image](https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/4321814b-24aa-419d-babe-2f096b299ae3)


# 3. Conclusion

L'application Rappel Anniversaires offre une expérience utilisateur riche et fonctionnelle en tirant parti de diverses technologies et bibliothèques. Elle gère la navigation, les flux de données, l'intégration avec Firebase et Twilio, et permet l'accès aux contacts et la gestion des anniversaires avec ou sans connexion Internet. Le code est bien ordonné dans des dossiers et sous-dossiers afin de faciliter son futur développement et sa maintenabilité. 

C'est donc une application **React Native** écrite avec **TypeScript**.<br><br> Nous avons utilisé **Expo** pour nous aider dans le processus de création, de développement, de gestion et de déploiement de l'application, notamment **Expo CLI** pour créer notre application, **Expo SDK** pour utiliser certaines bibliothèques comme celles permettant d'envoyer et de recevoir des notifications ou bien d'ouvrir la galerie photos du téléphone, **Expo Client** avec Expo Go pour nous aider durant la phase de développement (pour pouvoir développer sur notre téléphone ou sur un émulateur rapidement et utiliser un debugger et le hot reload) puis **EAS** pour pouvoir build notre application. <br><br>
Nous pouvons aussi constater que pour l'enregistrement de nos données, nous utilisons **FireBase RealTime Database** conjointement avec **Asyncstorage.**<br> <br>
Pour l'envois des SMS, nous avons dû utilisé **FireBase Admin** pour gérer Firebase et récupérer les données de notre base de données **RealTime**, **FireBase Cloud Functions** pour écrire une fonction qui s'éxécute à fréquences régulières, celle-ci utilisant **Twilio** pour l'envoi des SMS.
<br>
Finalement, pour l'envoi des notifications, nous avons utilisé la librairie **expo-notifications** pour recevoir les notifications et générer un token, et **Firebase Cloud Messaging** pour l'envoi des notifications.


**Retournez au sommaire [ici](home)**