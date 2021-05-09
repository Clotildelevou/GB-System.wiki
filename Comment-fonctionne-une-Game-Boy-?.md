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
Le processeur de la Game Boy est très similaire au 8080 de Intel. Un CPU possède des registres et un jeu d'instructions lui permettant de réaliser des opérations simples. Chacune de ces opérations est encodée sur 8bits et sont lues une par une par le processeur. Le fonctionnement du CPU est simple : la première étape est de lire l'opération, ensuite il l'exécute et passe à la suivante. Nous pouvons faire correspondre chacune de ces étapes au code fourni au chapitre précédent : 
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