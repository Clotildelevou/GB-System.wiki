# Le joypad
L'état des boutons est stocké sur **1 byte (8 bits)** à l'adresse 0xFF00. Les bits 4 et 5 permettent de déterminer si les flèches directionnelles ou les "keys" sont utilisées. 

| Bit   | 0                | 1               | 2           | 3            | 4                | 5           | 6      | 7      |
|-------|------------------|-----------------|-------------|--------------|------------------|-------------|--------|--------|
| Input | Right / Bouton A | Left / Bouton B | Up / Select | Down / Start | Select Direction | Select Keys | Unused | Unused |

Par exemple, si le joueur appuie sur le bouton B et la flèche du haut, alors notre bit d'état ressemblera à ça :

| Bit   | 0 | 1 | 2 | 3 | 4 | 5 | 6      | 7      |
|-------|---|---|---|---|---|---|--------|--------|
| Input | 0 | 1 | 0 | 0 | 1 | 1 | Unused | Unused |

# L'APU


[⇦ Les I/O (Prev)](https://github.com/Clotildelevou/gameboy-emulator/wiki/Les-I%5CO)


[L'affichage (Next) ⇨](https://github.com/Clotildelevou/gameboy-emulator/wiki/L'affichage)