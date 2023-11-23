# SOMMAIRE
1. Ecran "Anniversaires"
2. Ecran Contacts
3. Ajout d'un contact
4. Modification d'un contact
5. Ajout d'une photo de profil à un contact
6. Suppression d'un contact
7. Ecran Paramètres
8. Réception d'un message envoyé automatiquement

# Introduction

Nous présenterons ici un parcours utilisateur classique. Un utilisateur ouvre son application rappelsAnniversaire pour pouvoir consulter les prochains anniversaires de ses contacts et pour y créer un nouveau contact. Il ouvre son application, consulte les futurs anniversaires de ses contacts, puis en créer un nouveau en l'ayant catégorisé trop vite. Il modifie finalement la catégorie de ce contact et lui ajoute une photo de profil. Puis quelques semaines plus tard, il retourne sur cette application, en n'ayant plus de lien avec le contact précédemment crée, décide de le supprimer. Finalement, il reçoit également un SMS lui informant que son ami Pharell Williams a son anniversaire aujourd'hui ! 

## 1. Ecran "Anniversaires"

A l'ouverture de l'application, nous sommes envoyés directement sur l'écran d'anniversaires.

Tout comme pour l'écran des contacts, lors du chargement des données, nous avons cet écran : <br>

<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/c21be80d-b449-4f17-961d-f5c30283de4d" width="216" height="384">S'il n'y avait aucun contact de crée, nous aurons un texte nous l'indiquant.

Dans cette écran, nous pouvons visualiser quels sont les prochains anniversaires de nos contacts pour chaque mois. L'anniversaire le plus proche de la date actuelle est le plus haut. Il nous indique également le nombre de jours restant avant l'anniversaire de chacun de nos contacts. Finalement, nous avons un style différent si l'anniversaire est proche (le jour même ou dans moins d'une semaine.<br><br>

<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/0beba88a-e048-4366-bde8-ad82491ce012" width="216" height="384">
<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/d8ce6ad1-82f7-4ca0-b2a7-4acdf9b2128c" height="384">

## 2. Ecran Contacts

Sur l'écran de contacts, nous retrouvons également notre liste de contacts, mais cette fois-ci triée par le nom de famille. Nous pouvons sur cet écran modifier ou supprimer un contact. Le bouton + nous permet d'en créer un nouveau.<br><br>



<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/2d39b5bc-34c2-4fe9-a559-6814944c722d" width="216" height="384">
<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/2413c3c1-160e-49eb-9b23-42d18cd788ec" width="216" height="384">

## 3. Ajout d'un contact

Après avoir cliqué sur le bouton d'ajout, nous arrivons sur cet écran :<br>
<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/c192b48b-7fad-4ceb-abd0-52ce91d5e78c" width="216" height="384">
<br>Si nous essayons de créer un contact sans valider tous les champs obligatoires, nous avons une alerte.
De plus, nous voyons que nous devons remplir les champs selon certains critères :<br><br>
<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/bc960abe-1772-464a-bac5-76304fb3d153" width="216" height="384">
<img src="https://github.com/rkaawkaa/Rappel-anniversaires/assets/88223901/524edf8f-926f-4d44-bdea-d07b4df80dfa" width="216" height="384">

Après avoir renseigné tous les champs, nous pouvons cliquer sur "Créer". 
Nous avons une alerte nous indiquant que le contact a bien été crée et la liste est directement mise à jour avec notre nouveau contact. Nous pouvons voir que le nom et le prénom ont été formatés. (nom en majuscule, prénom avec la première lettre en majuscule.)<br><br>
//Fourrée 1

## 4. Modification d'un contact

Pour modifier un contact, nous pouvons cliquer sur son icône de modification dans l'écran des contacts. Cela ouvre cette page avec les champs préremplis et un titre pertinent :
écran
Nous pouvons modifier un champ, et cliquer sur "Modifier". Cela nous envoie un toast nous confirmant la bonne modification du contact.<br><br>
//Fourrée 2
<br>Marcel Pagnol est désormais catégorisé comme étant de notre famille.


## 5. Ajout d'une photo de profil à un  contact

Pour ajouter une photo de profil à un contact, (possible lors de la création d'un contact comme lors d'une modification), nous pouvons cliquer sur l'icône d'ajout de photos (ou sur la photo si le contact en a déjà une).
Cela ouvrira notre galerie de photos et nous pouvons sélectionner la photo que nous désirons, la redimensionner puis confirmer la sélection :<br><br>
//Fourrée 3: 

## 6. Suppression d'un contact

Pour supprimer un contact, nous pouvons cliquer sur son icone de suppression dans l'écran de contacts 
Cela ouvre cette pop-up nous demandant confirmation.
Si nous cliquons sur "Confirmer", alors nous recevons un toast nous indiquant que le contact a bien été supprimé et les listes sont directement mises à jour.<br><br>
//Fourée 4 : 

## 7. Ecran Paramètres

Pour le moment, l'écran de paramètres ne comporte rien mais des fonctionnalités futures vont venir le rendre utile et indispensable.<br><br>
<img src="uploads/9fb33245af0300e551e00ba794f9329e/image.png" width="216" height="384">



## 8. Réception d'un message envoyé automatiquement

Voici les messages que nous recevons automatiquement de la part de Twilio après avoir configuré correctement notre Cloud Function en lien avec notre RealTime Database :<br><br>
<img src="uploads/15bc90bde4910ea6bc2a92ad83046220/image.png" width="216" height="384">
<img src="uploads/abe6a580351e06352a0d7a62865c9943/image.png" width="216" height="384">

**Retournez au sommaire [ici](home).**