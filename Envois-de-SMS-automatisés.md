# SOMMAIRE
1. Introduction
2. Configuration initiale avec création du compte Twilio et installation de Firebase CLI
3. Intégration de Twilio et Firebase Cloud Functions
4. Création de la fonction d'envoi de SMS
5. Déploiement de la fonction Cloud
6. Modification de la fonction Cloud
7. Conclusion

# 1. Introduction

Dans cette documentation, nous allons décrire comment envoyer des messages automatiques à l'aide de Twilio et Firebase Cloud Functions. Nous utiliserons Firebase Realtime Database pour stocker les contacts et vérifier les anniversaires. Twilio sera utilisé pour envoyer des SMS. Cette documentation est destinée à expliquer de manière progressive comment configurer et mettre en œuvre cette solution.

# 2. Configuration initiale avec création du compte Twilio et installation de Firebase CLI
## 1. Création d'un compte Twilio

Pour commencer, il faut créer un compte Twilio et récupérer les informations nécessaires pour l'envoi des SMS. Voici les étapes pour créer un compte Twilio 
1. Allez sur https://www.twilio.com/ et inscrivez-vous pour un compte gratuit.
2. Une fois connecté, générez un numéro de téléphone Twilio et le récupérez. Récupérez également l'Account SID et Auth Token depuis le tableau de bord.


## 2. Installation de Firebase CLI

Pour installer Firebase CLI sur votre ordinateur, écrivez la commande suivante : 
```npm
npm install -g firebase-tools
```
Puis se connecter avec la commande : 
```npm
firebase login
```

Firebase CLI (Command Line Interface) est un ensemble d'outils de ligne de commande qui permettent aux développeurs de travailler avec les services Firebase depuis leur terminal. Firebase CLI est installé à l'aide de firebase-tools, qui est le nom de l'outil en ligne de commande permettant d'installer et de gérer Firebase CLI.

Firebase CLI est utilisé pour diverses tâches, telles que la configuration de votre projet Firebase, le déploiement d'applications Firebase, la gestion des autorisations et des rôles des utilisateurs, la gestion des bases de données Firebase, la gestion des fonctions Firebase, etc.

Firebase CLI est également utilisé pour se connecter à Firebase en utilisant Firebase Login. Firebase Login permet aux développeurs de s'authentifier et de s'identifier sur Firebase en utilisant leur compte Google. Une fois connecté, les développeurs peuvent accéder à leurs projets Firebase et effectuer différentes tâches de développement en utilisant les outils Firebase CLI.

# 3. Intégration de Twilio et Firebase Cloud Functions
## 1. Initialisation de Firebase Functions

Dans votre terminal, naviguez jusqu'au répertoire de votre projet et exécutez la commande suivante pour initialiser Firebase Functions :
```npm
firebase init
```
Sélectionnez "Functions" lorsqu'il vous est demandé de choisir les fonctionnalités Firebase à configurer. Suivez les instructions pour sélectionner votre projet Firebase existant et configurer les fonctions. On peut choisir ensuite Typescript ou Javascript également. Il faut également le lier au bon projet si nous avons plusieurs projets Firebase. En l'occurence, il a fallu le lié au projet rappelsAnniversaires. 

En exécutant cette commande, Firebase vous guide à travers un processus d'initialisation étape par étape pour configurer votre projet Firebase. Vous pouvez choisir le projet Firebase existant que vous souhaitez utiliser ou en créer un nouveau. Vous pouvez également choisir les services Firebase que vous souhaitez utiliser dans votre projet, tels que Firebase Cloud Functions, Firebase Hosting, Firebase Realtime Database, Firebase Authentication, etc.

Firebase init vous permet également de configurer les fichiers de configuration Firebase dans votre projet, tels que firebase.json et .firebaserc. Ces fichiers sont utilisés pour configurer les paramètres de votre projet, comme les informations d'identification, les règles de sécurité, les paramètres régionaux, les URL de déploiement, etc.

