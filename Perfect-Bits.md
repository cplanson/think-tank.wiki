# SPOILER
Cette page est une solution au problème posé par acadet dans la section issues, si vous voulez trouver la solution vous-même, regardez plutôt le post de acadet.

# Le problème
## Prérequis

Un _carré parfait_ est un nombre qui est le carré d'un nombre entier. Les premiers carrés parfaits sont donc 1, 4, 9, 16, 25, etc... (Ne me demandez pas pourquoi le premier n'est pas 0, le site proposant une solution considère que 0 n'en est pas un pour une raison que j'ignore).

## Le problème
Considérant une fonction _isPerfectBits(n : entier) : booléen_ qui retourne vrai si le nombre de bits à 1 dans la représentation binaire de n est un carré parfait, et faux sinon, on cherche ici à déterminer le nombre d'entiers pour lesquels cette fonction retourne vrai dans un intervalle donné. Le but est donc d'écrire une fonction _perfectBits(a : entier, b : entier) : entier_ qui retourne le nombre d'entiers de l'intervalle [a;b] pour lesquels _isPerfectBits_ retourne vrai. 

Par exemple : perfectBits(5, 10) = 1, car
   * 5 = 0101  => 2 n'est pas un carré parfait
   * 6 = 0110  => 2 n'est pas un carré parfait
   * 7 = 0111  => 3 n'est pas un carré parfait
   * 8 = 1000  => 1 est un carré parfait
   * 9 = 1001  => 2 n'est pas un carré parfait
   *10 = 1010  => 2 n'est pas un carré parfait

On peut vérifier le résultat sur le site http://perfect-bits.coshx.com/ .
Pour notre exemple : http://perfect-bits.coshx.com/?a=5&b=10 renvoie bien 1.

# Solution
## Approche naïve

Les nombres donnés en paramètres sont encodés sur 64 bits, on peut donc avoir potentiellement de très grands intervalles. Même s'il est possible de compter le nombre de bits à 1 d'un nombre en temps logarithmique en sa taille (donc en log(64)), même en supposant cette opération constante (la taille ne varie pas), tester chaque nombre de l'intervalle n'est tout simplement pas envisageable car beaucoup trop couteux.

## Approche combinatoire

Puisqu'une approche naïve ne semble pas faisable, il faut se concentrer sur le coeur du problème : on cherche ici à compter le nombre d'entiers vérifiant la propriété, et non pas à les tester. On commence par regarder pour des intervalles "sympathiques" si on peut trouver quelque chose d'assez simple. On va commencer par considérer uniquement des intervalles de la forme [0;b]. Quelle valeur "sympathique" peut-on choisir pour b ? Comme on considère la représentation binaire des nombres, on peut tenter avec 2**n (2 puissance n). 

Considérons donc un intervalle de la forme [0;2**n]. L'avantage de cet intervalle, c'est qu'il est très facile à considérer d'un point de vue binaire, tous les nombres qui sont dedans sont ceux qui ont leur bit de poids fort avant le n-ième (plus 2**n, dont le bit de poids fort est le n+1-ième), qui ont donc la forme [01]{n}, au sens des regexp, c'est-à-dire n fois 0 ou 1. Le nombre de ces entiers qui ont un nombre de bits à 1 qui est un carré parfait est donc l'ensemble des nombres binaires de taille n qui ont un carré parfait de 1. On considère donc tous les carrés parfaits _i_ entre 1 et n et on calcule le nombre de nombre de taille n qui ont _i_ bits à 1. Il s'agit de dénombrement classique, et le nombre d'entiers de taille n qui ont _i_ bits à 1 est tout simplement C(n, i) (i parmi n). 

Pour un intervalle du type [0;2**n], on a donc : 
`perfectBits(0, 2**n):
  somme <-- 0;
  i <-- 1; // 2**n contient 1 bit à 1, qui est un carré parfait, et n'est pas compté
  tant que i * i <= n:
    somme <-- somme + C(n, i*i);
  retourner somme;`

Bon maintenant qu'on a notre solution pour ces intervalles, comment généraliser à n'importe quel intervalle ? Pour la borne inférieure, ce n'est pas très compliqué : le nombre d'entiers recherchés sur [a;b] est assez évidemment égal au nombre d'entiers recherchés sur [0;b] moins le nombre d'entiers recherchés sur [0;a-1]. 

Reste la borne supérieure. Et c'est là que ça pose problème. Pourquoi ? Parce qu'en calculant le nombre de combinaisons possible, on ne prend pas en considération l'ordre sur les entiers (on veut des nombres <= b). Quand b est une puissance de 2, ce n'est pas nécessaire parce que les combinaisons se calculent exactement sur les nombres inférieurs à b, mais dès que b n'est pas une puissance de 2, ce n'est plus le cas. La solution n'est pas si compliquée, mais il faut bien se représenter la chose. Lorsque la borne est 2**n, on ajoute 1 à toutes les combinaisons pour prendre 2**n en considération. L'idée est la même, mais récursivement : on cherche le bit de poids fort de b, dont on prend la position, disons qu'il s'agit du bit n (en position n+1, le bit de poids faible étant 0). Alors tous les nombres de taille inférieure à n lui sont inférieurs (puisque ça revient à passer ce bit, qui est celui de poids fort, à 0 au lieu de 1). On compte donc, comme précédemment, toutes les combinaisons sur n bits. Les nombres qui ne sont pas pris en compte sont tous les nombres de l'intervalle [2**(n-1);b], autrement dit les nombres inférieurs à b mais dont le bit n est à 1. Pour le prendre en considération, il suffit de s'appeler récursivement avec b-2**(n-1), mais en ajoutant 1 au nombre de bits considérés, ce qui signifie qu'on va chercher dans l'intervalle [0;b-2**(n-1)] le nombre d'entiers dont le nombre de bits à 1 est un carré parfait moins 1 (puisqu'il faut ajouter le bit de poids fort de b). Et on recommence, jusqu'à tomber sur 0, où il suffit de retourner 0, ou 1 si le décalage est un carré parfait. 

En gros, on décompose b sous sa forme binaire pour rester inférieur et on décale le nombre de bits à 1 souhaité de 1 à chaque fois afin de conserver le total exact. 

# Remarques
* Si vous voulez implanter le code, n'utilisez pas la version récursive des combinaisons (c(n, k) = c(n-1, k-1) + c(n, k-1)), ça fait exploser la stack.
* Je mettrai mon code à disposition (en C) dès que j'y penserai.
