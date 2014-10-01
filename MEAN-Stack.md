# Créer une webapp grâce à MEAN

## Préambule
### Qu'est ce qu'une Stack ?

Une stack est une pile de technologies utilisée pour développer une application web. Cette couche est définie par l'utilisation conjointe d'un système d'exploitation, d'un langage de programmation, d'un système de gestion de base de données et d'un serveur web. Jusqu'à maintenant, on était habitué à utiliser la stack la plus répandue : **LAMP** (_Linux_, _Apache_, _MySQL_, _PHP_). On ne la présente plus, c'est elle qui représente la quasi totalité des plateformes web sur le net.

Il est intéressant de noter que l'on peut créer n'importe quelle stack, puisque le principe même de ce concept est basé sur sa modularité. On pourrait très bien imaginer une stack MTMP (_Mac_, _Tornado_, _MongoDB_, _Python_) par exemple. Cependant, l'intérêt d'utiliser une stack pour un projet est lié aux fonctionnalités qu'elle offre, et dépend ainsi de ses différents modules et frameworks. On s'orientera plus vers une stack LAMP qu'une hypothétique stack MTMP dans le cas d'une plateforme de e-commerce (le framework Magento est utilisable via PHP par exemple, mais non disponible sur Python).

## Technologies utilisées

MEAN est une stack articulée autour des technologies MongoDB/Express/AngularJS/NodeJS.

