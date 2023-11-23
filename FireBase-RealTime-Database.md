# SOMMAIRE

1. Configurer Firebase et RealTime Database
2. Ajouter, modifier et supprimer des données de la RealTime Database
3. Synchronisation des données de la database avec les données d'asyncStorage  
4. Conclusion

# 1. Configurer Firebase et RealTime Database

1. Lorsque nous voulons utiliser Firebase avec expo, il faut créer un nouveau projet ou séléctionner un projet existant sur FireBase
2. Ajouter une application de type Web 
3. Créer une base de données ( on peut la mettre en mode test pour développer plus rapidement ) RealTime Database associé à ce projet
4. Puis dans notre projet, ajouter Firebase avec la commande :
```npm 
npm install firebase
```
5. Puis copier/coller le code que l'on a dans les paramètres du projet Firebase dans un fichier FirebaseConfig.tsx:
```javascript
import { initializeApp } from 'firebase/app';

// Optionally import the services that you want to use
// import {...} from "firebase/auth";
// import {...} from "firebase/database";
// import {...} from "firebase/firestore";
// import {...} from "firebase/functions";
// import {...} from "firebase/storage";

// Initialize Firebase
const firebaseConfig = {
  apiKey: 'api-key',
  authDomain: 'project-id.firebaseapp.com',
  databaseURL: 'https://project-id.firebaseio.com',
  projectId: 'project-id',
  storageBucket: 'project-id.appspot.com',
  messagingSenderId: 'sender-id',
  appId: 'app-id',
  measurementId: 'G-measurement-id',
};

//Initialisation de l'application
const app = initializeApp(firebaseConfig);

```

6. On doit ajouter l'import de getDatabase de Firebase Database et initialiser la database :
```javascript
import { getDatabase } from "firebase/database";
// Initialize Database
const db = getDatabase(app);
```

7. Configurer Metro pour que cela fonctionne avec Firebase :
Installer metro.config.js avec la commande : 
```javascript
npx expo customize metro.config.js
```

Puis copier/coller ce code dans le fichier metro.config.js :
```javascript
const { getDefaultConfig } = require('@expo/metro-config');

const defaultConfig = getDefaultConfig(__dirname);
defaultConfig.resolver.assetExts.push('cjs');

module.exports = defaultConfig;
```

8. Sécurisation du code de configuration de la database Firebase : 
Il faut d'abord installer ces 2 plugins :
```npm
expo install expo-constants
npm install @expo/config-plugins
```

Puis créer à la racine du projet un fichier .env avec ce code (et les vrais valeurs) :
```
FIREBASE_API_KEY=YOUR_API_KEY
FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
FIREBASE_STORAGE_BUCKET=YOUR_STORAGE_BUCKET
FIREBASE_MESSAGING_SENDER_ID=YOUR_MESSAGING_SENDER_ID
FIREBASE_APP_ID=YOUR_APP_ID
FIREBASE_MEASUREMENT_ID=YOUR_MEASUREMENT_ID
``` 

Puis ajouter ce fichier .env au .gitignore.

Il faut également installer le module doteven en faisant la commande : 
```npm
npm install doteven
```

Puis créer un fichier app.config.js avec ce code : 
```javascript
import 'dotenv/config';
import { ConfigContext } from '@expo/config-plugins';

export default ({ config }) => {
  const extra = {
    firebase: {
      apiKey: process.env.FIREBASE_API_KEY,
      authDomain: process.env.FIREBASE_AUTH_DOMAIN,
      projectId: process.env.FIREBASE_PROJECT_ID,
      storageBucket: process.env.FIREBASE_STORAGE_BUCKET,
      messagingSenderId: process.env.FIREBASE_MESSAGING_SENDER_ID,
      appId: process.env.FIREBASE_APP_ID,
      measurementId: process.env.FIREBASE_MEASUREMENT_ID,
    },
  };

  return {
    ...config,
    extra,
  };
};
```

Finalement, modifier le code du firebaseConfig.tsx avec ce code : 
```javascript
import { initializeApp } from 'firebase/app';
import { getAnalytics } from 'firebase/analytics';
import { getDatabase } from 'firebase/database';
import Constants from 'expo-constants';

const firebaseConfig = Constants.manifest?.extra?.firebase;

const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
const db = getDatabase(app);
```



# 2. Ajouter, modifier et supprimer des données de la RealTime Database

