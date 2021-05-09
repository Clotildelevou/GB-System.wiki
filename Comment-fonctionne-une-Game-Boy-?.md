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
### Intro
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

Afin de faire le parallèle avec le language assembleur, les **mnémoniques** sont simplement la réprésentation en language humainement compréhensible des **opérations** effectuées par le processeur à chaque **cycle**.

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
-Les appels et les sauts (JP, RET).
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
## La mémoire

