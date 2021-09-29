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