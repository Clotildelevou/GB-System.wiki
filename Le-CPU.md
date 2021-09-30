# Bases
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

# Les registres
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
| Z | N | H | C | 0 | 0 | 0 | 0 

# Les interruptions
Le processeur n'a qu'un seul coeur, les **interruptions de process** ont donc été utiles afin d'écrire des jeux avec un code plus efficace et règle de nombreux problèmes liés à l'impossibilité de faire plusieurs **threads**. Ces interruptions ne sont **pas obligatoires** pour un programmeur de jeu mais sont très **utiles**. Il n'est pas possible de déclencher plusieurs interruptions à la fois et dans le cas échéant, l'émulateur doit prendre en compte le **premier signal uniquement**. Ci dessous une timeline représentant le fonctionnement des interruptions : 

<img src="https://miro.medium.com/max/2316/1*zpUjUWsHzX8OdUNSzxKRZg.png" width="300">


Le flag IME permet d'activer ou désactiver les interruptions. Il n'est modifiable que via certaines instructions du CPU.

La Game Boy a 5 types d'interuptions : 

| Nom    | Cause                            | Appel |
|--------|----------------------------------|-------|
| VBLANK | Rafaichissement de l'écran       | 0x40  |
| STAT   | Changmt mode controlleur LCD     | 0x48  |
| TIMER  | Transfert en serial              | 0x50  |
| SERIAL | Transfert en Serial              | 0x58  |
| HiToLo | Utilisateur appuie sur un bouton | 0x60  |

## VBLANK INT 0x40

Le VBLANK est utile pour **changer le contenu de la VRAM** entre 2 frames. Elle est déclenchée environ 60 fois par seconde. Lors de cette interruption, la VRAM (mémoire dédiée à l'affichage) n'est pas utilisée par le controlleur LCD donc le CPU y a accès.

## STAT INT 0x48

L'interruption STAT est utile pour le changement de mode du **controlleur LDC** (abordé plus tard). Elle peut être provoquée par plusieurs sources. Une partie des bits dans un registre (STAT REGISTER de l'écran LCD), lorsqu'ils sont set à 1, provoquent l'interruption. Les bits de cette STAT register correspondent à une source d'interruption : 

```
Bit 6 - LYC=LY STAT Interrupt source         (1=Enable) (Read/Write)
Bit 5 - Mode 2 OAM STAT Interrupt source     (1=Enable) (Read/Write)
Bit 4 - Mode 1 VBlank STAT Interrupt source  (1=Enable) (Read/Write)
Bit 3 - Mode 0 HBlank STAT Interrupt source  (1=Enable) (Read/Write)
Bit 2 - LYC=LY Flag                          (0=Different, 1=Equal) (Read Only)
Bit 1-0 - Mode Flag                          (Mode 0-3, see below) (Read Only)
          0x00: HBlank
          0x01: VBlank
          0x10: Searching OAM
          0x11: Transferring Data to LCD Controller
```

Les bits qui nous intéressent ici sont les bits 2 à 6 : chacun d'eux correspond à un mode de l'interruption STAT. Cette interruption est généralement utilisée par les programmeurs pour le contrôle de l'écran LCD et faire des effets vidéo.

## TIMER INT 0x50

TIMER va se **déclencher** à un intervalle de temps précis : lorsque le compteur de temps TIMA atteint la valeur $FF, le compteur doit se reset et il est nécessaire de lancer une interruption.

## SERIAL INT 0x58

SERIAL est utile pour les **échanges en serial** (protocole de communication)  entre deux Game Boy. C'est un protocole en série classique avec deux signaux entrants et sortants synchronisés sur un signal horloge généré par la Gameboy.

## HiToLo INT 0x60 

HiToLo permet d'interrompre le process lorsque le joueur **appuie sur une touche**. Cela permet d'aider à déterminer quelle touche est pressée par le joueur (Le détail du fonctionnement sera abordé plus tard).

# Les instructions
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

Vous avez [ici](https://meganesulli.com/generate-gb-opcodes/) la liste complète des opcodes existants pour la gameboy.

[⇦ Intro (Prev)](https://github.com/Clotildelevou/gameboy-emulator/wiki/Intro)


[La mémoire (Next) ⇨](https://github.com/Clotildelevou/gameboy-emulator/wiki/La-m%C3%A9moire)