En bref, firebase init est une étape importante lors de la configuration de votre projet Firebase pour utiliser les services Firebase et les outils Firebase CLI pour le développement et le déploiement de votre application.

## 2. Installation de Twilio et firebase-admin

Dans le dossier functions créé précédemment par la commande firebase init, installez les packages Twilio et firebase-admin en exécutant les commandes suivantes :
```npm
npm install twilio
npm install firebase-admin
```

Firebase Admin est une bibliothèque pour les développeurs qui utilisent Firebase, qui permet d'accéder aux fonctionnalités de l'API Firebase à partir d'un serveur sécurisé de votre choix. Avec Firebase Admin, vous pouvez :

Gérer des utilisateurs et des authentifications
Accéder aux fonctionnalités de Cloud Firestore, Cloud Storage, Cloud Functions et Realtime Database
Gérer des projets Firebase, les configurations de déploiement et les autorisations d'accès
Firebase Admin est généralement utilisé pour des tâches de backend, telles que l'automatisation de tâches, la gestion des utilisateurs et la synchronisation de données.

# 4. Création de la fonction d'envoi de SMS

Dans le fichier index.js, ou index.ts du répertoire functions crée précedemment, il faut y inscrire le code permettant la création de la Firebase Cloud function.

## 1. Récupération des contacts de la RealTime Database

Pour récupérer les contacts stockés dans Firebase Realtime Database, nous utiliserons le package `firebase-admin`. 
```javascript
const admin = require('firebase-admin');
admin.initializeApp();
```
Puis, nous récupérons les données de Firebase RealTime Database : 
```javascript
 const contactsSnapshot = await admin
      .database()
      .ref('contacts')
      .once('value');
    const contacts = contactsSnapshot.val();

    const birthdays = [];

    for (const id in contacts) {
      const contact = contacts[id];
      if (formatDate(new Date(contact.dateOfBirth)) === today) {
        birthdays.push({
          ...contact,
          age: calculateAge(contact.dateOfBirth),
        });
      }
    }
```
Après avoir récupéré les contacts, nous pouvons accéder à leur propriété (dateOfBirth, lastName etc par exemple.)


## 2. Utilisation et configuration de Twilio

Il faut d'abord importer Twilio après l'avoir installé (voir étape précedente.)
```javascript
const functions = require('firebase-functions');
const twilio = require('twilio');
```
Puis, nous devons configurer Twilio. Pour éviter de fournir des informations sensibles de notre code, il vaut mieux configurer ses tokens, numéros de téléphones et son accound SID avec la commande : 
```npm
firebase functions:config:set twilio.account_sid="votre_sid" twilio.auth_token="votre_token" twilio.phone_number="votre_numero_twilio" my.phone_number="votre_numero_de_telephone"
```

Puis dans le fichier index.js, écrire : 
```javascript
const accountSid = functions.config().twilio.account_sid;
const authToken = functions.config().twilio.auth_token;
const twilioPhoneNumber = functions.config().twilio.phone_number;
const yourPhoneNumber = functions.config().my.phone_number;

const client = new twilio(accountSid, authToken);
```

## 3. Ecriture de la logique de vérification des anniversaires et du message

On écrit d'abord nos fonctions utilitaires dans le fichier index.js : 
```javascript 
function formatDate(date) {
  return (
    ('0' + date.getDate()).slice(-2) +
    '-' +
    ('0' + (date.getMonth() + 1)).slice(-2)
  );
}

function calculateAge(dateOfBirth) {
  const dob = new Date(dateOfBirth);
  const today = new Date();
  let age = today.getFullYear() - dob.getFullYear();
  const m = today.getMonth() - dob.getMonth();
  if (m < 0 || (m === 0 && today.getDate() < dob.getDate())) {
    age--;
  }
  return age;
}
```

