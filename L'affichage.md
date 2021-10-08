# Le système de tiles
Lorsque qu'un jeu veut afficher quelque chose à l'écran, les données doivent être chargées depuis la cartouche de jeu. Afin d'économiser un maximum de mémoire et accélérer le processus, nintendo a prévu un système de **briques**. Le principe est simple : l'affichage de l'écran LCD de la Game Boy est en 2D et est construit grâce aux tiles. Les tiles sont des blocs de 8*8 pixels réprésentées grâce au système de bitmap). Le tiles sont stockées sous forme de **tiles-block** de pièces **uniques** *(cf tilebloc ci-dessous)*.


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

Les palettes sont des arrays de couleur. Elles ont un rôle dans les effet rapides sur l'écran.

# La VRAM

Les tiles sont stockées dans la VRAM de la Gameboy sur l'espace d'adressage situé entre $0x8000 et $0x97FF. Étant donné que chaque tile fait 16 bytes (octets), on peut stocker au total 384 tiles. Notez que cette partie de la mémoire est utilisée uniquement pour le background et la window.

Afin de référencer correctement les tiles, le LCD Controlleur (LCDC) va utiliser deux modes d'adressages différents pour attribuer les bons ID aux sprites. 

[⇦ Les I/O (Prev)](https://github.com/Clotildelevou/gameboy-emulator/wiki/Les-I%5CO)


[Sources (Next) ⇨](https://github.com/Clotildelevou/gameboy-emulator/wiki/Sources)