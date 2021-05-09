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
<p align="center">
  <a href="https://github.com/Clotildelevou/gameboy-emulator/wiki">Précédent - Sommaire</a> |
  <a href="https://github.com/Clotildelevou/gameboy-emulator/wiki/Comment-fonctionne-une-Game-Boy-%3F">Suite - L'émulation d'une Game Boy</a> 
</p>