Puis on écrit la fonction qui sera crée dans Firebase Cloud Functions sous le même nom :
```javascript
exports.sendSMSForBirthdays = functions.pubsub
  .schedule('45 8 * * *')
  .timeZone('Europe/Paris')
  .onRun(async () => {
    const today = formatDate(new Date());
    const contactsSnapshot = await admin
      .database()
      .ref('contacts')
      .once('value');
    const contacts = contactsSnapshot.val();

    const birthdays = [];

    for (const id in contacts) {
      const contact = contacts[id];
      if (formatDate(new Date(contact.dateOfBirth)) === today) {
        birthdays.push({
          ...contact,
          age: calculateAge(contact.dateOfBirth),
        });
      }
    }

    let message;

    if (birthdays.length === 1) {
      const contact = birthdays[0];
      message = `${contact.lastName} ${contact.firstName} a ${contact.age} ans aujourd'hui. Souhaitez-lui son anniversaire. :)`;
    } else if (birthdays.length > 1) {
      message = "\nPlusieurs de vos amis ont leur anniversaire aujourd'hui. :)";
      message += birthdays
        .map(
          (contact) =>
            `${contact.lastName} ${contact.firstName} a ${contact.age} ans aujourd'hui.`,
        )
        .join(' ');
    }

    if (message) {
      await client.messages.create({
        body: message,
        from: twilioPhoneNumber,
        to: yourPhoneNumber,
      });
    }
  });
```

Ainsi, on définit une fonction sendSMSForBirthdays qui s'exécutera tous les jours à 8h45 du matin pour le créneau horaire de Paris. Le corps de la fonction est dans le .onRun.
S'il y'a un de nos contacts au moins qui a son anniversaire, la variable message existe et dans ce cas, nous créeons et envoyons le message : 
```javascript
    if (message) {
      await client.messages.create({
        body: message,
        from: twilioPhoneNumber,
        to: yourPhoneNumber,
      });
    }
```
Le message contiendra la variable message et s'enverra sur notre numéro de téléphone définit précédemment, à partir de notre numéro fournit par Twilio.


# 5. Déploiement de la fonction Cloud

Pour déployer la fonction Cloud, il suffit d'aller dans le répertoire de notre projet puis d'exécuter la commande suivante : 
```npm
firebase deploy --only functions
```

Après quelques instants, la fonction est crée. Nous pouvons la retrouver en nous connectant sur Firebase, puis sur le menu de gauche, en cliquant sur "Functions".
On pourra également voir les différents messages envoyées et les logs sur la console google de firebase mais également sur le tableau de bord de Twilio.

![image](https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/f9c4880a-fa84-43c5-bad7-fb82ee6664a2)
<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/13813824-29cb-4bfb-9c9d-1137056a9109" width="216" height="384">
# 6. Modification de la fonction Cloud

Pour modifier une fonction Cloud, nous pouvons simplement modifier le fichier index.js du dossier functions, puis de réexécuter la commande :
```npm 
firebase deploy --only functions
```

Cependant, si nous avons configuré firebase init avec typescript, alors il faut modifier le code du fichier index.ts, puis d'éxecuter la commande : 
```npm
tsc 
```
Cette commande générera un nouveau fichier index.js du dossier functions/lib. 
En effet, c'est à partir de ce fichier index.Js du répertoire lib qu'est crée la fonction Cloud, et non pas directement à partir du fichier index.ts.


Il suffit ensuite de réexecuter la commande : 
```npm 
firebase deploy --only functions
```

# 7. Conclusion

Nous avons montré comment envoyer des messages automatiques avec Twilio et Firebase Cloud Functions en vérifiant les anniversaires des contacts stockés dans Firebase Realtime Database. Les étapes présentées dans cette documentation permettent de mettre en place une solution complète pour envoyer des SMS automatiques en fonction des anniversaires de vos contacts.

**Retournez au [sommaire](Home)**