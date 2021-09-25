# Les bases de l'émulation Game Boy

# Sommaire 
- Intro
- Principes
- Système de la Game Boy
    - Le processeur
        - Bases
        - Les registres
        - Les instructions
        - Les interruptions
    - La mémoire
        - Répartition générale de la mémoire
        - Vidéo RAM
        	- Le système de tiles
            - Le système de layers
        - Memory Bank Controller
        - La Stack
    - Les registres I/O
- Et le code dans tout ça ?
    - Représentation de la structure
    - Initialisation
    - Emulation
- Conclusion
- Sources
    
<div style="page-break-after: always;"></div>

## Améliorations apportées par la nouvelle version
Merci à tous pour vos commentaires constructifs ! Suite à cela voilà un petit récap de ce qui a été modifié :

- Les typos / fautes (Au maximum j'espère)
- Amélioration de la présentation 
- Ajout de quelques images pour alléger la lecture
- Partie sur la VRAM détaillée
- Nouvelle partie sur les ports I/O
- Explications sur la partie "switchable" des ROMS
- Conclusion revue
    
Je suis consciente que cet article est assez long et fourni en détails, j'ai mis en gras les mots clés afin de faciliter la lecture et soulever les points importants ! 

<div style="page-break-after: always;"></div>

# Intro
Un émulateur est un programme informatique permettant à un système **hôte** d'imiter un autre système appelé **invité**. L'émulation est plus souvent logicielle mais peut être aussi éléctronique. L'émulation a un large champ d'application, en voici une liste non-exhaustive : 
- Les **émulateurs de terminaux** sont des logiciels permettant d'émuler et utiliser plusieurs terminaux sur un seul moniteur d'ordinateur. [[Wikipédia]](https://fr.wikipedia.org/wiki/%C3%89mulateur_de_terminal). 
- Les **machines virtuelles** sont des environnements virtuels, fonctionnant de la même manière qu'un système informatique possédant un processeur, une mémoire, espace de stockage etc, créées sur un matériel physique (machine hôte). L'**hyperviseur** est un logiciel qui permet de d'isoler le système d'exploitation ainsi que ses ressources. 
- L'impression (beaucoup d'imprimantes émulent celles de la marque HP afin d'être compatibles avec de nombreux logiciels faits pour les HP-LaserJet)
- **Tests** logiciels et matériels (émulateurs in-circuit permettant de debugger les logiciels en embarqué en remplaçant le microprocesseur)
- L'émulation de **jeux et consoles** et plus particulièrement de la gameboy qui est ici, le sujet de l'article.

# Principes
Afin d'émuler correctement une machine, il est important de connaitre les **caractéristiques** et le fonctionnement de la console, ici la Gameboy afin de pouvoir adapter son système de fonctionnement sur une autre machine.

Ainsi on retrouve comme composants principaux : 
- Un **processeur** (CPU)
- De la **mémoire volatile** (RAM)
- De la **mémoire vidéo** (VRAM)
- Un **processeur graphique** (GPU)
- Des **entrées et sorties** (I/O)
- Un **générateur de son** (APU)

Les aspects techniques de chacun des composants seront détaillés plus tard dans l'article. 

Le programme éxécuté est un fichier binaire stocké dans une mémoire morte (ROM). Cette **ROM** est physiquement la cartouche de jeu. Cette ROM est en fait une suite d'**opcodes**. Les opcodes sont des "operations code" représentés par plusieurs bits (8 dans le cas de notre console) et correspondent à une opération effectuée par le processeur.

<div style="page-break-after: always;"></div>

Un émulateur doit être **modulaire** : chaque module doit correspondre à un sous-système de la machine. Une bonne pratique est de séparer les module qui émulent le CPU, la mémoire et les input/output. De manière plus générale, voici la structure de base de notre émulateur : 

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
    program_counter++; //Parfois le program counter ne s'incrémente pas donc cette ligne n'est pas toujours présente.
}

//Cycle du CPU
void execute(void)
{
    uint program_counter = 0;
    while("Gameboy powered") 
    { 
        uint opcode = read_memory(program_counter); 
        do_instruction(opcode);
   }
}
```

<div style="page-break-after: always;"></div>

# Système de la Game Boy
 Tout d'abord un rappel sur les caractéristiques techniques de la Game Boy. Cette console portable comporte : 

- Un **processeur** (CPU) 8bits et similaire au Z80 cadencé à 4.194304MHz comportant un bus de données de 8bits donc les opération seront codées sur 8 bits et un bus d'adresse à 16bits cela signifie que le cpu peut adresser jusqu’à 0xFFFFFFFFFFFFFFFF. Au delà, il n'e pourra pas accéder à cet espace.
- De la **mémoire volatile** (RAM) de 8ko capable de stocker des données. Elle s'efface lorsque le programme s'arrête.
- De la **mémoire vidéo** (VRAM) de 8ko similaire à la RAM, la VRAM stocke les données d'affichage.
- Un **processeur graphique** (GPU) intégré au CPU, permet d'envoyer à l'écran les données de la VRAM.
- Des **entrées et sorties** (I/O) sont les moyens d'interaction avec la Gameboy, on y retrouve les boutons, le port infrarouge et le port link.
- Un **générateur de son** (APU) également intégré au CPU, il peut jouer 4 sons différents à la fois grâce à ses canaux.

Ci-dessous un diagramme en bloc de l'architecture de la console afin de se donner une idée de l'interaction entre les composants.

<img src="http://3.bp.blogspot.com/-mN6lAoIbO10/Ut_UrDUCCMI/AAAAAAAAACg/8Tgh_t452xU/s1600/cpu_block.png" width="300">


<div style="page-break-after: always;"></div>


## Le Processeur
### Bases
Le processeur de notre gameboy sera la base de notre émulateur. Le processeur est en effet le "chef d'orchestre" : c'est lui qui va lire la liste des **instructions** et qui va interagir avec les autres composants. Notre article va donc tout particulièrement détailler le fonctionnement de celui -ci.

Le processeur de la Game Boy est très similaire au 8080 de Intel. Un CPU possède des **registres** et un **jeu d'instructions** lui permettant de réaliser des opérations simples. Chacune de ces opérations est encodée pour la plupart sur 8bits (certaines le sont sur 16 bits) et sont lues une par une par le processeur. Le fonctionnement du CPU est simple : la première étape est de **lire l'opération**, ensuite il l'**exécute** et **passe à la suivante**. Nous pouvons faire correspondre chacune de ces étapes au code fourni au chapitre précédent : 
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

        //passage à l'opération suivante. 
        // Notez que l'incrémentation du PC (Program Counter) se fait à l'intérieur de do_instruction()
   }
}
```

Afin de faire le parallèle avec le language assembleur, les **mnémoniques** sont simplement la réprésentation en language humainement compréhensible des **opérations** effectuées par le processeur à chaque **cycle**. Il existe d'ailleurs un langage assembleur propre à ce processeur. Cependant, ce langage est la propriété de Nintendo ! Il reste cependant facile à trouver sur internet : des communautés de passionnés l'ont percé à jour.

<div style="page-break-after: always;"></div>

### Les registres
Les registres du processeur sont des **espaces mémoire** utilisées par le processeur lors de l'éxecution des opérations. Ils sont au nombre de 10  au total . On compte 8 registres de 8bits qui sont **A, B, C, D, E, H, L et F** (F étant un registre spécial). Il est également possible de combiner ces registres afin d'obtenir des registres de 16bits. Cependant, seules certaines combinaisons sont possibles : **AF, BC, DE, HL**.

 
Il existe également deux registres de 16bits **SP et PC**. SP est le **stack pointer** et est un **pointeur d'adresse** (en gros il stocke une addresse dans sa case mémoire). Il pointe sur le le haut de la stack (pile). Lorsqu'un élément est ajouté ou retiré de la pile, le stack pointer est incrémenté ou décrémenté afin de pointer sur la prochaine adresse disponible. PC est le **program counter**, la **"tête de lecture"** : c'est un pointeur d'adresse sur la **prochaine instruction**.

Enfin, le **registre F** (FLAGS) est un registre qui est utilisé pour stocker des informations sur les opérations effectuées. Les 4 bits de poids forts sont utilisés par les flags : 
- le bit de poids 7 pour le flag Z. Ce bit est à 1 lorsque le résultat de l'opération est **égal à 0**.
- le bit de poids 6 pour le flag N. Ce bit prend la valeur du bit de poids le plus fort du résultat. Il correspond au **signe** de celui ci. 
- le bit de poids 5 pour le flag H. Ce bit représente la **demi retenue** et vaut 1 lorsqu'il y a une retenue du bit 3 au bit 4.
- le bit de poids 4 pour le flag C. Ce bit représente la **retenue** et vaut 1 lorsqu'il y a un dépassement lors de l'opération (par exemple $FF + $01)

Une représentation du registre F.
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| Z | N | H | C | 0 | 0 | 0 | 0 |

<div style="page-break-after: always;"></div>

### Les instructions
Les instructions sont la représentation humainement compréhensible des opérations effectuées par le processeur. Celles ci sont encodées sur 8 ou 16 bits et ce chiffre est appelé **opcode**. Ces bits indiquent l'**opération** que le processeur doit effectuer (chargement de registre, arithmétique, opérations sur les bits, etc). Un opcode peut également contenir des **informations** concernant les paramètres de l'opération (opérandes), par ex. les registres qui seront utilisés / affectés par l'opération.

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

<div style="page-break-after: always;"></div>

### Les interruptions
Le processeur n'a qu'un seul coeur, les **interruptions de process** ont donc été utiles afin d'écrire des jeux avec un code plus efficace et règle de nombreux problèmes liés à l'impossibilité de faire plusieurs **threads**. Ces interruptions ne sont **pas obligatoires** pour un programmeur de jeu mais sont très **utiles**. Il n'est pas possible de déclencher plusieurs interruptions à la fois et dans le cas échéant, l'émulateur doit prendre en compte le **premier signal uniquement**. La Game Boy a 5 types d'intteruptions : 

| Nom    | Cause                            | Appel |
|--------|----------------------------------|-------|
| VBLANK | Rafaichissement de l'écran       | 0x40  |
| LCDC   | Changmt mode controlleur LCD     | 0x48  |
| SERIAL | Transfert en serial              | 0x50  |
| TIMER  | Transfert en Serial              | 0x58  |
| HiToLo | Utilisateur appuie sur un bouton | 0x60  |

Le VBLANK est utile pour **changer le contenu de la VRAM** entre 2 frames. LCDC est utile pour le changement de mode du **controlleur LDC** (abordé plus tard). SERIAL est utile pour les **échanges en serial** (protocole de communication)  entre deux Game Boy. TIMER est utile pour se **déclencher** à un intervalle de temps précis. HiToLo permet d'interrompre le process lorsque le joueur **appuie sur une touche**. Cela permet de rendre le jeu plus réactif face à l'action d'un utilisateur.

Ci dessous une timeline représentant le fonctionnement des interruptions : 

<img src="https://miro.medium.com/max/2316/1*zpUjUWsHzX8OdUNSzxKRZg.png" width="300">

<div style="page-break-after: always;"></div>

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
Lorsque qu'un jeu veut afficher quelque chose à l'écran, les données doivent être chargées depuis la cartouche de jeu. Afin d'économiser un maximum de mémoire et accélérer le processus, nintendo a prévu un système de **briques**. Le principe est simple : l'affichage de l'écran LCD de la Game Boy est en 2D et est construit grâce aux tiles. Les tiles sont des blocs de 8*8 pixels réprésentées grâce au système de bitmap). Le tiles sont stockées sous forme de **tiles-block** de pièces **uniques** *(cf tilebloc ci-dessous)*.


<img src="https://flozz.github.io/img2gb/_images/tileset.png" width="150">

Ces tiles sont "assemblées" en ce qu'on appelle une **tilemap** réprésentant l'image désirée *(cf tilemap ci-dessous)*.

<img src="https://flozz.github.io/img2gb/_images/img.png" width="300">

Ce système de tilemap permet de supprimer les répétions et stocker l'image sous une forme optimisée et donc par extension, réduire l'espace mémoire utilisé (VRAM / Stack) et le temps de chargement (CPU).

#### Le système de layers

L'affichage est géré sous forme de couches appelées **layers**. On en retrouve 3 :

- Le background: C'est une surface de 256*256 pixels (soit 32\*32 tiles) qui possède la plus basse priorité, elle représentera le fond de l'écran, tout le reste sera affiché par dessus. Puisqu'il est plus grand que la taille de l'écran, il peut est utilisé pour faire des défilements. Le background est infini: les bords sont bouclés. Si on arrive à l'un de ses bords, le bord opposé est affiché. Il n'y a pas de pixels transparents sur le background.

- La window: Comme le background, c'est également une surface de 256*256 pixels qui peut être scrollée, mais avec une priorité plus haute et pas de bouclage des bords. Il n'y a pas non plus de pixels transparents.

- Les sprites: Ce sont des objets de 8\*8 ou 8\*16 pixels (1 ou 2 tiles), qui peuvent être déplacés n'importe où dans l'espace virtuel de 256\*256 pixels (donc hors de l'affichage visible). Ils ont la plus haute priorité. Il peut y en avoir maximum 40, et 10 sur la même ligne horizontale (limitation technique). Les pixels ayant la couleur 0 sont transparents. Leur tilemap est stockée dans L'**Object Attribute Memory**

<div style="page-break-after: always;"></div>

### Memory Bank Controller

Comme expliqué plus haut, le processeur a un bus d'adresse de 16 bits (ce qui est limité dans un espace d'adressage). La console est considiérée comme "entière" lorsque la cartouche de jeu est reliée au système. Nintendo a choisi de faire fonctionner sa mémoire en "fractionnant" en **banques** les ROM afin d'augmenter la quantité de mémoire accessible : l'espace entre 0x4000 et 0x7FFF est une "switchable ROM bank". 

Voici un exemple simple : notre CPU veut lire les données d'un jeu ayant 4 banques disponibles. La première banque sera disponible entre l'adresse 0x0000 et 0x3FFF. Les trois autres banques pourront **interchanger leur place** selon les besoins du jeu. La banque selectionnée sera lisible à l'emplacement "switchable ROM Bank" entre 0x4000 et 0x7FFF. Cette mécanique de switch est gérée par le **Memory Bank Controller** aka MBC.

[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcblpbQmFuayAjMF0gLS0-IEUoQ1BVKVxuQVtCYW5rICMxXSAtLT4gQntNQkN9XG5DW0JhbmsgIzJdIC0tPiBCXG5EW0JhbmsgIzRdIC0tPiBCXG5CIC0tPiBFXG5zdHlsZSBFIGZpbGw6IzVBQzE4RVxuc3R5bGUgQiBmaWxsOiM1QUMxOEVcbnN0eWxlIEEgZmlsbDogI0ZGQzMwMFxuc3R5bGUgQyBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgRCBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgWiBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgQSBzdHJva2U6YmxhY2tcbnN0eWxlIEIgc3Ryb2tlOmJsYWNrXG5zdHlsZSBDIHN0cm9rZTpibGFja1xuc3R5bGUgRCBzdHJva2U6YmxhY2tcbnN0eWxlIEUgc3Ryb2tlOmJsYWNrXG5zdHlsZSBaIHN0cm9rZTpibGFjayIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblpbQmFuayAjMF0gLS0-IEUoQ1BVKVxuQVtCYW5rICMxXSAtLT4gQntNQkN9XG5DW0JhbmsgIzJdIC0tPiBCXG5EW0JhbmsgIzRdIC0tPiBCXG5CIC0tPiBFXG5zdHlsZSBFIGZpbGw6IzVBQzE4RVxuc3R5bGUgQiBmaWxsOiM1QUMxOEVcbnN0eWxlIEEgZmlsbDogI0ZGQzMwMFxuc3R5bGUgQyBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgRCBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgWiBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgQSBzdHJva2U6YmxhY2tcbnN0eWxlIEIgc3Ryb2tlOmJsYWNrXG5zdHlsZSBDIHN0cm9rZTpibGFja1xuc3R5bGUgRCBzdHJva2U6YmxhY2tcbnN0eWxlIEUgc3Ryb2tlOmJsYWNrXG5zdHlsZSBaIHN0cm9rZTpibGFjayIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)

Le MBC est situé sur la cartouche (et non sur la Game Boy) et il en existe plusieurs types :

- **MBC1** pour les ROM de 2MB max (125 banques) et/ou 32kB de RAM supplémentaire, le premier à avoir existé.
- **MBC2** pour les ROM de 256Kb (16 banques) et avec 512\*4 bits de RAM. Celui ci n'a pas de RAM externe mais 4 petites RAM intégrées.
- **MBC3** pour les ROM de 2MB max (125 banques) et 64kB de RAM supplémentaire. Il contient également une petite horloge en temps réel capable de fonctionner même quand la Game Boy est éteinte.

Certaines cartouches ne nécéssitent pas de MBC car le jeu fait moins de 32Kb.
Dans le contexte de notre émulateur le MBC n'a en théorie besoin que de fonctions pour "lire" la ROM car elles sont des **Read Only Memory**. Pour la RAM, des fonctions permettant l'écriture hors initalisation seront nécessaires.

<div style="page-break-after: always;"></div>

### Stack 
Le CPU est capable de manipuler la stack. La stack (autrement appelé le tas) est unespace d'adressage où stocker des données. Cette stack étant de type LIFO (Last In First Out), il y a deux façons d'interagir avec la stack : on peut **empiler** de la data ou la **dépiler**. Lorsqu'on **empile** une valeur, elle est **écrite à l'emplacement pointé par SP** et SP est **décrémenté**. Lorsqu'on **dépile** une valeur, **l'adresse est incrémentée et la valeur est relue**. Notez cependant que dépiler n'efface pas la valeur dans la pile. Il est également possible de "remplir" la stack et d'aller écrire dans la mémoire vidéo ! Mais cela est considéré comme des bugs et il est préférable d'éviter ce genre de pratiques.

La stack est utile lors des **interruptions**. Les interruptions sont des signaux envoyés au CPU afin de suspendre sa tâche (cf plus haut). Afin de sauvegarder les valeurs des registres, ils sont tous empilés sur la stack le temps du traitement de l'interruption, puis, seront dépilés et restaurés.

## Les registres I/O

Afin d'avoir quelque part en mémoire des informations sur les interactions avec l'utilisateur, les **registres I/O** sont utilisés (I/O pour input/output). Similaires aux registres classiques vus plus haut, les registres I/O sont simplement **un emplacement de 1 byte ou plus** dans la mémoire. Si leur **contenu vaut 1**, cela signifie que l'entrée ou la sortie correspondante est **utilisée** ! Les registres plus grands sont généralement utilisés pour **stocker** des informations. 

### Le joypad
L'état des boutons est stocké sur **1 byte (8 bits)** à l'adresse 0xFF00. Les bits 4 et 5 permettent de déterminer si les flèches directionnelles ou les "keys" sont utilisées. 

| Bit   | 0                | 1               | 2           | 3            | 4                | 5           | 6      | 7      |
|-------|------------------|-----------------|-------------|--------------|------------------|-------------|--------|--------|
| Input | Right / Bouton A | Left / Bouton B | Up / Select | Down / Start | Select Direction | Select Keys | Unused | Unused |

Par exemple, si le joueur appuie sur le bouton B et la flèche du haut, alors notre bit d'état ressemblera à ça :

| Bit   | 0 | 1 | 2 | 3 | 4 | 5 | 6      | 7      |
|-------|---|---|---|---|---|---|--------|--------|
| Input | 0 | 1 | 0 | 0 | 1 | 1 | Unused | Unused |


<div style="page-break-after: always;"></div>

# Et le code dans tout ça ?

## Représentation de la structure

En premier lieu il s'agit de définir la structure de la gameboy, des MCB et de comment elles seront représentées.

```c
typedef struct gameboy
{
    uint8_t V[9]; // 8 bits registers x9
    uint16_t SP; // Stack pointer (0x000 to 0xFFF)
    uint16_t PC; // Program counter (0x000 to 0xFFF)
    union {
    	int none;
        mbc_1 *mbc_1;
        mbc_2 *mbc_2;
        mbc_3 *mbc_3;
    } mbc;
    uint8_t *internal_memory; // 8kB memory
    uint8_t *screen; // 23040 pixel screen (160*144p)
    uint8_t *joypad_flags; // Joypad
} gameboy;

typedef struct bank
{
    uint8_t memory[4096]; //Données de la bank
    int index; //index de la bank (utile pour vérifier dans quelle banque on se situe)
} bank;

typedef struct mcb_1
{
    bank rom[125]; //Ensemble des banques switchables de la ROM
    bank ram[4]; //Ensemble des banques RAM (optionnelles)
    int any_ram; //Valeur à 1 si il existe une ram sinon 0
    int current_rom; //indique quelle banque a été récemment utilisée
    int current_ram; //identique à current_rom mais pour la ram
} mcb_1;
//Une structure pour les autres mbc sera similaire ! inutile de l'écrire ici!
```
<div style="page-break-after: always;"></div>

## Initialisation

L'étape suivante sera d'écrire une fonction qui instancie les différents composants ainsi qu'une qui libère la mémoire si vous faites du C.
```c
gameboy *init_gameboy(void)
{
    gameboy *gameboy = malloc(sizeof(gameboy)); // init gameboy object
    if (gameboy == NULL)
    {
        fprintf(stderr, "Couldn't init gameboy\n");
        return NULL;
    }
    gameboy->internal_memory = calloc(8192 * sizeof(uint8_t), 1); // init memory
    if (gameboy->internal_memory == NULL)
    {
        fprintf(stderr, "Couldn't init memory\n");
        return NULL;
    }
    gameboy->screen = calloc(23040 * sizeof(uint8_t), 1); // init screen
    if (gameboy->screen == NULL)
    {
        fprintf(stderr, "Couldn't init display\n");
        return NULL;
    }
    gameboy->joypad_flags = calloc(16 * sizeof(uint8_t), 1); //init key flags
    if (gameboy->key_flags == NULL)
    {
        fprintf(stderr, "Couldn't init key_flags\n");
        return NULL;
    }
    for (size_t i = 0; i < 9; i++) //Init registers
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

```c
//Initalisation du MCB (exemple avec le MCB1)
mcb_1 *init_mcb_1(int is_any_ram)
{
    mcb_1 *mcb = malloc(sizeof(mcb_1)); // init mcb object
    if (mcb == NULL)
    {
        fprintf(stderr, "Couldn't init mcb_1\n");
        return NULL;
    }

    //Bank allocation
    for (size_t i = 0; i < 125; i++)
    {
        mcb->rom[i] = malloc(sizeof(bank));
    }
    
    for (size_t i = 0; i < 4; i++)
    {
        mcb->ram[i] = malloc(sizeof(bank));
    }
	
    mcb->any_ram = is_any_ram;
    mcb->current_rom = 0; // set current rom
    mcb->current_ram = 0; // set current ram
    return mcb;
}
//On oublie pas les free mais je ne les écrirai pas ici.
```
<div style="page-break-after: always;"></div>

## Emulation

Enfin, le code nécessaire pour le MBC :

```c
//------------------------MBC.C------------------------------------
//Set le MBC selon ce qui est écrit dans le header de la cartouche
void set_mbc(gameboy *gameboy)
{
	find_which_mbc()
    gameboy->mbc = init_mbc_X();
}

//Renvoie la banque utilisé actuellement
bank get_current_rom_bank(mbc_1 *mbc)
{
    return mbc->rom[mbc->current_rom];
}

//Renvoie la banque spécifiée
bank get_rom_bank(mbc_1 *mbc, int index)
{
    return mbc->rom[index];
}

//Renvoie l'index de la banque utilisée
int get_current_rom_bank(mcb1 *mcb)
{
    return mcb->current_rom;
}

//Un ensemble de fonctions simmilaires pour la mbc_RAM sont à ajouter

//Ecrit dans la bank de RAM actuellement utilisée
void set_current_ram_bank(mbc_1 *mbc, uint16_t address, uint8_t data)
{
    mbc->ram[mbc->current_ram]->memory[address] = data;
}

//Ecrit dans une banque de RAM en particulier
void get_rom_bank(mbc_1 *mbc, int index, uint16_t address, uint8_t data)
{
    mbc->rom[index]->memory[address] = data;
}

```

<div style="page-break-after: always;"></div>
Enfin on reprend la partie spécifiée plus haut pour le coeur de l'émulation (la partie CPU) :

```c
//---------------------GAMEBOY.C---------------------------------
//Ecriture sur la RAM
void write_stack(gameboy *gameboy, uint address, uint value)
{
    internal_memory[address] = value;
}
//Lecture sur la RAM
void read_stack(gameboy *gameboy, uint address)
{
    return internal_emory[address];
}
//Traitement des opcodes, ici opcode = 0x80
void do_instruction(uint opcode)
{
    switch(opcode)
    {
        . //Autres opcodes
        case 0x80:
            registre[A] = registre[A] + registre[B];
            break;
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
    	if (joypad_pressed) //à détecter avec une lib extérieure comme la SDL
        {
        	mettre_a_jour_le_registre();
        }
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
Il reste bien évidemment des parties à implémenter (un affichage et un détecteur d'I/O par exemple), des tests à écrire (n'oubliez pas la TDD !). Cependant, le fonctionnement général d'un émulateur est résumé et les spécifications du fonctionnement de la Game Boy est détaillé. Un langage de bas niveau comme l'assembleur ou le C est conseillé pour écrire ce genre d'émulateurs. 

Enfin, voilà un petit rappel sur les points abordés :

- Le **CPU** est le chef d'orchestre de la Game Boy. Grâce à son **jeu d'instructions** il sera cabable d'effectuer des actions et faire circuler les données entre chaque composant. Il utilise les **registres** pour éxexcuter ses opérations. Les **interrutions de processus** sont une bonne alternative au multithreading mais ne sont **pas obligatoires**.

- La **mémoire** est séparée en plusieurs **espaces d'adressage** réservés à des utilisations précises.

- La **VRAM** utilise des **tiles** et des **tilemaps** pour stocker les images et réduire **l'espace mémoire** utilisé et réduire les **temps de chargement**.

- Il existe des moyen de d'utiliser plus d'espace mémoire que prévu grâce au système de **banques**

- La **stack** est une **LIFO** utilisée par le CPU pour stocker les données. Elle peut être utile pour les interruptions.

- L'état du **joypad** est stocké dans un registre à l'adresse 0xFF00.

- Des exemples de **code** et réprésentation de structure sont détaillés à la fin de l'article.

<div style="page-break-after: always;"></div>

# Sources

[PanDocs](https://gbdev.io/pandocs)

[PyBoy](https://github.com/Baekalfen/PyBoy/blob/master/PyBoy.pdf)

[GameBoy Instructions Set](https://www.pastraiser.com/cpu/gameboy/gameboy_opcodes.html)

[Game Boy Programming Manual](https://archive.org/details/GameBoyProgManVer1.1/mode/2up)

[Game Boy Project](http://marc.rawer.de/Gameboy/Docs/GBProject.pdf)

[Game Boy CPU Manual](http://marc.rawer.de/Gameboy/Docs/GBCPUman.pdf)

[Game Boy Memory Map](http://blog.alasdairmorrison.com/gameboy-memory-map/)

[ISSOtm's - GB Programming - Display](https://eldred.fr/gb-asm-tutorial/displaying.html)

[Game Boy ROM Bank](https://retrocomputing.stackexchange.com/questions/11732/how-does-the-gameboys-memory-bank-switching-work)

[Furrtek GBASM](http://furrtek.free.fr/?a=gbasm)