Nous pouvons dans un fichier écrire toutes les fonctions permettant l'ajout, la modification, la suppression et le read des données database. Pour cela, il faut importer la database et les fonctions de FireBase : 
```javascript
import { ref, set, update, remove, get } from 'firebase/database';
import { db } from './firebaseConfig';
```
Puis les fonctions d'ajout, de modifications et de suppressions sont presque les mêmes : 
```javascript
Delete :
    const contactRef = ref(db, `contacts/${contactId}`);
    await remove(contactRef);

Add : 
    const newContactRef = ref(db, `contacts/${contact.id}`);
    await set(newContactRef, contact);
Modify : 
    const contactRef = ref(db, `contacts/${contact.id}`);
    await update(contactRef, contact);
```

On crée d'abord une référence vers un emplacement précis dans la base de données Firebase sous le chemin contacts/{contact.id}. Le db est l'instance de ma base de données, et contact.id est l'identifiant unique du contact que je souhaite manipuler. La fonction ref() est importée de la bibliothèque firebase/database, et elle permet de créer une référence à un emplacement spécifique dans la base de données.<br><br>

Puis j'utilise les fonctions importées de firebase comme update, remove et set en passant en première argument l'emplacement précis où doit être effectuée la manipulation de la données, et en second argument les nouvelles données. (sauf dans le cas  d'une suppression bien sur.)

# 3. Synchronisation des données de la database avec les données d'asyncStorage  

Désormais, lorsque j'ajoute, modifie, ou supprime un contact, j'effectue l'opération sur Asyncstorage puis sur Firebase également en utilisant les fonctions du fichier firebaseActions.
```javascript
 contacts.push(contact);
      await AsyncStorage.setItem('contacts', JSON.stringify(contacts));
      const isFirebaseSuccess = await addContactToFirebase(contact);

   await AsyncStorage.setItem('contacts', JSON.stringify(contacts));
   const isFirebaseSuccess = await updateContactInFirebase(updatedContact);
```

Egalement, à l'ouverture de l'application, je synchronise les données entre AsyncStorage et Firebase. Pour effectuer une fonction une seule fois à l'ouverture de l'application, je peux utiliser le hook useEffect sans dépendances dans le composant App.
```javascript
function App() {
  useEffect(() => {
    const fetchContacts = async () => {
      try {
        const storedContacts = await AsyncStorage.getItem('contacts');

        if (storedContacts && JSON.parse(storedContacts).length > 0) {
          const firebaseContacts = await getContacts();

          if (Object.keys(firebaseContacts).length === 0) {
            await setAllContacts(JSON.parse(storedContacts));
          } else {
            await AsyncStorage.removeItem('contacts');
            const contactsArray = Object.values(firebaseContacts);
            await AsyncStorage.setItem(
              'contacts',
              JSON.stringify(contactsArray),
            );
          }
        } else {
          const firebaseContacts = await getContacts();
          const contactsArray = Object.values(firebaseContacts);
          await AsyncStorage.setItem('contacts', JSON.stringify(contactsArray));
        }
      } catch (error) {
        console.error('Error while fetching contacts:', error);
      }
    };

    fetchContacts();
  }, []);
```

Dans cette fonction, si des données sont présentes dans AsyncStorage et pas dans Firebase, je peuple la BDD Firebase à partir d'AsyncStorage et si c'est le cas inverse, je peuple les données de AsyncStorage à partir des données de Firebase. S'il y'a des données dans FireBase et dans AsyncStorage, j'utilise celle d'AsyncStorage pour repeupler celle de Firebase et synchroniser mes deux sources de données.

# 4. Conclusion

Il est assez simple et rapide d'utiliser RealTime Database de Firebase. Après une bonne configuration, les fonctions permettant de manipuler la base de données sont efficaces et simples à implémenter. Il convient de bien réfléchir en amont aux critères d'acceptations et à la synchronisation des données locales avec celles de Firebase ainsi qu'à l'architecture de code que nous allons mettre en place pour optimiser la fluidité de notre application en limitant les requètes. Il faut également utiliser l'asynchronicité de Javascript lorsque nous effectuons des requètes vers Firebase pour ne pas bloquer le code.

Il faut finalement faire très attention à ne pas divulguer publiquement dans son code les clés de sa base de données Firebase. Ainsi, il convient de mettre ces clés là dans un fichier .env qui n'est pas poussé vers le depot distant.

**Vous pouvez revenir au [sommaire.](Home)**