#### NodeJS ####
NodeJS est une plateforme conçue autour du moteur V8 JavaScript de Chrome qui permet de construire des applications web puissantes et scalables (montée en charge dynamique). Auparavant, JavaScript était utilisé uniquement du côté client. Il était uniquement possible d'exécuter du code dans le navigateur (utilisation de JQuery par exemple). La vraie révolution de NodeJS, c'est qu'on peut désormais utiliser JavaScript du côté du serveur ! En gros, NodeJS s'installe comme un serveur (tel qu'Apache ou nginx), et nous autorise à développer côté serveur en JavaScript, ce qui était impossible jusqu'à présent.
 
La grande force du JavaScript, est son habileté à gérer les évènements et son traitement asynchrone. Le serveur NodeJS, bien que monothread, traite toutes les actions de manière asynchrone. En gros, aucune action n'attend qu'une autre se termine. Ca va très très vite.

NodeJS a également un grand atout: sa gestion des modules. Il est possible d'ajouter des fonctionnalités à NodeJS en lui ajoutant des modules (Express, comme on va le voir par la suite, est un module). Tous les modules de NodeJS sont gérés par un gestionnaire de paquet : NPM. Il est fournit par défaut lors de l'installation de NodeJS.

#### MongoDB ####
MongoDB est un système de gestion de bases de données orientée documents qui ne nécessite pas de schéma prédéfini des données. Il manipule des données au format BSON (JSON binaire) et sans schéma déterminé. En d'autres termes, des clés peuvent être ajoutées à tout moment "à la volée", sans reconfiguration de base.
La manipulation de ce type de SGBD se fait en JavaScript, comme on va le voir par la suite.

#### Express ####
Express est un framework MVC côté serveur conçu spécialement pour NodeJS. Il permet de construire des sites complets de manière assez simple. Il s'agit du framework le plus utilisé à l'heure actuelle sous NodeJS. Pour faire une analogie, Express est à NodeJS ce que Zend est à PHP. D'un coté, on a NodeJS/Express, et de l'autre PHP/Zend.

#### AngularJS ####
On ne présente plus AngularJS... C'est LE framework MVC côté client le plus utilisé à l'heure actuelle. Il est développé par Google et permet d'étendre les capacités de JavaScript pour générer des vues dynamiques.  D'un point de vue technique, il adapte et étend le HTML pour servir du contenu dynamique grâce à un data-binding bidirectionnel en autorisant une synchronisation automatique des modèles et des vues. 

[Tuto vidéo](https://www.youtube.com/user/angularjs)

#### Bilan ####
*Quelle est la particularité de la stack MEAN ?*

Toute la chaîne repose sur un seul et même langage : le JavaScript. Plus besoin de se faire chier avec du PHP, du SQL, ... Tout est homogène.
L'autre avantage concerne les performances. Le côté asynchrone de NodeJS permet d'aller très très vite. 

[A lire](http://www.throrinstudio.com/dev/web/mon-retour-sur-le-passage-de-php-a-node-js/)

# Mettre en place une stack MEAN
Pour rassurer un peu, c'est très facile :)

On va utiliser des outils très puissants, qui permettent de simplifier toute la chaine. Parmi ces outils, on retrouve Yeoman, Grunt et Bower.

#### Yeoman ####
*Qu'est ce que Yeoman ?*

Il s'agit d'un module NodeJS, qui s'exécute en ligne de commande, et qui permet de construire automatiquement toute l'architecture initiale d'une webapp, en utilisant ce que l'on appelle des _générateurs_. L'architecture initiale d'un projet sera par exemple d'importer AngularJS et toute sa hiérarchie de dossiers et de fichiers, et d'une manière plus générale, tous les modules NodeJS qui sont nécessaires à la mise en place d'une stack MEAN.

[Site](http://yeoman.io/)

[Tuto](http://www.grafikart.fr/tutoriels/internet/yeoman-475)

#### Bower ####
*Qu'est ce que Bower ?*

Bower est un module NodeJS qui se charge d'importer et de mettre à jour les frameworks et autres outils web que l'on utilise dans un projet web. Il peut par exemple installer AngularJS et le maintenir à jour, il peut installer jQuery au sein du projet, ... La ligne de commande : 
<pre> bower install jquery
</pre>
va par exemple automatiquement télécharger et installer la bibliothèque jquery pour le projet dans lequel la commande a été exécutée.

[Site](http://bower.io/)

[Tuto](http://www.grafikart.fr/tutoriels/javascript/bower-474)

#### Grunt ####
*Qu'est ce que Grunt ?*

Grunt est un module NodeJS qui automatise n'importe quelle action (déploiement sur un serveur d'un projet web tout entier, compilation de sources, preprocessing, ...).

[Site](http://gruntjs.com/)

[Tuto](http://www.grafikart.fr/tutoriels/grunt/grunt-introduction-470)

#### Bilan ####
Ces trois outils sont indispensables pour faciliter la mise en place et le déploiement d'un projet web axé autour d'une stack MEAN.

Il est également important de savoir que Yeoman inclut à la fois Grunt et Bower ! Une seule commande Yeoman va invoquer Bower pour télécharger des librairies (jQuery, ...) et ensuite utiliser Grunt pour construire le projet et le déployer sur un serveur distant.

J'ai parlé des générateurs Yeoman tout à l'heure. L'avantage de ces derniers, c'est qu'on peut les programmer pour qu'ils fassent tout ce qu'on veut, y compris automatiser complètement l'installation d'un projet MEAN. C'est le cas de ce générateur par exemple : [generator-angular-fullstack](https://www.npmjs.org/package/generator-angular-fullstack)

Comme on peut le voir, il s'agit d'un package NodeJS (= module) et est donc sur le site du gestionnaire de module de NodeJS : NPM. Le module peut ainsi s'installer en utilisant NPM.
La commande 
<pre>
npm install generator-angular-fullstack
</pre>
permet de le faire. 

Ou encore mieux: Yeoman propose d'installer le paquet directement dans ses propres sources. L'intérêt est de regrouper tous les générateurs dans Yeoman.

# Plate-forme d'hébergement de la webapp

#### Où déployer notre code pour pouvoir le rendre accessible sur le net ? ####

C'est sur une plateforme appelée PaaS que l'on va pouvoir le faire. Il s'agit d'une technologie basée sur le Cloud, et qui permet d'exécuter une application web.

[Wiki](http://fr.wikipedia.org/wiki/Plate-forme_en_tant_que_service)

On va utiliser le PaaS OpenShift de RedHat pour notre exemple. Il a l'avantage d'être gratuit et d'autoriser l'utilisation de toute notre stack MEAN. 

**Attention** : Il ne faut pas confondre le déploiement d'une webapp et celui d'un site PHP. Dans le cas d'une stack LAMP, il suffit de simplement transférer via le protocole FTP nos fichiers PHP sur le serveur distant, éventuellement mettre à jour les tables de la base de données avec quelques requêtes dans PHPMyAdmin et le tour est joué. Sauf qu'avec le PaaS, c'est différent...

#### Le principe ####

Il faut avant tout savoir que le **PaaS** est paramétrable. On peut créer ce que l'on appelle des *instances*, sortes de container qui vont héberger notre application web. Il existe de nombreux types d'instances, tels que PHP, Ruby on Rails, Django, Vert.x, ... Celle qui va nous intéresser est l'instance NodeJS. Lorsque l'instance NodeJS est créée, il est possible de l'administrer. On peut se connecter dessus en SSH et lancer des commandes Linux comme le ferait un sysadmin pour administrer son propre serveur distant.

Pour déployer une application dans l'instance créée, il suffit de télécharger et d'installer le client **rhc** (en allant [ici](https://developers.openshift.com/en/getting-started-client-tools.html)) qui est une ligne de commande spécialement développée par RedHat pour OpenShift. Celle-ci permet d'ajouter des fichiers à l'instance et de les versionner (comme SVN ou Git). Lorsque les fichiers ont été ajoutés à l'instance, un build va automatiquement se lancer du côté du serveur pour télécharger et installer les dépendances du projet (tous les modules NodeJS utilisés par la webapp, tels que Express, ...). Lorsque le projet a été installé sur le serveur, l'application va être automatiquement exécutée, et sera visible sur l'adresse publique (http://app-domain.rhcloud.com par exemple). Si des erreurs ont été détectées (code source présentant des erreurs), la console les affichera de manière plus ou moins précise et un fichier de log sera écrit sur le serveur (On devra donc se connecter en SSH au serveur afin de lire ce fichier de log et comprendre ce qui n'a pas marché).

[OpenShift](https://www.openshift.com/)

[Tuto](http://webiose.com/2014/07/tuto-deployer-gratuitement-votre-application-node-js-avec-openshift/)

# Exemple de création et de déploiement d'une stack MEAN
## Premiers pas avec NodeJS
Nous y voilà !

Avant de commercer à pondre du code comme des grosses brutasses, il faut d'abord qu'on mette les choses au clair :) Prendre en main Node est aussi aisé que de faire du rodéo tout en étant bourré. Je plaisante bien sur, mais la techno est _compliquée_. Si vous n'êtes pas très à l'aise avec JavaScript, vous comprendrez quand même l'exemple, mais pour bosser sur un vrai projet autour d'une MEAN Stack, vous allez en chier :)

Si vous ne savez pas ce que sont la programmation asynchrone, les closures ou la programmation orientée prototype, je vous conseille fortement de passer du temps à comprendre ces concepts. Bref, vous l'aurez compris, Node c'est du JavaScript "avancé".

Tout d'abord, installons Node ! Allons sur la page du site : http://nodejs.org

Au passage, c'est évidemment compatible OSX/Linux/Windows, et peu importe l'architecture utilisée (x86, x64).

Une fois que c'est installé, lancez une invite de commande, et tapez : 
<pre>
node -v
</pre>
Vous devriez être en v0.10.31

On peut dors et déjà s'amuser en créant un petit serveur :)

Créez un fichier _server.js_ avec comme contenu : 
<pre>
var http = require('http');

http.createServer(function (req, res) {

  res.writeHead(200, {'Content-Type': 'text/plain'});

  res.end('Miaou\n');

}).listen(1337, '127.0.0.1');

console.log('Server running...');
</pre>
La première ligne permet de charger dans une variable le module http. Il faut savoir que Node est livré avec quelques modules de base, notamment le module http, qui offre des outils pour créer un serveur web. On pourra ensuite récupérer d'autres modules grâce au gestionnaire de paquet de Node : NPM.

Ensuite, on appelle la fonction createServer en lui donnant en paramètre la fonction à exécuter lorsqu'un client s'est connecté au serveur. Cette fonction anonyme fait deux choses très simples:

On formate la réponse du serveur (HTTP code 200 : réponse OK, Type de contenu : Text), puis on termine la réponse en renvoyant la chaine de caractères. Pour finir, on place le serveur en écoute sur le port 1337 en localhost.

Pour exécuter le serveur, c'est très simple : 
<pre>
node server.js
</pre>
Et voilàààà ! Vous avez créé votre serveur: il miaule et il est accessible sur localhost:1337 :)

Dans l'idéal, je voudrais passer du temps à vous expliquer un certain nombre de choses sur NodeJS, mais je pense qu'il est préférable d'en faire un tutoriel à part, surtout vu la longueur de celui là :)
J'essaierai d'en faire un et je mettrai le lien ici.

Bon, maintenant qu'on a vu comment créer un serveur NodeJS, on va passer à la prochaine étape : mettre en place la stack autour d'un serveur NodeJS.

## Premiers pas avec Yeoman
![Yeoman](http://yeoman.io/assets/img/tool-yo.c3b1.png)

Yeoman, c'est la simplicité à son sommet. 

Pour installer Yeoman, c'est très simple, exécutez la commande suivante : 

<pre>
npm install -g yo
</pre>

On peut noter deux choses. On emploie ici la commande _npm_ (Node Package Manager), qui est un outil intégré à NodeJS et qui permet de gérer ses packages. Ici, on installe le package yo à l'aide de npm, avec l'option -g. Cette option permet d'installer le package de manière globale, et non pas uniquement dans les modules du projet en cours.

En fait, il faut savoir que les modules NodeJS d'une web app sont stockés dans le répertoire node_modules à la racine dans laquelle se trouve la webapp. 

Il existe une règle simple pour savoir si on doit installer un module de manière globale ou en local:

Si on souhaite installer un module que l'on veut utiliser dans la webapp, en utilisant require('module') par exemple, alors il faut l'installer localement, à la racine de la webapp (pas de -g).

Si on veut utiliser un module en ligne de commande (comme yeoman), alors il faut l'installer globalement pour que les binaires soient liés aux variables d'environnement PATH (précisément ce que l'on veut faire ici).

**Attention :** 
N'installez JAMAIS de module avec sudo (ou droits administrateur dans Windows), JAMAIS. Certains modules font beaucoup de choses, et il serait bête qu'un package développé par un hippie foute le bordel sur votre machine (même si vous avez Vagrant :) )

Maintenant que Yeoman est installé, on l'appelle en exécutant la commande : 

<pre>
yo
</pre>

Le petit bonhomme vous dit bonjour et vous demande que faire :)

Demandez lui d'installer un générateur, et parmi ceux proposés, choisissez dans la liste Angular-Fullstack. Il s'agit d'un générateur qui va créer et organiser toute une hiérarchie de dossiers, de fichiers, et de modules pour mettre en place la stack MEAN.

Je vous conseille de lire le README du dépôt github du concepteur du générateur [ici](https://github.com/DaftMonk/generator-angular-fullstack).

Ensuite, créez un nouveau dossier _exemple_ et exécutez la ligne de commande : 

<pre>
yo angular-fullstack exemple
</pre>

La configuration débute et différentes questions sont posées. On va en effet pouvoir configurer le client et le serveur : 
<pre>
Client

Scripts: JavaScript, CoffeeScript // Langage de script au choix. 
Markup: HTML, Jade // Choix d'un préprocesseur
Stylesheets: CSS, Stylus, Sass, Less, // Choix d'un préprocesseur
Angular Routers: ngRoute, ui-router // Choix d'un module pour les routes AngularJS
Include Bootstrap
Include UI-Bootstrap

Server

Database: Use mongoDB with Mongoose // Choix d'un ORM
Authentication boilerplate: Yes, No // Génération d'un système d'authentification pour la webapp
oAuth integrations: Facebook Twitter Google // Intégration des API d'authentification FB, G+ et Twitter
Socket.io integration: Yes, No // Intégration du module Socket.io
</pre>

Bon, encore une fois, c'est du lourd. 

Yeoman nous demande quels langages on souhaite utiliser pour la partie client, et quels modules on veut intégrer à la partie serveur.

### Le client
Pour ce qui est du choix du langage de script, on peut choisir de rester sur du classique avec JavaScript, ou tenter l'aventure en utilisant CoffeeScript. CoffeeScript est considéré comme un langage à part entière, mais qui ressemble quand même beaucoup à un préprocesseur JavaScript. En d'autres termes, c'est un langage qui se compile en JavaScript, et qui simplifie à l'extrême la syntaxe du JavaScript. Pour un code similaire, le CoffeeScript permet d'économiser un tiers des lignes JavaScript. Plutôt not bad donc. Pour l'exemple, on choisit CoffeeScript. Faites un tour [ici](http://coffeescript.org)

Pour le markup language, on a au choix, HTML ou Jade. Franchement, je vous conseille de vous mettre à Jade. Le HTML c'est vraiment moche à côté. C'est une question d'habitude, et je peux vous dire que la courbe de difficulté pour apprendre Jade n'est pas bien élevée. Pour l'exemple, on choisit donc Jade. C'est par [ici](http://jade-lang.com) que ça se passe ;)

Pour ce qui est des Stylesheets, même chose, dégagez moi cette merde de CSS, et ouvrez les portes aux préprocesseurs. Vous pourrez faire tellement de nouvelles choses qui vont vous simplifier la vie. Vous aurez la possibilité d'utiliser des variables, des mixins (héritage multiple) ou encore des nested rules. Ca vaut le coup. Personnellement, ma préférence va pour Stylus, bien que Sass soit vraiment pas mal (Compass est excellent). En revanche, Less est maintenant assez loin derrière, et si vous découvrez les préprocesseurs, je vous conseille de passer outre celui-là et de faire votre choix parmi les deux premiers. Pour l'exemple, on choisit Stylus (le [site](http://learnboost.github.io/stylus/) du projet).

Pour finir, le mot d'ordre : ~~travailler plus pour gagner plus~~ faites plus en écrivant moins.

Pour les routes d'AngularJS, là franchement, je vais pas me mettre à faire un tuto là dessus maintenant. Déjà que j'essaie avec le plus grand mal d'éviter de m'éparpiller dans ce tuto... 
Ca sera l'objet d'un autre wiki :) 
Pour l'exemple, on choisit ui-Router.

Ensuite, Yo nous demande si on souhaite intégrer Bootstrap et son module UI (user interface). Acceptez (j'espère que vous connaissez Bootstrap :) ).

### Le serveur
Yeoman nous propose de configurer un ORM, ici Mongoose. Pour simplifier, c'est une surcouche légère qui vient se greffer sur MongoDB pour simplifier le data modeling. Un sujet qui peut aider à comprendre [ici](http://stackoverflow.com/questions/9232562/mongoose-vs-mongodb-nodejs-modules-extensions-which-better-and-why).

Pour le système d'authentification, c'est plutôt sympa car ça permet de mettre en place quelques ressources pratiques pour réaliser un système de connexion signin/signup plutôt cool. On répond Yes.

Ensuite, les authentifications oAuth sont liées aux API proposées par Google, Facebook et Twitter. Dans l'exemple on ne va pas l'utiliser mais ça pourra faire l'objet d'un tuto plus tard. Réponse No.

Socket.io : On ne l'intègre pas, mais un tuto sera fait dessus.

### L'architecture
Maintenant que Yeoman a fait son petit boulot, voilà ce que vous avez:

<pre>
├── client
│   ├── app                 - Composants de l'application côté client
│   ├── assets              - Images, polices, ...
│   ├── components          - Composants tels que des navbar, ou tout autre composants réutilisables
│
├── e2e                     - Tests E2E avec Protractor
│
└── server
    ├── api                 - API du serveur
    ├── auth                - Composants pour l'authentification
    ├── components          - Composants réutilisables
    ├── config              - Configuration de l'app
    │   └── local.env.js    - Variables d'environnement
    │   └── environment     - Configuration de l'environnement de Node (production, développement, test)
    └── views               - Vues du serveur
</pre>

Comme vous le voyez, le squelette est plutôt complet. On parlera du e2e dans une autre partie du tuto (Méthodologie de test end-to-end avec Protractor, Karma et Jasmine).

Maintenant que le projet est mis en place, deux petites commandes toutes simples et la webapp sera en vie !

Avant de pouvoir exécuter la webapp, il faut installer et lancer le serveur mongoDB. 
Pour l'installation de MongoDB, ça se passe [ici](http://www.mongodb.org/downloads).

Une chose à savoir est que MongoDB a besoin d'un répertoire pour pouvoir écrire les données. Par défaut, ce répertoire n'existe pas et il est nécessaire de le créer en exécutant : 

<pre>
mkdir -p /data/db
</pre>

Exécutez maintenant : 
<pre>
sudo mongod
</pre>

Le serveur mongoDB est en écoute !

Enfin, exécutez

<pre>
grunt serve
</pre>

Cette commande va faire de très nombreuses choses, parmi lesquelles : 
* Compiler les sources Coffee, Stylus et Jade
* Combiner les sources JS en un fichier, combiner les sources CSS en un fichier
* Minifier le fichier JS et le fichier CSS, à la fois pour la partie vendor (NB: vendor contient toutes les bibliothèques tierces telles que Bootstrap et AngularJS par exemple) et pour la partie app (le code de la webapp)
* Démarrer le serveur Express
 
Après ça, Grunt va ouvrir le navigateur à l'adresse locale où le serveur est en écoute. 

TADAM ! Votre MEAN app est en vie :)

Il est intéressant de noter que grunt utilise le module livereload afin de recompiler et de rafraîchir la webapp à chaque fois qu'une modification dans un fichier est faite ! Si vous modifiez client/index.jade, un fichier html est généré, réinjecté dans la webapp, et le navigateur rafraichit la page. Magique ! 

# Prochaines étapes
* Déploiement sur OpenShift et répartition de charge (Web load balancing)
* Mise en place des tests end-to-end avec Karma, Protractor, Jasmine
* Intégration continue avec TravisCI

# Tutos relatifs
* JavaScript avancé
* NodeJS
* Express
* MongoDB
* Mongoose
* AngularJS
* Jade
* Stylus
* CoffeeScript
* Cloud (SaaS, PaaS, ...)