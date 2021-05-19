# Les bases de l'émulation Game Boy

# Sommaire 
- [Intro](https://github.com/Clotildelevou/gameboy-emulator/wiki#intro)
- [Principes](https://github.com/Clotildelevou/gameboy-emulator/wiki#principes)
- [Système de la Game Boy](https://github.com/Clotildelevou/gameboy-emulator/wiki#syst%C3%A8me-de-la-game-boy)
    - [Le processeur](https://github.com/Clotildelevou/gameboy-emulator/wiki#le-processeur)
        - [Bases](https://github.com/Clotildelevou/gameboy-emulator/wiki#bases)
        - [Les registres](https://github.com/Clotildelevou/gameboy-emulator/wiki#les-registres)
        - [Les instructions](https://github.com/Clotildelevou/gameboy-emulator/wiki#les-instructions)
        - [Les interruptions](https://github.com/Clotildelevou/gameboy-emulator/wiki#les-interruptions)
    - [La mémoire](https://github.com/Clotildelevou/gameboy-emulator/wiki#la-m%C3%A9moire)
        - [Répartition générale de la mémoire](https://github.com/Clotildelevou/gameboy-emulator/wiki#r%C3%A9partition-g%C3%A9n%C3%A9rale-de-la-m%C3%A9moire)
        - [Vidéo RAM](https://github.com/Clotildelevou/gameboy-emulator/wiki#video-ram)
        - [La Stack](https://github.com/Clotildelevou/gameboy-emulator/wiki#stack)
- [Et le code dans tout ça ?](https://github.com/Clotildelevou/gameboy-emulator/wiki#et-le-code-dans-tout-%C3%A7a-)
    - [Représentation de la structure](https://github.com/Clotildelevou/gameboy-emulator/wiki#repr%C3%A9sentation-de-la-structure)
    - [Initialisation](https://github.com/Clotildelevou/gameboy-emulator/wiki#initialisation)
    - [Emulation](https://github.com/Clotildelevou/gameboy-emulator/wiki#emulation)

# Intro
Un émulateur est un programme informatique permettant à un système **hôte** d'imiter un autre système appelé **invitées**. L'émulation est plus souvent logicielle mais peut être aussi éléctronique. L'émulation a un large champ d'application, en voici une liste non-exhaustive : 
- Les émulateurs de terminaux sont des logiciels permettant d'émuler et utiliser plusieurs terminaux sur un seul moniteur d'ordinateur. [[Wikipédia]](https://fr.wikipedia.org/wiki/%C3%89mulateur_de_terminal). 
- Les machines virtuelles sont des environnements virtuels, fonctionnant de la même manière qu'un système informatique possédant un processeur, une mémoire, espace de stockage etc, créées sur un matériel physique (machine hôte). L'**hyperviseur** est un logicel qui permet de d'isoler le système d'exploitation ainsi que ses ressources. 
- L'impression (beaucoup d'imprimantes émulent celles de la marque HP afin d'être compatibles avec de nombreux logiciels faits pour les HP-LaserJet)
- Tests logiciels et matériels (émulateurs in-circuit permettant de debugger les logiceils en embarqué en remplaçant le microprocesseur)
- L'émulation de jeux et consoles et plus particulièrement de la gameboy qui est ici, le sujet de l'article.

# Principes
Afin d'émuler correctement une machine, il est important de connaitre les caractéristiques et le fonctionnement de la console, ici la Gameboy afin de pouvoir adapter son système de fonctionnement sur une autre machine.

Ainsi on retrouve comme composants principaux : 
- Un **processeur** (CPU)
- De la **mémoire volatile** (RAM)
- De la **mémoire vidéo** (VRAM)
- Un **processeur graphique** (GPU)
- Des **entrées et sorties** (I/O)
- Un **générateur de son** (APU)

Les aspects techniques de chacun des composants seront détaillés plus tard dans l'article. 

Le programme éxécuté est un fichier binaire stocké dans une mémoire morte (ROM). Cette **ROM** est physiquement la cartouche de jeu. Cette ROM est en fait une suite d'**opcodes**. Les opcodes sont des "operations code" représentés par plusieurs bits (8 dans le cas de notre console) et correspondent à une opération effectuée par le processeur.


Un émulateur doit être modulaire : chaque module doit correspondre à un sous-système de la machine. Une bonne pratique est de séparer les module qui émulent le CPU, la mémoire et les input/output. De manière plus générale, voici la structure de base de notre émulateur : 

```c
//Ecriture sur la RAM
void write_memory(uint address, uint value)
{
    Memory[address] = value;
}

//Lecture sur la RAM
void read_memory(uint address)
{
    return Memory[address];
}

//Traitement des opcodes
void do_instruction(uint opcode)
{
    switch(opcode)
    {
        case():
            //do things like write_memory();
    }
}

//Cycle du CPU
void execute(void)
{
    uint program_counter = 0;
    while("Gameboy powered") 
    { 
        uint opcode = read_memory(program_counter); 
        do_instruction(opcode);
        program_counter++;
   }
}
```
# Système de la Game Boy
 Tout d'abord un rappel sur les caractéristiques techniques de la Game Boy. Cette console portable comporte : 

- Un **processeur** (CPU) 8bits et similaire au Z80 cadencé à 4.194304MHz comportant un bos de données de 8bits donc les opération seront codées sur 8 bits et un bus d'adresse à 16bits cela signifie que .
- De la **mémoire volatile** (RAM) de 8ko capable de stocker des données. Elle s'efface lorsque le programme s'arrête.
- De la **mémoire vidéo** (VRAM) de 8ko similaire à la RAM, la VRAM stocke les données d'affichage.
- Un **processeur graphique** (GPU) intégré au CPU, permet d'envoyer à l'écran les données de la VRAM.
- Des **entrées et sorties** (I/O) sont les moyens d'interaction avec la Gameboy, on y retrouve les boutons, le port infrarouge et le port link.
- Un **générateur de son** (APU) également intégré au CPU, il peut jouer 4 sons différents à la fois grâce à ses canaux.

Ci-dessous un diagramme en bloc de l'architecture de la console afin de se donner une idée de l'interaction entre les composants.

<img src="http://3.bp.blogspot.com/-mN6lAoIbO10/Ut_UrDUCCMI/AAAAAAAAACg/8Tgh_t452xU/s1600/cpu_block.png" width="500">


## Le Processeur
### Bases
Le processeur de notre gameboy sera la base de notre émulateur. Le processeur est en effet le "chef d'orchestre" : c'est lui qui va lire la liste des **instructions** et qui va interagir avec les autres composants. Notre article va donc tout particulièrement détailler le fonctionnement de celui -ci.

Le processeur de la Game Boy est très similaire au 8080 de Intel. Un CPU possède des registres et un jeu d'instructions lui permettant de réaliser des opérations simples. Chacune de ces opérations est encodée pour la plupart sur 8bits (certaines le sont sur 16 bits) et sont lues une par une par le processeur. Le fonctionnement du CPU est simple : la première étape est de lire l'opération, ensuite il l'exécute et passe à la suivante. Nous pouvons faire correspondre chacune de ces étapes au code fourni au chapitre précédent : 
```c
//Cycle du CPU
void execute(void)
{
    //Initialisation de la "tête de lecture"
    uint program_counter = 0;

    while("Gameboy powered") 
    { 
        //Etape 1 : Lecture de l'opération
        uint opcode = read_memory(program_counter); 

        //Etape 2 : éxecution de l'opération
        do_instruction(opcode); 

        //Etape 3 : passage à l'opération suivante
        program_counter++;
   }
}
```

Afin de faire le parallèle avec le language assembleur, les **mnémoniques** sont simplement la réprésentation en language humainement compréhensible des **opérations** effectuées par le processeur à chaque **cycle**. Il existe d'ailleurs un langage assembleur propre à ce processeur. Cependant, ce langage est la propriété de Nintendo ! Il reste cependant facile à trouver sur internet : des communautés de passionnés l'ont percé à jour.


### Les registres
Les registres du processeur sont des espaces mémoire utilisées par le processeur lors de l'éxecution des opérations. Ils sont au nombre de 10  au total . On compte 8 registres de 8bits qui sont **A, B, C, D, E, H, L et F** (F étant un registre spécial). Il est également possible de combiner ces registres afin d'obtenir des registres de 16bits. Cependant, seules certaines combinaisons sont possibles : **AF, BC, DE, HL**.

 
Il existe également deux registres de 16bits **SP et PC**. SP est le **stack pointer** et est un pointeur d'adresse. Il pointe sur le le haut de la stack (pile). Lorsqu'un élément est ajouté ou retiré de la pile, le stack pointer est incrémenté ou décrémenté afin de pointer sur la prochaine adresse disponible. PC est le **program counter**, la "tête de lecture" : c'est un pointeur d'adresse sur la prochaine instruction.

Enfin, le registre F (FLAGS) est un registre qui est utilisé pour stocker des informations sur les opérations effectuées. Les 4 bits de poids forts sont utilisés par les flags : 
- le bit de poids 7 pour le flag Z. Ce bit est à 1 lorsque le résultat de l'opération est égal à 0.
- le bit de poids 6 pour le flag N. Ce bit prend la valeur du bit de poids le plus fort du résultat. Il correspond au signe de celui ci. 
- le bit de poids 5 pour le flag H. Ce bit représente la demi retenue et vaut 1 lorsqu'il y a une retenue du bit 3 au bit 4.
- le bit de poids 4 pour le flag C. Ce bit représente la retenue et vaut 1 lorsqu'il y a un dépassement lors de l'opération (par exemple $FF + $01)

Une représentation du registre F.
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| Z | N | H | C | 0 | 0 | 0 | 0 |

### Les instructions
Les instructions sont la représentation humainement compréhensible des opérations effectuées par le processeur. Celles ci sont encodées sur 8 ou 16 bits et ce chiffre est appelé **opcode**. Ces bits indiquent l'opération que le processeur doit effectuer (chargement de registre, arithmétique, opérations sur les bits, etc). Un opcode peut également contenir des informations concernant les paramètres de l'opération (opérandes), par ex. les registres qui seront utilisés / affectés par l'opération.

Il existe 7 grandes familles d'opcodes utilisées par le processeur de la Game Boy : 
- Les MISC (minimal instruction set computer) et les instructions de contrôle (NOP, STOP).
- Les appels et les sauts (JP, RET).
- Les chargements / stockage / déplacement des valeurs des registres sur 8 bits (LD C, B).
- Les chargements / stockage / déplacement des valeurs des registres sur 16 bits (LD SP, HL).
- Les opération arithmétiques, logiques sur 8 bits (ADD A, E).
- Les opération arithmétiques, logiques sur 16 bits (ADD HL, BC).
- Les shifts et rotations sur 8 bits (SWAP B).

Reprenons le code et appliquons le à un opcode simple pour comprendre comment les instructions sont traitées. Pour cet exemple, le cas de ADD A, B ayant pour opcode 0x80. ADD A, B ajoute le contenu du registre B dans le registre A et stocke le résultat dans A.

```c
//Traitement des opcodes, ici opcode = 0x80
void do_instruction(uint opcode)
{
    switch(opcode)
    {
        . //Autres opcodes
        .
        .
        case 0x80:
            registre[A] = registre[A] + registre[B];
            break;
        .
        .
        .
    }
}
``` 
### Les interruptions
Le processeur n'a qu'un seul coeur, les interruption de process ont donc été utiles afin d'écrire des jeux avec un code plus efficace et règle de nombreux problèmes liés à l'impossibilité de faire plusieurs threads. Ces interruption ne sont pas obligatoires pour un programmeur de jeu mais sont très utiles. Il n'est pas possible de déclencher plusieurs interruptions à la fois et dans le cas échéant, l'émulateur doit prendre en compte le premier signal uniquement. La Game Boy a 5 types d'intteruptions : 

| Nom    | Cause                            | Appel |
|--------|----------------------------------|-------|
| VBLANK | Rafaichissement de l'écran       | 0x40  |
| LCDC   | Changmt mode controlleur LCD     | 0x48  |
| SERIAL | Transfert en serial              | 0x50  |
| TIMER  | Transfert en Serial              | 0x58  |
| HiToLo | Utilisateur appuie sur un bouton | 0x60  |

Le VBLANK est utile pour changer le contenu de la VRAM entre 2 frames. LCDC est utile pour le changement de mode du controlleur LDC. SERIAL est utile pour les échanges en serial entre deux Game Boy. TIMER est utile pour se déclencher à iune intervalle de temps précise. HiToLo permet d'interrompre le process lorsque le joueur appuie sur une touche. Cela permet de rendre le jeu plus réactif face à l'action d'un utilisateur.

Ci dessous une timeline représentant le fonctionnement des interruptions : 

<img src="https://miro.medium.com/max/2316/1*zpUjUWsHzX8OdUNSzxKRZg.png" width="500">


## La mémoire

### Répartition générale de la mémoire
Chaque pan de mémoire physique (RAM) correspond à un espace d'adressage précis. En voici la représentation générale : 

| Usage                     | Start   | End    | Description                                     |
|---------------------------|---------|--------|-------------------------------------------------|
| 16kB ROM bank #0          | 0x0000  | 0x3FFF | Fourni par la cartouche de jeu                  |
| 16kB Switchable ROM bank  | 0x4000  | 0x7FFF | Fourni par la cartouche de jeu                  |
| 8kB Video RAM             | 0x8000  | 0x9FFF | Mémoire vidéo                                   |
| 8kB Switchable RAM bank   | 0xA000  | 0xBFFF | Fourni dans la cartouche de jeu                 |
| 8kB Internal Work RAM     | 0xC000  | 0xCFFF | Stack                                           |
| Echo of 8kB Internal RAM  | 0xE000  | 0xFDFF | Mirroir de la RAM                               |
| Object Attribute Memory   | 0xFE00  | 0xFE9F | Espace mémoire réservé aux     Sprites          |
| Empty space               | 0xFEA0  | 0xFEFF |                                                 |
| I/O Ports                 | 0xFF00  | 0xFF7F | Data I/O                                        |
| Internal RAM              | 0xFF80  | 0xFFFE | High RAM (HRAM)                                 |
| Interrupt Enable Register | 0xFFFF  | 0xFFFF |                                                 |

Ici, les parties que nous détaillerons seront la video RAM, les ROM et RAM banks la stack, et I/O ports. Voici une explication courte pour le reste :

- Le **Mirroir de la WRAM** est tout simplement un pan de la mémoire identique à la RAM. Pour se faire une idée simple, si on écrit quelque chose à l'adresse $C123, on retrouvera exactement les mêmes valeurs à l'adresse $E123 etc. Il est recommandé de manière générale de ne pas toucher à cette partie de la mémoire.

- L'**Espace réservé aux sprites** sont une forme d'extension de la mémoire vidéo. Nous verrons plus tard en détail ce que sont les sprites.

- La **HRAM** est une mémoire interne au CPU. Elle peut être accédée grâce à des instructions en particuler (LDH). Ces instructions font 2 bytes au lieu de 3 bytes rendant l'accès plus rapide.

- L'**Interrupt Enable Register** est un FLAG de 1 byte (similaire au reistre F). Quand il est set à 1, le système autorise les interruptions. Autrement, celles ci seront ignorées.


<div style="page-break-after: always;"></div>




### Video RAM

#### Le système de tiles
Lorsque qu'un jeu veut afficher quelque chose à l'écran, les données doivent être chargées depuis la cartouche de jeu. Afin d'économiser un maximum de mémoire et accélérer le processus, nintendo a prévu un système de **briques**. Le principe est simple : l'affichage de l'écran LCD de la Game Boy est en 2D et est construit grâce aux tiles. Les tiles sont des blocs de 8*8 pixels réprésentées grâce au système de bitmap). Le tiles sont stockées sous forme de **tiles-block** de pièces **uniques** (cf tileset ci-dessous).


<img src="https://eldred.fr/gb-asm-tutorial/img/cloud_tiles.png" width="350">

Ces tiles sont "assemblées" en ce qu'on appelle une **tilemap** réprésentant l'image désirée (cf tilemap ci-dessous).

<img src="https://eldred.fr/gb-asm-tutorial/img/cloud_tilemap.png" width="500">

Ce système de tilemap permet de supprimer les répétions et stocker l'image sous une forme optimisée et donc par extension, réduire l'espace mémoire utilisé (VRAM / Stack) et le temps de chargement (CPU).

#### Le système de layers

L'affichage est géré sous forme de couches appelées **layers**. On en retrouve 3 :

- Le background: C'est une surface de 256*256 pixels (soit 32\*32 tiles) qui possède la plus basse priorité, elle représentera le fond de l'écran, tout le reste sera affiché par dessus. Puisqu'il est plus grand que la taille de l'écran, il peut est utilisé pour faire des défilements. Le background est infini: les bords sont bouclés. Si on arrive à l'un de ses bords, le bord opposé est affiché. Il n'y a pas de pixels transparents sur le background.

- La window: Comme le background, c'est également une surface de 256*256 pixels qui peut être scrollée, mais avec une priorité plus haute et pas de bouclage des bords. Il n'y a pas non plus de pixels transparents.

- Les sprites: Ce sont des objets de 8\*8 ou 8\*16 pixels (1 ou 2 tiles), qui peuvent être déplacés n'importe où dans l'espace virtuel de 256\*256 pixels (donc hors de l'affichage visible). Ils ont la plus haute priorité. Il peut y en avoir maximum 40, et 10 sur la même ligne horizontale (limitation technique). Les pixels ayant la couleur 0 sont transparents. Leur tilemap est stockée dans L'**Object Attribute Memory**



### Stack 
Le CPU est capable de manipuler la stack. La stack (autrement appelé le tas) est une manière de stocker des données. Cette stack étant de type LIFO (Last In First Out), il y a deux façons d'interagir avec la stack : on peut **empiler** de la data ou la **dépiler**. Lorsqu'on empile une valeur, elle est écrite à l'emplacement pointé par SP et SP est décrémenté. Lorsqu'on dépile une valeur, l'adresse est incrémentée et la valeur est relue. Notez cependant que dépiler n'efface pas la valeur dans la pile. Il est également possible de "remplir" la stack et d'aller écrire dans la mémoire vidéo ! Mais cela est considéré comme des bugs et il est préférable d'éviter ce genre de pratiques.

La stack est utile lors des interruptions. Les interruptions sont des signaux envoyés au CPU afin de suspendre sa tâche (par exemple il y en a un à chque rafraichissement d'écran). Afin de sauvegarder les valeurs des registres, ils sont tous empilés sur la stack le temps du traitement de l'interruption, puis, seront dépilés et restaurés.

# Et le code dans tout ça ?

## Représentation de la structure

En premier lieu il s'agit de définir la structure de la gameboy et de comment elle sera représentée.

```c
typedef struct gameboy
{
    uint8_t V[9]; // 8 bits registers x9
    uint16_t SP; // Stack pointer (0x000 to 0xFFF)
    uint16_t PC; // Program counter (0x000 to 0xFFF)

    uint8_t *internal_memory; // 8kB memory
    uint8_t *screen; // 23040 pixel screen (160*144p)
    uint8_t *key_flags; // Keypad
} gameboy;

```
## Initialisation

L'étape suivante sera d'écrire une fonction qui instancie les différents composants ainsi qu'une qui libère la mémoire si vous faites du C.

```c
gameboy *init_gameboy(void)
{
    //Chip memory allocation
    gameboy *gameboy = malloc(sizeof(gameboy)); // init gameboy object
    if (gameboy == NULL)
    {
        fprintf(stderr, "Couldn't init gameboy\n");
        return NULL;
    }

    //Memory allocation
    gameboy->internal_memory = calloc(8192 * sizeof(uint8_t), 1); // init memory
    if (gameboy->internal_memory == NULL)
    {
        fprintf(stderr, "Couldn't init memory\n");
        return NULL;
    }

    //Screen allocation
    gameboy->screen = calloc(23040 * sizeof(uint8_t), 1); // init screen
    if (gameboy->screen == NULL)
    {
        fprintf(stderr, "Couldn't init display\n");
        return NULL;
    }

    //Key_flags allocation
    gameboy->key_flags = calloc(16 * sizeof(uint8_t), 1);
    if (gameboy->key_flags == NULL)
    {
        fprintf(stderr, "Couldn't init key_flags\n");
        return NULL;
    }

    //Set registers
    for (size_t i = 0; i < 9; i++)
    {
        gameboy->V[i] = 0;
    }

    gameboy->SP = 0; // set stack pointer
    gameboy->PC = 0; // set program counter
    return gameboy;
}

void free_gameboy(gameboy *gameboy)
{
    free(gameboy->internal_memory);
    free(gameboy->screen);
    free(gameboy->key_flags);
    free(gameboy)
}
```
## Emulation

Enfin on reprend la partie spécifiée plus haut pour l'émulation : 
```c
//Ecriture sur la RAM
void write_memory(uint address, uint value)
{
    Memory[address] = value;
}

//Lecture sur la RAM
void read_memory(uint address)
{
    return Memory[address];
}


//Traitement des opcodes, ici opcode = 0x80
void do_instruction(uint opcode)
{
    switch(opcode)
    {
        . //Autres opcodes
        .
        .
        case 0x80:
            registre[A] = registre[A] + registre[B];
            break;
        .
        .
        .
    }
}

//Cycle du CPU
void execute(void)
{
    //Initialisation de la "tête de lecture"
    uint program_counter = 0;

    while("Gameboy powered") 
    { 
        //Etape 1 : Lecture de l'opération
        uint opcode = read_memory(program_counter); 

        //Etape 2 : éxecution de l'opération
        do_instruction(opcode); 

        //Etape 3 : passage à l'opération suivante
        program_counter++;
   }
}
```

# Conclusion
Il reste bien évidemment des parties à implémenter (un affichage et un détecteur d'I/O par exemple), des tests à écrire (n'oubliez pas la TDD !). Cependant, le fonctionnement général d'un émulateur est résumé et les spécification du fonctionnement de la Game Boy est détaillé. Un langage de bas niveau comme l'assembleur ou le C est conseillé pour écrire ce genre d'émulateurs. 

# Sources

[PyBoy](https://github.com/Baekalfen/PyBoy/blob/master/PyBoy.pdf)

[GameBoy Instructions Set](https://www.pastraiser.com/cpu/gameboy/gameboy_opcodes.html)

[Game Boy Programming Manual](https://archive.org/details/GameBoyProgManVer1.1/mode/2up)

[Game Boy Project](http://marc.rawer.de/Gameboy/Docs/GBProject.pdf)

[Game Boy CPU Manual](http://marc.rawer.de/Gameboy/Docs/GBCPUman.pdf)

[Furrtek GBASM](http://furrtek.free.fr/?a=gbasm)