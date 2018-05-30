# Abstract
Scenes are the abstraction used by the [Hitagi Engine](https://github.com/EJDF/EJDF/wiki/The-Hitagi-Engine) that manage "levels" and current game state. The [StateHandler class](https://github.com/EJDF/EJDF/blob/master/src/StateHandler.h) is how the engine internally changes and manages present states. The StateHandler internally handles deleting finished states and allocating new states.

# Game Levels
Game levels contain a vector of [GameObjects](https://github.com/EJDF/EJDF/blob/master/src/GameObject.h). This vector contains all of the objects in the scene. Levels also contain a list of Sprites called tiles. Tiles are how the game draws the ground. All tiles can be seen in [res/tiles/](https://github.com/EJDF/EJDF/tree/master/res/tiles) of type `*.bmp`. They are named based on the number in the `.map` file.

Game levels are named according to the DOOM naming conventions. As such, they are named E(pisode)[number]M(mission)[number]. Thus, the first level in the first section would be E1M1. The sixth level in the third section would be E3M6.

# Map Files
Map files are a block of numbers corresponding to a given tile stored in the [res/](https://github.com/EJDF/EJDF/tree/master/res) directory. A map that would draw the letters EJDF would be: 
```
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 1 1 1 1 0 0 1 1 1 0 0 1 1 1 0 0 0 1 1 1 1 0 0
0 0 1 0 0 0 0 0 0 0 1 0 0 1 0 0 1 0 0 1 0 0 0 0 0
0 0 1 1 1 0 0 0 0 0 1 0 0 1 0 0 1 0 0 1 1 1 0 0 0
0 0 1 0 0 0 0 0 1 0 1 0 0 1 0 0 1 0 0 1 0 0 0 0 0
0 0 1 1 1 1 0 0 0 1 0 0 0 1 1 1 0 0 0 1 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
```
The letters will be drawn in the green tile (1) and the background will be in gray (0). These are stored in the [tiles/](https://github.com/EJDF/EJDF/tree/master/res/tiles) directory.

![image](https://i.imgur.com/NKpnP4Z.png)