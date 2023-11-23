# SOMMAIRE

1. AsyncStorage : Définition, utilité, avantages et inconvénients
2. Comment utiliser AsyncStorage dans un projet React Native
3. Comment ajouter des données avec AsyncStorage
4. Comment modifier des données avec AsyncStorage
5. Comment supprimer des données avec AsncStorage
6. Comment afficher des données avec AsyncStorage
7. Conclusion

# 1. AsyncStorage : Définition, utilité, avantages et inconvénients

AsyncStorage est un système de stockage de données clé-valeur asynchrone, persistant et global disponible dans React Native. Il est très utile pour stocker des données de manière persistante sur l'appareil de l'utilisateur, comme les préférences utilisateur, les informations de connexion, les données de configuration ou les données d'application. C'est une API très simple à utiliser. 

Ses principaux avantages sont :

- Il est simple à utiliser et facile à intégrer dans les projets React Native.
- Il est asynchrone, ce qui signifie qu'il ne bloque pas la fluidité de notre application.
- Il est compatible ensuite avec les applications iOS et Android.
- Il offre une capacité de stockage suffisamment importante pour stocker des données importantes.

Ses principaux inconvénients sont :

- Il ne convient pas aux données volumineuses ou complexes, qui doivent être stockées dans une base de données.
- Les données stockées peuvent être facilement accessibles et modifiables par l'utilisateur, il est donc important de ne pas stocker de données sensibles ou critiques.

Dans notre application, AsyncStorage est utilisé pour stocker les contacts créés ou mis à jour par l'utilisateur. Les contacts sont stockés sous forme d'objets JavaScript dans un tableau, qui est ensuite stocké dans AsyncStorage sous forme de chaîne JSON. Lorsqu'un contact est créé ou mis à jour, la fonction storeContact est appelée pour ajouter le contact au tableau de contacts stocké dans AsyncStorage. La fonction updateContact est également utilisée pour modifier les contacts existants dans le tableau.

# 2. Comment utiliser AsyncStorage dans un projet React Native

Pour utiliser AsyncStorage dans un project React Native, il suffit de l'importer dans les fichiers où nous en avons besoin : 
```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';
```

Une fois AsyncStorage importé, on peut ensuite utiliser ses méthodes pour stocker, modifier, supprimer ou afficher des données stockées.

# 3. Comment ajouter des données avec AsyncStorage

Pour ajouter des données à AsyncStorage, on peut utiliser la méthode setItem. Dans mon code, la fonction storeContact du ContactForm utilise cette méthode pour ajouter un nouveau contact à la liste de contacts stockés, voici une version simplifiée : 
```javascript
const storeContact = async (contact: Contact) => {
  try {
    let contacts: any[] = [];
    contacts.push(contact);
    await AsyncStorage.setItem('contacts', JSON.stringify(contacts));
  } catch (error) {
    console.error('Error while storing contact:', error);
  }
};
```
Dans cette fonction, on envoie un contact en paramètre. Puis on enregistre ce contact dans le tableau contacts. Ensuite, on stocke le nouveau contact dans AsyncStorage.  <br><br>
La méthode setItem() de AsyncStorage permet de stocker des données sous forme de clé-valeur. Dans ce cas précis, la clé est 'contacts' et la valeur est JSON.stringify(contacts).
<br><br>
JSON.stringify(contacts) permet de transformer l'objet contacts en une chaîne de caractères JSON, qui peut être stockée dans AsyncStorage. En effet, AsyncStorage ne stocke que des chaînes de caractères, et non des objets JavaScript directement. Ainsi, pour stocker un objet dans AsyncStorage, il faut d'abord le convertir en chaîne de caractères à l'aide de JSON.stringify(). Lors de la lecture de données à partir d'AsyncStorage, il est également courant d'utiliser la méthode JSON.parse() pour convertir la chaîne JSON stockée en un objet JavaScript.
<br><br>
Le mot clé await est utilisé pour attendre que la méthode setItem() se termine avant de continuer l'exécution du code.
<br><br>
Ainsi, cette ligne permet de stocker la liste des contacts dans AsyncStorage, et cette liste peut être récupérée ultérieurement en utilisant la clé 'contacts'.
<br><br>
On a englobé toute la logique d'ajout de données dans un try/catch. Ainsi, s'il y'a une erreur au moment de l'enregistrement de la données, l'application ne crache pas. 
<br><br>
Finalement, si vous n'avez jamais créé de données pour une clé donnée, vous pouvez simplement utiliser la fonction setItem pour ajouter des données à cette nouvelle clé. La fonction setItem crée la clé si elle n'existe pas et met à jour les données si elle existe déjà.


# 4. Comment modifier des données avec AsyncStorage

Pour modifier une donnée stockée dans AsyncStorage, il suffit de récupérer la donnée, la modifier, puis la ré-enregistrer avec la même clé en utilisant la fonction setItem().

