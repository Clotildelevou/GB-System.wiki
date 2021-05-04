# L'émulation au service du jeu vidéo.

## Intro
Un émulateur est un programme informatique permettant à un système **hôte** d'imiter un autre système appelé **invitées**. L'émulation est plus souvent logicielle mais peut être aussi éléctronique. L'émulation a un large champ d'application, en voici une liste non-exhaustive : 
- Les émulateurs de terminaux sont des logiciels permettant d'émuler et utiliser plusieurs terminaux sur un seul moniteur d'ordinateur. [[Wikipédia]](https://fr.wikipedia.org/wiki/%C3%89mulateur_de_terminal). 
- Les machines virtuelles sont des environnements virtuels, fonctionnant de la même manière qu'un système informatique possédant un processeur, une mémoire, espace de stockage etc, créées sur un matériel physique (machine hôte). L'**hyperviseur** est un logicel qui permet de d'isoler le système d'exploitation ainsi que ses ressources. 
- L'impression (beaucoup d'imprimantes émulent celles de la marque HP afin d'être compatibles avec de nombreux logiciels faits pour les HP-LaserJet)
- Tests logiciels et matériels (émulateurs in-circuit permettant de debugger les logiceils en embarqué en remplaçant le microprocesseur)
- L'émulation de jeux et consoles et plus particulièrement de la gameboy qui est ici, le sujet de l'article.

## Principes
Afin d'émuler correctement une machine, il est important de connaitre les caractéristiques et le fonctionnement de la console, ici la Gameboy. Ainsi on retrouve comme composants un processeur (CPU), de la mémoire volatile (RAM), de la mémoire vidéo (VRAM), un processeur graphique (GPU), des entrées et sorties (I/O) et un générateur de son (APU).

