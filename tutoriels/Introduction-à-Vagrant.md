Cet article est un mini tutoriel pour installer Vagrant et déployer un environnement LAMP.

# Prérequis 

* **OS** : Windows, Mac OS ou Linux (ce tuto est basé sur Linux, cependant les commandes sont identiques sous Mac et sous Windows avec un bon émulateur de terminal installé, tel que [Cygwin](www.cygwin.com))
* VirtualBox (VMWare est supporté, peut être également d'autres mais ce tuto utilise VB)

# Installation 

Vagrant est disponible dans les dépôts de la plupart des distros Linux, mais pour avoir accès au Vagrant Cloud (la plateforme d'hébergement des VMs de Vagrant, cf plus loin) il vaut mieux avoir la dernière version disponible sur le [site de Vagrant](http://vagrantup.com) 
Attention, l'installation est complexe :
1. Récupérer l'éxecutable
2. Lancer l'installation
3. C'est bon

# Mise en place d'un répertoire Vagrant
<pre>
mkdir vagrant_test
cd vagrant_test
vagrant init
</pre>
Et voilà, votre dossier "vagrant_test" contient maintenant un fichier de config _Vagrantfile_ contenant la plupart des instructions de base de déploiement d'une VM, commentées. À nous de modifier ce fichier pour préciser notre installation.

# Sélection d'une "Box"

## Une Box ??

Comme dit précedemment Vagrant se base sur une app telle que VirtualBox pour faire tourner les VM. Sous Vagrant, une VM "de base" est appelée "Box". Une Box est l'image à partir de laquelle une instance de VM va être déployée et démarrée. Cette instance, on peut l'arrêter, la redémarrer, la modifier et la détruire, cependant la Box utilisée à la base pour créer cette VM restera inchangée. En d'autres termes, une Box est une "template". 

On ne lance pas une VM "brute" (j'entends par là créée avec VirtualBox) directement sous Vagrant. Il est possible de monter soi-même sa VM de toutes pièces en utilisant VirtualBox et ensuite configurer Vagrant pour l'utiliser comme une Box, mais cela implique certaines contraintes (notamment, la VM doit obligatoirement avoir les additions invités de VB pour fonctionner correctement avec Vagrant). 

Le but de Vagrant (et de ce tuto) est de simplifier le déploiement d'une machine au maximum, et pour cela, les dévs derrière le projet Vagrant ont mis en ligne un site d'hébergement de Box, [Vagrant Cloud](http://vagrantcloud.com). Il est possible d'y récupérer des Box mis en ligne par d'autres utilisateurs, et également d'y uploader sa propre Box customisée pour la mettre ainsi à disposition des autres (et notamment des membres de son équipe). À partir de la version 1.6, Vagrant permet de télécharger les box depuis 
Vagrant Cloud directement à partir de la ligne de commande. 

## Configuration de Vagrant

Sur Vagrant Cloud, chaque box est identifiée par le nom de l'utilisateur qui l'a mis en ligne ainsi qu'un nom propre à la box. Par exemple, cplanson/MaBox permet d'indiquer à Vagrant que l'on souhaite télécharger la box MaBox mis en ligne par cplanson sur Vagrant Cloud.

Nous allons modifier le fichier de configuration Vagrantfile pour indiquer à Vagrant que l'on souhaite utiliser la box "avenuefactory/lamp" qui contient une installation Ubuntu avec un environnement LAMP. Pour cela il suffit de modifier la ligne `config.vm.box="base"` et de remplacer _base_ par _avenuefactory/lamp_

# Mettre en place le réseau

Le but étant d'installer un environnement LAMP, ce serait bien de pouvoir accéder à notre serveur apache depuis la machine hôte. Pour ce faire, revenons à notre fichier de configuration et décommentons la ligne `config.vm.network "forwarded_port", guest:80, host:8080`

On a ainsi indiqué à Vagrant de forwarder le port 8080 sur notre machine hôte vers le port 80 de notre machine invitée. Il est également possible de configurer Vagrant pour utiliser un réseau privé, ou même un réseau public.

# Téléchargement et déploiement de la box

Maintenant que nous avons indiqué à Vagrant tout ce dont nous avions besoin pour obtenir notre environnement de travail rêvé, il est temps de lui faire déployer tout le bouzin. Attention, ça va être très technique :
1. `cd vagrant_test`
2. `vagrant up`
3. Attendre le téléchargement et le démarrage de la Box
4. `vagrant ssh`
5. Et voilà, on est connecté en ssh à notre VM

Notez bien que la box ne sera téléchargée qu'une seule fois. La prochaine fois que vous construirez un projet utilisant cette box pour base, Vagrant n'aura pas besoin de la retélécharger, le déploiement sera beaucoup plus rapide.

# Et maintenant?
Vous pouvez vérifier la bonne configuration du réseau en vous rendant sur `http://localhost:8080` et vérifier que la page est bien servie par Apache de la VM.

## Partage des dossiers

Par défaut, le dossier `vagrant_test` est partagé sur votre VM et accessible dans le répertoire /vagrant, faites le test : ssh sur la VM, puis `cd  /vagrant` et `ls`, vous devriez voir s'afficher votre _Vagrantfile_. 
Il est également possible de configurer le partage d'autres dossiers, les instructions sont contenues en commentaire dans le Vagrantfile et sur la doc en ligne.

## Arrêter/Supprimer la VM

* `vagrant halt` arrêtera la VM, tandis que `vagrant up` la redémarrera (si aucune VM n'est présente, vagrant up utilise le Vagrantfile pour en redéployer une nouvelle).

* `vagrant destroy` détruira l'instance de VM, mais pas la Box.


