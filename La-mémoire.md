# Répartition générale de la mémoire
Chaque pan de mémoire physique (RAM) correspond à un espace d'adressage précis. En voici la représentation générale : 

| Usage                     | Start   | End    | Description                                     |
|---------------------------|---------|--------|-------------------------------------------------|
| 16kB ROM bank #0          | 0x0000  | 0x3FFF | Fourni par la cartouche, zone fixe              |
| 16kB Switchable ROM bank  | 0x4000  | 0x7FFF | Fourni par la cartouche, zone [switchable](https://github.com/Clotildelevou/gameboy-emulator/wiki/La-m%C3%A9moire#memory-bank-controller)                                                    |
| 8kB Video RAM             | 0x8000  | 0x9FFF | Mémoire vidéo                                   |
| 8kB Switchable RAM bank   | 0xA000  | 0xBFFF | Fourni dans la cartouche de jeu                 |
| 8kB Internal Work RAM     | 0xC000  | 0xCFFF | Stack                                           |
| Echo of 8kB Internal RAM  | 0xE000  | 0xFDFF | [Mirroir de la RAM](https://github.com/Clotildelevou/gameboy-emulator/wiki/La-m%C3%A9moire/_edit#mirroir-de-la-ram)                                                                        |
| Object Attribute Memory   | 0xFE00  | 0xFE9F | [Espace mémoire réservé aux Sprites](https://github.com/Clotildelevou/gameboy-emulator/wiki/La-m%C3%A9moire/_edit#espace-r%C3%A9serv%C3%A9-aux-sprites)                                |
| Empty space               | 0xFEA0  | 0xFEFF | Zone interdite d'utilisation                    |
| I/O Ports                 | 0xFF00  | 0xFF7F | [Data I/O](https://github.com/Clotildelevou/gameboy-emulator/wiki/La-m%C3%A9moire#m%C3%A9moire-io)                                                                                  |
| Internal RAM              | 0xFF80  | 0xFFFE | [High RAM](https://github.com/Clotildelevou/gameboy-emulator/wiki/La-m%C3%A9moire/_edit#la-hram)                                                     (HRAM)                                 |
| Interrupt Enable Register | 0xFFFF  | 0xFFFF | [Interrupt Enable Register](https://github.com/Clotildelevou/gameboy-emulator/wiki/La-m%C3%A9moire/_edit#interrupt-enable-register)                                                    |

## Memory Bank Controller

Comme expliqué plus haut, le processeur a un bus d'adresse de 16 bits (ce qui est limité dans un espace d'adressage). La console est considiérée comme "entière" lorsque la cartouche de jeu est reliée au système. Nintendo a choisi de faire fonctionner sa mémoire en "fractionnant" en **banques** les ROM afin d'augmenter la quantité de mémoire accessible : l'espace entre 0x4000 et 0x7FFF est une "switchable ROM bank". 

Voici un exemple simple : notre CPU veut lire les données d'un jeu ayant 4 banques disponibles. La première banque sera disponible entre l'adresse 0x0000 et 0x3FFF. Les trois autres banques pourront **interchanger leur place** selon les besoins du jeu. La banque selectionnée sera lisible à l'emplacement "switchable ROM Bank" entre 0x4000 et 0x7FFF. Cette mécanique de switch est gérée par le **Memory Bank Controller** aka MBC.

[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcblpbQmFuayAjMF0gLS0-IEUoQ1BVKVxuQVtCYW5rICMxXSAtLT4gQntNQkN9XG5DW0JhbmsgIzJdIC0tPiBCXG5EW0JhbmsgIzRdIC0tPiBCXG5CIC0tPiBFXG5zdHlsZSBFIGZpbGw6IzVBQzE4RVxuc3R5bGUgQiBmaWxsOiM1QUMxOEVcbnN0eWxlIEEgZmlsbDogI0ZGQzMwMFxuc3R5bGUgQyBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgRCBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgWiBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgQSBzdHJva2U6YmxhY2tcbnN0eWxlIEIgc3Ryb2tlOmJsYWNrXG5zdHlsZSBDIHN0cm9rZTpibGFja1xuc3R5bGUgRCBzdHJva2U6YmxhY2tcbnN0eWxlIEUgc3Ryb2tlOmJsYWNrXG5zdHlsZSBaIHN0cm9rZTpibGFjayIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblpbQmFuayAjMF0gLS0-IEUoQ1BVKVxuQVtCYW5rICMxXSAtLT4gQntNQkN9XG5DW0JhbmsgIzJdIC0tPiBCXG5EW0JhbmsgIzRdIC0tPiBCXG5CIC0tPiBFXG5zdHlsZSBFIGZpbGw6IzVBQzE4RVxuc3R5bGUgQiBmaWxsOiM1QUMxOEVcbnN0eWxlIEEgZmlsbDogI0ZGQzMwMFxuc3R5bGUgQyBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgRCBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgWiBmaWxsOiAjRkZDMzAwIFxuc3R5bGUgQSBzdHJva2U6YmxhY2tcbnN0eWxlIEIgc3Ryb2tlOmJsYWNrXG5zdHlsZSBDIHN0cm9rZTpibGFja1xuc3R5bGUgRCBzdHJva2U6YmxhY2tcbnN0eWxlIEUgc3Ryb2tlOmJsYWNrXG5zdHlsZSBaIHN0cm9rZTpibGFjayIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)

Le MBC est situé sur la cartouche (et non sur la Game Boy) et il en existe plusieurs types :

- **MBC1** pour les ROM de 2MB max (125 banques) et/ou 32kB de RAM supplémentaire, le premier à avoir existé.
- **MBC2** pour les ROM de 256Kb (16 banques) et avec 512\*4 bits de RAM. Celui ci n'a pas de RAM externe mais 4 petites RAM intégrées.
- **MBC3** pour les ROM de 2MB max (125 banques) et 64kB de RAM supplémentaire. Il contient également une petite horloge en temps réel capable de fonctionner même quand la Game Boy est éteinte.

Certaines cartouches ne nécéssitent pas de MBC car le jeu fait moins de 32Kb.
Dans le contexte de notre émulateur le MBC n'a en théorie besoin que de fonctions pour "lire" la ROM car elles sont des **Read Only Memory**. Pour la RAM, des fonctions permettant l'écriture hors initalisation seront nécessaires.

## Mémoire I/O

| Début | Fin   | Description                         |
|-------|-------|-------------------------------------|
| $FF00 | $FF00 | Controller                          |
| $FF01 | $FF02 | Communication                       |
| $FF04 | $FF07 | Divider and Timer                   |
| $FF10 | $FF26 | Sound                               |
| $FF30 | $FF3F | Waveform RAM                        |
| $FF40 | $FF4B | LCD                                 |
| $FF50 | $FF50 | Set to non-zero to disable boot ROM |

## Mirroir de la RAM

Le **Mirroir de la WRAM** est tout simplement un pan de la mémoire identique à la RAM. Pour se faire une idée simple, si on écrit quelque chose à l'adresse $C123, on retrouvera exactement les mêmes valeurs à l'adresse $E123 etc. Il est recommandé de manière générale de ne pas toucher à cette partie de la mémoire (Nintendo l'a déconseillé aux développeurs).

## Espace réservé aux sprites

L'**Espace réservé aux sprites** est utilisé par l'affichage. Les sprites sont un ensemble de pixels (8x8 ou 8x16). Cette zone ne stocke pas à proprement parler les pixels mais plutôt les informations relatives aux sprites en eux même : on y retrouve le numéro de la "tile" utilisée, son x et son y, son orientation sur l'écran mais également les informations sur sa palette de couleurs. 

## Interrupt Enable Register

L'**Interrupt Enable Register** est un FLAG de 1 byte càd 8bits (similaire au reistre F). Ces bits correspondent à des flags qui, lorsqu'ils sont set à 1, signalent au système l'autorisation des interruptions. Autrement, celles-ci seront ignorées.

## La HRAM

La **HRAM** est une mémoire interne au CPU. Elle peut être accédée grâce à des instructions en particuler (LDH par exemple). Ces instructions font 2 bytes au lieu de 3 bytes rendant l'accès légèrement plus rapide. 

[⇦ Le CPU (Prev)](https://github.com/Clotildelevou/gameboy-emulator/wiki/Le-CPU)


[Les I/O (Next) ⇨](https://github.com/Clotildelevou/gameboy-emulator/wiki/Les-I%5CO)