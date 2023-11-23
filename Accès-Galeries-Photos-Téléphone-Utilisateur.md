
## Sommaire

1. Prérequis et installation des dépendances
2. Configuration du projet
3. Utilisation de l'imagePicker 
4. Récupération de l'image choisie
5. Affichage et mise en forme
6. Conclusion

# 1. Prérequis et installation des dépendances

1. Prérequis
 - Avoir node et npm installés
 - Avoir expo CLI installé

2. Installation des dépendances

Pour accéder à la galerie photo, nous utiliserons le module expo-image-picker. Pour l'installer, exécutez la commande:
```npm
npm install expo-image-picker
```

Nous utiliserons AsyncStorage pour enregistrer les photos.


# 2. Configuration du projet

Après avoir installé les dépendances, on doit les configurer dans le fichier app.json (ou app.config.js pour les projets non-Expo).

Il faut ajouter la configuration suivante pour expo-image-picker dans la section plugins de votre fichier app.json :
```npm
"plugins": [
  [
    "expo-image-picker",
    {
      "photosPermission": "The app accesses your photos to let you share them with your friends."
    }
  ]
]
```


# 3. Utilisation de l'imagePicker 

Dans le fichier représentant le composant ou l'écran où nous souhaitons utiliser l'imagePicker et ouvrir la galerie du téléphone de l'utilisation, il faut importer :
```javascript
import * as ImagePicker from 'expo-image-picker';
```

Puis, nous allons créer la fonction permettant d'ouvrir la galerie : 
```javascript
  const openImagePicker = async () => {
    let result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ImagePicker.MediaTypeOptions.All,
      allowsEditing: true,
      aspect: [3, 3],
      quality: 1,
    });

    if (!result.canceled) {
      setImageUri(result.assets[0].uri);
      onImageSelected(result.assets[0].uri);
    }
  };
```
Ce code définit la fonction openImagePicker, qui est une fonction asynchrone permettant d'ouvrir la galerie photo du téléphone et de permettre à l'utilisateur de sélectionner une image. Voici une explication détaillée de cette fonction :<br>
let result = await ImagePicker.launchImageLibraryAsync(options): Cette ligne appelle la fonction launchImageLibraryAsync du module expo-image-picker et attend que l'utilisateur sélectionne une image ou annule l'opération. Les options passées à la fonction sont les suivantes :
- mediaTypes: ImagePicker.MediaTypeOptions.Images: Autorise uniquement d'importer des images (et non pas des gifs, des vidéos etc.)
- allowsEditing: true: Autorise l'utilisateur à éditer l'image sélectionnée avant de la confirmer pour pouvoir bien recentrer sur le visage de la personne par exemple.
- aspect: [3, 3]: Définit le ratio d'aspect pour l'éditeur d'image (dans ce cas, un carré).
- quality: 1: Définit la qualité de l'image résultante (entre 0 et 1, où 1 est la meilleure qualité).
- if (!result.canceled): Cette condition vérifie si l'utilisateur n'a pas annulé la sélection de l'image.

Quand l'utilisateur a sélectionné une image, elle est enregistrée dans : **result.assets[0].uri**.



# 4. Récupération de l'image choisie

Dans le composant qui ouvre l'imagePicker, on peut définir un état : 
```javascript
  const [imageUri, setImageUri] = useState<string | undefined>(undefined);
```
que l'on mettra à jour lorsque notre utilisateur ouvrira l'image-picker et selectionnera une image :
```javascript
   setImageUri(result.assets[0].uri);
```
result.assets[0].uri: result est un objet renvoyé par la fonction ImagePicker.launchImageLibraryAsync après que l'utilisateur ait sélectionné une image. <br>L'objet result contient un tableau assets, qui contient des informations sur les fichiers sélectionnés. Étant donné que l'utilisateur ne peut sélectionner qu'une seule image à la fois dans ce cas, nous accédons à la première image du tableau avec result.assets[0]. Chaque objet d'image dans assets contient un certain nombre de propriétés, dont uri, qui est l'identifiant uniforme de la ressource (URI) de l'image sélectionnée. L'URI peut être utilisé pour accéder au fichier image.

Puis, nous passons l'uri choisi au composant parent également via la props onImageSelected.
```javascript
interface ImagePickerProps {
  onImageSelected: (uri: string) => void;
  contactId?: string;
}


onImageSelected(result.assets[0].uri);
```

On peut ensuite l'enregistrer dans AsyncStorage, par exemple comme ceci :
```javascript
        await AsyncStorage.setItem(
          `contactImages/${updatedContact.id}`,
          selectedImageUri ?? '',
        );
```



# 5. Affichage et mise en forme

Pour afficher une image à partir de son URI, on peut faire simplement appel, aux endroits désirés au composant Image de React Native, et en utilisant la propriété "source" qui définit l'image à afficher. <br>
```javascript
 <Image source={{ uri: selectedImageUri }} />
```
Dans ce cas, nous utilisons la propriété uri pour indiquer l'URI de l'image à afficher. selectedImageUri est la variable qui contient l'URI de l'image désirée, et sélectionnée précedemment (dans l'exemple précédent, cela correspond à la variable d'état imageUri). En utilisant { uri: selectedImageUri }, nous indiquons au composant Image de charger et d'afficher l'image à partir de l'URI fournie.<br><br>

Pour mettre en forme notre image et par exemple l'arrondir, nous pouvons simplement lui passer un style comme suit :
```javascript
        <Image source={{ uri: selectedImageUri }} style={styles.profileIcon} />
```
```javascript
  profileIcon: {
    width: 60,
    height: 60,
    marginRight: 10,
    borderRadius: 50,
  },
```


# 6. Conclusion

En conclusion, nous avons exploré comment créer un composant React Native pour importer des photos depuis la galerie d'un téléphone. Nous avons utilisé expo-image-picker pour accéder à la galerie photo et sélectionner une image, et @react-native-async-storage/async-storage pour stocker et récupérer des images en fonction de l'identifiant du contact. Nous avons également examiné et expliqué les différentes parties du code, y compris l'état local, les propriétés du composant, les hooks et les styles.
<br>
On sait également comment adapter ce code pour répondre à des besoins spécifiques, tels que la limitation du type de média importé ou la modification de l'apparence du composant.

**Vous pouvez revenir au [sommaire.](Home)**