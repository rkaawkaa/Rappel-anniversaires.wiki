Ce wiki présente le fonctionnement générale de React Native. <br><br>

Voici le **sommaire :**
1. React Native
2. Expo
3. React Native CLI
4. Metro Bundler et Bridge
5. React Dev Tools

## 1. React Native

React Native est un framework open-source développé par Facebook qui permet de créer des applications mobiles multiplateformes en utilisant la bibliothèque React. React Native permet aux développeurs de créer des applications mobiles pour iOS et Android en utilisant des composants React qui se traduisent en composants natifs pour chaque plateforme.

React Native offre une approche de développement hybride, ce qui signifie que le code est écrit une fois en utilisant des technologies web telles que JavaScript, JSX et CSS, mais il est rendu nativement pour chaque plateforme. Cette approche permet de réduire considérablement le temps et les coûts de développement tout en offrant une expérience utilisateur native pour chaque plateforme.

## 2. Expo

Expo est un ensemble d'outils et de services qui permettent de simplifier le développement d'applications mobiles React Native. Expo fournit une infrastructure qui permet aux développeurs de démarrer rapidement en leur offrant un environnement de développement complet, ainsi qu'une suite d'outils pour la gestion des projets et le déploiement d'applications.
<br>
Expo fournit également des composants d'interface utilisateur prêts à l'emploi et des services tels que des notifications push, des authentifications sociales et des API de géolocalisation, ce qui permet aux développeurs de se concentrer sur la création de fonctionnalités uniques pour leur application plutôt que de gérer des aspects techniques.
<br>
Dans notre projet, nous avons utilisé l'Expo pour permettre de pouvoir développer très rapidement et facilement.

## 3. React Native CLI

React Native CLI est l'interface en ligne de commande qui permet de créer, gérer et exécuter des projets React Native à partir de la ligne de commande. React Native CLI fournit des outils pour créer et exécuter des projets React Native à partir de zéro, ainsi que pour ajouter des fonctionnalités et gérer des dépendances.

React Native CLI permet également aux développeurs de construire des versions de production de leur application pour iOS et Android, ainsi que pour d'autres plateformes telles que Windows et macOS.
<br>
Finalement, lorsque nous lançons un nouveau projet, nous pouvons utiliser soit Expo, soit React Native CLI. Expo est plus simple et rapide mais permet moins de personnaliser son application que React Native CLI. Cependant, à tout moment nous pouvons passer de Expo à React Native CLI.

## 4. Metro Bundler & Bridge

Le Metro Bundler est un outil utilisé pour compiler et packager le code JavaScript de l'application React Native. Le Metro Bundler permet aux développeurs de compiler le code de l'application et de le transformer en code compréhensible pour la plateforme cible.

Le Metro Bundler s'occupe également de résoudre les dépendances, de gérer les modules importés et d'exécuter des transformations sur le code JavaScript.
<br>
Le Bridge est un composant clé de React Native qui permet de communiquer entre le code JavaScript et le code natif de chaque plateforme. Le Bridge permet de passer des données et des actions entre les composants React et les composants natifs, et assure une communication fluide entre les deux.

## 5. React Dev Tools

React Dev Tools est un ensemble d'outils pour le débogage et la mise au point des applications React Native. Les outils de débogage incluent des fonctionnalités telles que l'inspection des éléments, la visualisation des propriétés de chaque composant, le profilage de la performance et le débogage des erreurs.

React Dev Tools est une extension de navigateur pour Chrome, Firefox et Opera qui permet aux développeurs de visualiser et de déboguer leur application React Native directement dans leur navigateur.

En utilisant ces outils et services, les développeurs peuvent créer des applications mobiles de haute qualité avec React Native de manière plus efficace et plus productive, en tirant parti des avantages de la bibliothèque React et de la plateforme. 
