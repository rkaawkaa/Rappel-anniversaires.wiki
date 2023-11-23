Cette documentation explique comment mettre en place une barre de navigation inférieure (bottom navigation bar) en utilisant React Native et React Navigation. Elle explique également comment gérer la navigation d'une page à une autre et la navigation à l'intérieur d'un stack de navigation.<br>

## Sommaire

1. Installation des dépendances
2. Création de la bottom navigation bar
3. Création du stack de navigation
4. Intégration dans l'application


## 1. Installation des dépendances

Pour mettre en place la barre de navigation et le stack, il faut installer les paquets suivants :
- @react-navigation/native   (fournit la structure de base de la navigation) 
- @react-navigation/bottom-tabs  (fournit la barre de navigation inférieure) 
- @react-navigation/stack  (permet de construire des stacks.)

On peut installer ces dépendances en utilisant la commande : 
```npm
npm install @react-navigation/native @react-navigation/bottom-tabs @react-navigation/stack
```
## 2. Création de la bottom navigation bar et navigation vers les écrans.

Pour créer une barre de navigation inférieure, nous allons utiliser la fonction createBottomTabNavigator fournie par @react-navigation/bottom-tabs. Nous allons également utiliser les options tabBarIcon et tabBarLabel pour personnaliser l'apparence des icônes et des étiquettes sur les onglets.
<br>
Voici un exemple de code pour créer une barre de navigation inférieure:
```javascript
import React from 'react';
import { Image, Text } from 'react-native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import HomeScreen from '../screens/HomeScreen';
import SettingsScreen from '../screens/SettingsScreen';

const Tab = createBottomTabNavigator();

const BottomNavigationBar = () => {
  return (
    <Tab.Navigator
      initialRouteName='Home'
      screenOptions={({ route }) => ({
        tabBarIcon: () => {
          let iconSource;

          if (route.name === 'Home') {
            iconSource = require('../../assets/home.png');
          } else if (route.name === 'Settings') {
            iconSource = require('../../assets/settings.png');
          }

          return (
            <Image source={iconSource} style={{ width: 25, height: 25 }} />
          );
        },
        tabBarLabel: ({ focused, color }) => {
          const labelText = route.name;
          return (
            <Text
              style={{
                color,
                fontWeight: focused ? 'bold' : 'normal',
                fontSize: 11,
                marginBottom: 4,
              }}
            >
              {labelText}
            </Text>
          );
        },
      })}
      tabBarOptions={{
        activeTintColor: 'black',
        inactiveTintColor: '#FEFEFE',
        labelStyle: { marginBottom: 4, marginTop: -5 },
        style: { backgroundColor: 'blue', height: 60 },
      }}
    >
      <Tab.Screen name='Home' component={HomeScreen} />
      <Tab.Screen name='Settings' component={SettingsScreen} />
    </Tab.Navigator>
  );
};

export default BottomNavigationBar;
```
<br><br>
Dans ce code, on importe les écrans qui ne sont pas des stacks de navigation et dont on pourra naviguer en cliquant sur les tabs de la bottom navigation bar, ainsi que createBottomTabNavigator de la bibliothèque @react-navigation/bottom-tabs pour créer la barre de navigation inférieure.
<br>
On encapsule ensuite notre composant du <Tab.Navigator>. 
Nous pouvons ensuite définir une route par défaut (celle au lancement de l'application par exemple.) en mentionnant le nom de l'écran voulu. <br>


Dans le cas de la barre de navigation inférieure, les options d'écran (permettant de personnaliser l'apparence et le comportement des écrans de l'application.) sont définies dans la fonction screenOptions de <Tab.Navigator>. Les options définies ici s'appliquent à tous les écrans dans la barre de navigation inférieure.

Dans cet exemple de code, screenOptions prend une fonction qui prend un objet route en tant qu'argument. Cet objet route contient des informations sur la route de navigation actuelle, comme son nom et ses paramètres.

Dans cette fonction, les options pour tabBarIcon et tabBarLabel sont définies. tabBarIcon prend une fonction qui renvoie un élément React, qui peut être une image, une icône ou un composant personnalisé, pour afficher l'icône de l'onglet.

tabBarLabel prend également une fonction qui renvoie un élément React, qui peut être du texte ou un composant personnalisé, pour afficher l'étiquette de l'onglet.

En utilisant focused et color dans tabBarLabel, on peut changer la couleur et le style de l'étiquette en fonction de l'état de l'onglet actif.

tabBarOptions est utilisé pour définir les options globales de la barre de navigation inférieure, comme les couleurs, les styles, la hauteur, etc.

En utilisant les options d'écran, il est possible de personnaliser chaque écran de l'application et d'offrir une expérience utilisateur unique et cohérente.

Finalement : 
```javascript
      <Tab.Screen name='Home' component={HomeScreen} />
      <Tab.Screen name='Settings' component={SettingsScreen} />
```
La première ligne <Tab.Screen name='Home' component={HomeScreen} /> définit un onglet nommé "Home" qui utilise le composant HomeScreen pour afficher son contenu.

La deuxième ligne <Tab.Screen name='Settings' component={SettingsScreen} /> définit un onglet nommé "Settings" qui utilise le composant SettingsScreen pour afficher son contenu.

Ainsi, lorsque l'utilisateur sélectionne l'un des onglets, le composant associé est affiché. 

## 3. Création du stack de navigation 

Une Stack de navigation est une pile de vues qui permet à l'utilisateur de naviguer de manière linéaire d'une vue à l'autre. Chaque vue empilée sur la pile représente une page dans l'interface utilisateur de l'application. La Stack Navigation permet de gérer l'historique de navigation et fournit une interface pour aller en arrière et en avant entre les différentes vues.

React Navigation fournit une fonction createStackNavigator qui permet de créer un stack de navigation. Dans un stack de navigation, chaque écran est représenté par un objet de route.

Voici un exemple de code pour créer un stack de navigation:
```javascript
import React from 'react';
import { createStackNavigator } from '@react-navigation/stack';
import ContactScreen from '../screens/ContactScreen';
import ContactForm from '../screens/ContactForm';
import { Contact } from '../models/contact';

export type ContactStackParamList = {
  Contact: undefined;
  ContactForm: { contact?: Contact } | undefined;
};

const Stack = createStackNavigator<ContactStackParamList>();

const ContactStack = () => {
  return (
    <Stack.Navigator
      screenOptions={{
        headerShown: false,
      }}
    >
      <Stack.Screen name='Contact' component={ContactScreen} />
      <Stack.Screen name='ContactForm' component={ContactForm} />
    </Stack.Navigator>
  );
};

export default ContactStack;

```
Le code définit une Stack de navigation nommée "ContactStack" qui comprend deux écrans : "ContactScreen" et "ContactForm". Le Stack.Navigator est le composant principal qui gère la navigation entre les différentes vues. Les écrans sont définis à l'intérieur de ce composant, chacun étant identifié par un nom unique.

Le composant "ContactForm" permet de modifier ou d'ajouter un contact et peut être appelé depuis l'écran "ContactScreen" en appuyant sur l'icone edit d'une carte contact ou sur le bouton + de l'écran de contact. La fonction handleEditContact permet de gérer le clic sur le bouton "Editer" en utilisant la méthode navigation.navigate pour passer du Screen "Contact" à l'écran "ContactForm" tout en passant les données du contact à modifier:
```javascript
  const handleEditContact = () => {
    navigation.navigate('ContactForm', { contact });
  };
```

Le composant ContactStack utilise createStackNavigator de @react-navigation/stack pour créer un stack de navigation pour la gestion de la navigation entre les écrans "Contact" et "CreateContact". Le composant <Stack.Navigator> est utilisé pour envelopper les écrans.

initialRouteName est utilisé pour spécifier le nom de la route pour l'écran initial.

Les options pour personnaliser l'apparence et le comportement du stack de navigation sont définies dans screenOptions. Dans cet exemple, headerShown est défini sur false pour masquer l'en-tête de la barre de navigation.

Enfin, les deux écrans "Contact" et "CreateContact" sont ajoutés au stack de navigation en utilisant <Stack.Screen>. name spécifie le nom de la route pour l'écran et component spécifie le composant à afficher pour l'écran.

Voici le code du ContactForm.tsx:
```javascript
type ContactFormRouteProp = RouteProp<ContactStackParamList, 'ContactForm'>;

const ContactForm: React.FC = () => {
  const navigation = useNavigation<any>();
  const route = useRoute<ContactFormRouteProp>();
  const contact = route.params?.contact;
```


Le composant "ContactForm" permet de modifier ou d'ajouter un contact et peut être appelé depuis l'écran "ContactScreen" en appuyant sur un bouton "Editer" ou "Ajouter un contact". La fonction handleEditContact permet de gérer le clic sur le bouton "Editer" en utilisant la méthode navigation.navigate pour passer du Screen "Contact" à l'écran "ContactForm" tout en passant les données du contact à modifier.

Dans le composant ContactForm, les hooks useNavigation et useRoute sont utilisés pour récupérer la navigation et les paramètres de la route, respectivement. La constante "contact" est initialisée à partir des paramètres de la route, si elle est présente. Si le contact existe déjà, le formulaire est pré-rempli avec ses informations.


En résumé, ce code permet de créer un stack de navigation pour la gestion de la navigation entre les écrans "Contact" et "CreateContact" dans une application mobile avec React Native et React Navigation. Le type ContactStackParamList spécifie les noms et les types de paramètres pour les routes du stack de navigation, tandis que createStackNavigator crée le stack de navigation et <Stack.Navigator> enveloppe les écrans.

## 4. Intégration dans l'application : 

Maintenant que nous avons créé la barre de navigation inférieure et le stack de navigation, nous pouvons les intégrer dans notre application.

```javascript
// App.tsx
import * as React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import BottomNavigationBar from './src/components/BottomNavigationBar';
import Toast from 'react-native-toast-message';

function App() {
  return (
    <>
      <NavigationContainer>
        <BottomNavigationBar />
      </NavigationContainer>
      <Toast />
    </>
  );
}

export default App;
```

Ce code définit le composant principal de l'application, App, qui contient la barre de navigation inférieure et le stack de navigation pour gérer la navigation entre les écrans "Contact" et "CreateContact".

Le composant <NavigationContainer> est utilisé pour envelopper l'application et fournir un contexte de navigation à l'ensemble de l'application.

Le composant BottomNavigationBar est ajouté à <NavigationContainer> pour afficher la barre de navigation inférieure.

Le composant ContactStack est également ajouté à <NavigationContainer> pour gérer la navigation entre les écrans "Contact" et "CreateContact". Ce composant a été défini précédemment dans le fichier ContactStack.tsx.

Le composant Toast est ajouté à <NavigationContainer> pour afficher des messages d'alerte à l'utilisateur. Ce composant utilise la bibliothèque react-native-toast-message.

En résumé, ce code définit le composant principal de l'application, qui enveloppe la barre de navigation inférieure, le stack de navigation pour gérer la navigation entre les écrans "Contact" et "CreateContact", et le composant pour afficher des messages d'alerte à l'utilisateur.


