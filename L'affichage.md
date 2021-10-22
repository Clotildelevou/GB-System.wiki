# Le système de tiles
Lorsque qu'un jeu veut afficher quelque chose à l'écran, les données doivent être chargées depuis la cartouche de jeu. Afin d'économiser un maximum de mémoire et accélérer le processus, nintendo a prévu un système de **tiles**. Le principe est simple : l'affichage de l'écran LCD de la Game Boy est en 2D et est construit grâce aux tiles. Les tiles sont des blocs de 8*8 pixels réprésentées grâce au système de tilemap).

## Encodage des tiles

Le format utilisé par Nintendo s'appelle le **2BPP**, 2 bits per pixel. Cela fait 64 pixels au total cad 128 bits (16 bytes) pour encoder une tile. Comme seulement 2 bits sont utilisés pour représenter l'index de la couleur représentée, on a au total la possibilité d'utiliser 4 couleurs diférentes. Comme nous avons une matrice de 8x8 pixels correspondant à 16 bytes, il nous faut 2 bytes pour représenter une ligne.

Pour représenter chaque pixel, il faut **combiner** les 2 bits de poids correspondant des 2 premiers bytes. En plus clair, dans le cas d'une ligne représentée par $7C 00, $7C donne en binaire 01111100 et $00 00000000. Si nous voulons connaitre la couleur du pixel le plus a gauche, nous prenons les bits de poids 7 de nos deux bytes (**0**1111100 et **0**0000000) et nous les combinons : en premier celui de $7C puis celui de $00. Ce qui donne 00. La couleur encodée aura donc pour index 0 dans la [palette](https://github.com/Clotildelevou/gameboy-emulator/wiki/L'affichage#les-palettes). Ci dessous un exemple (tiré de PanDocs). Afin de le lire correctement, une ligne représentée par des index (.33333.. par exemple) sera représentée par deux lignes de binaires. Il faut superposer les lignes pour représenter l'encodage.

```
  Tile:                                     Image:

  .33333..                     .33333.. -> 01111100 -> $7C
  22...22.                                 01111100 -> $7C
  11...11.                     22...22. -> 00000000 -> $00
  2222222. <-- digits                      11000110 -> $C6
  33...33.     represent       11...11. -> 11000110 -> $C6
  22...22.     color                       00000000 -> $00
  11...11.     index           2222222. -> 00000000 -> $00
  ........                                 11111110 -> $FE
                               33...33. -> 11000110 -> $C6
                                           11000110 -> $C6
                               22...22. -> 00000000 -> $00
                                           11000110 -> $C6
                               11...11. -> 11000110 -> $C6
                                           00000000 -> $00
                               ........ -> 00000000 -> $00
                                           00000000 -> $00

```

## Utilité des tiles
Le tiles sont stockées sous forme de **tiles-block** de pièces **uniques** *(cf tilebloc ci-dessous)*.


<img src="https://flozz.github.io/img2gb/_images/tileset.png" width="150">

Ces tiles sont "assemblées" en ce qu'on appelle une **tilemap** réprésentant l'image désirée *(cf tilemap ci-dessous)*.

<img src="https://flozz.github.io/img2gb/_images/img.png" width="300">

Ce système de tilemap permet de supprimer les répétions et stocker l'image sous une forme optimisée et donc par extension, réduire l'espace mémoire utilisé (VRAM / Stack) et le temps de chargement (CPU).

# Le système de layers

L'affichage est géré sous forme de couches appelées **layers**. On en retrouve 3 :

- **Le background** : C'est une surface de 256*256 pixels (soit 32\*32 tiles) qui possède la plus basse priorité, elle représentera le fond de l'écran, tout le reste sera affiché par dessus. Puisqu'il est plus grand que la taille de l'écran, il peut est utilisé pour faire des défilements. Le background est infini: les bords sont bouclés. Si on arrive à l'un de ses bords, le bord opposé est affiché. Il n'y a pas de pixels transparents sur le background.

- **La window** : Comme le background, c'est également une surface de 256*256 pixels qui peut être scrollée, mais avec une priorité plus haute et pas de bouclage des bords. Il n'y a pas non plus de pixels transparents.

- **Les sprites** : Ce sont des objets de 8\*8 ou 8\*16 pixels (1 ou 2 tiles), qui peuvent être déplacés n'importe où dans l'espace virtuel de 256\*256 pixels (donc hors de l'affichage visible). Ils ont la plus haute priorité. Il peut y en avoir maximum 40, et 10 sur la même ligne horizontale (limitation technique). Les pixels ayant la couleur 0 sont transparents. Leur tilemap est stockée dans L'**Object Attribute Memory**

# Les palettes

Les palettes ont un rôle dans les effet rapides sur l'écran mais aussi dans la couleur des tiles. Elles sont, dans le cas de la GameBoy classique, représentées par deux registres dans la mémoire.

## Palette des window et background

Le registre en 0xFF47 long d'un seul octet appelé **BGP** va s'occuper de stocker les nuances de couleurs (ici de gris) aux tiles de type **window** ou **background**. 

| Bits de poids | Couleur pour l'index |
|---------------|----------------------|
| 7-6           | 3                    |
| 5-4           | 2                    |
| 3-2           | 1                    |
| 1-0           | 0                    |

Ces index seront ensuite réutilisés dans l'encodage des tiles (système de 2BPP) et le LCD controlleur va utiliser les valeurs encodées dans la palette lors de l'affichage des pixels.

| Index   | Couleurs   |
|---------|------------|
| 0       | Transparent|
| 1       | Gris clair |
| 2       | Gris foncé |
| 3       | Noir       |

## Palette des Sprites
Un second registre en 0xFF48 long d'un octet également appelé **OPB0** a un rôle similaire à BGP mais cette palette est utilisée pour les **sprites**. Le seule différence réside dans le fait que la couleur encodée dans l'index 0 est inorée car elle correspond à l'état transparent des objets.

# La VRAM

Les tiles sont stockées dans la VRAM de la Gameboy sur l'espace d'adressage situé entre $0x8000 et $0x97FF. Étant donné que chaque tile fait 16 bytes (octets), on peut stocker au total 384 tiles. Notez que cette partie de la mémoire est utilisée uniquement pour le background et la window.

Afin de référencer correctement les tiles, le LCD Controlleur (LCDC) va utiliser deux modes d'adressages différents pour attribuer les bons ID aux sprites. 

[⇦ Les I/O (Prev)](https://github.com/Clotildelevou/gameboy-emulator/wiki/Les-I%5CO)


[Sources (Next) ⇨](https://github.com/Clotildelevou/gameboy-emulator/wiki/Sources)