Voici un exemple issu de mon code : 
```javascript
const updateContact = async (updatedContact: Contact) => {
  try {
    const storedContacts = await AsyncStorage.getItem('contacts');
    let contacts: Contact[] = [];
    if (storedContacts) {
      contacts = JSON.parse(storedContacts);
    }

    const contactIndex = contacts.findIndex(
      (contact) => contact.id === updatedContact.id,
    );

    if (contactIndex !== -1) {
      contacts[contactIndex] = updatedContact;
      await AsyncStorage.setItem('contacts', JSON.stringify(contacts));
    } else {
      console.error('Error: Contact not found');
    }
  } catch (error) {
    console.error('Error while updating contact:', error);
  }
};
```

Dans ce code, la fonction updateContact() récupère les contacts stockés dans AsyncStorage en utilisant getItem(). Ensuite, elle recherche l'index du contact à mettre à jour dans le tableau contacts à l'aide de la méthode findIndex(). Si le contact est trouvé, il est modifié et le tableau est enregistré à nouveau dans AsyncStorage avec setItem().



# 5. Comment supprimer des données avec AsYncStorage

Pour supprimer une donnée stockée dans AsyncStorage, on peut soit récupérer les données de AsyncStorage, les modifier en supprimant un ou plusieurs élements puis réinjecter nos nouvelles données dans AsyncStorage à la même clé comme ce code ci-dessous : 

Voici un exemple issu de votre code pour supprimer un contact existant :
```javascript
const handleDelete = async () => {
  try {
    const storedContacts = await AsyncStorage.getItem('contacts');
    let contacts: Contact[] = [];
    if (storedContacts) {
      contacts = JSON.parse(storedContacts);
    }

    const updatedContacts = contacts.filter(
      (contact) => contact.id !== selectedContact.id,
    );
    await AsyncStorage.setItem('contacts', JSON.stringify(updatedContacts));
    setSelectedContact(null);
  } catch (error) {
    console.error('Error while deleting contact:', error);
  }
};
```

Dans ce code, la fonction handleDelete() récupère les contacts stockés dans AsyncStorage en utilisant getItem(). Ensuite, elle supprime le contact sélectionné en filtrant le tableau contacts à l'aide de la méthode filter(). Le nouveau tableau sans le contact sélectionné est ensuite enregistré à nouveau dans AsyncStorage avec setItem().
<br><br>
Sinon, pour supprimer toutes les données associées à une clé dans AsyncStorage, on peut utiliser la méthode removeItem en passant la clé en question en paramètre. Par exemple, pour supprimer toutes les données associées à la clé 'contacts', on peut faire:
```javascript
AsyncStorage.removeItem('contacts');
```
Cela supprimera toutes les données stockées sous la clé 'contacts'. Il est important de noter que cette opération est irréversible et toutes les données associées à la clé seront définitivement supprimées.

# 6. Comment afficher des données avec AsyncStorage

Pour afficher les données stockées dans AsyncStorage avec ce code, nous utilisons la fonction AsyncStorage.getItem() pour récupérer les données stockées sous la clé "contacts". Ensuite, nous vérifions si les données ont été trouvées, puis nous les analysons en utilisant la méthode JSON.parse() pour convertir la chaîne JSON stockée en tableau d'objets Contact. Enfin, nous utilisons setContacts pour mettre à jour l'état de notre composant React avec les contacts récupérés.
Une fois que nous avons un tableau d'objets Contact, nous pouvons les afficher. Dans mon cas, j'ai utilisé des cards et une flatlist pour les afficher.
```javascript
const fetchContacts = async () => {
  try {
    const storedContacts = await AsyncStorage.getItem('contacts');

    if (storedContacts) {
      const parsedContacts: Contact[] = JSON.parse(storedContacts);
      parsedContacts.sort((a, b) => a.lastName.localeCompare(b.lastName));
      setContacts(parsedContacts);
    } else {
      setContacts([]);
    }
  } catch (error) {
    console.error('Error while fetching contacts:', error);
  }
};

useEffect(() => {
  fetchContacts();
}, []);
```

# 7. Conclusion

En conclusion, AsyncStorage est un système de stockage de données simple et pratique pour stocker des informations dans une application React Native. Il permet de stocker des données de manière asynchrone et persistante sur le périphérique de l'utilisateur, ce qui permet de les récupérer même si l'application est fermée. Cependant, il faut être conscient que ce système ne convient pas pour stocker de grandes quantités de données complexes. De plus, il ne permet pas de stocker des données sensibles, telles que des mots de passe ou des informations bancaires, car il n'est pas sécurisé. Enfin, il est important de noter que les données stockées avec AsyncStorage sont propres à chaque application et ne peuvent pas être partagées entre différentes applications ou utilisateurs.



**Vous pouvez revenir au [sommaire.](Home)**