## OSX

1. Install GNU Make.
2. Install SDL2.
3. Compile with `$ make mac`.
4. run the game using `$ ./bin/ejdf`.


# Windows

1. [Install MinGW](http://www.mingw.org/wiki/Install_MinGW)
2. Install g++ on your MinGW install.
3. [Install SDL for MinGW](http://lazyfoo.net/SDL_tutorials/lesson01/windows/mingw/index.php)
4. Compile using `$ make win`.
5. Run the game at `bin/ejdf.exe`.

# Linux

1. Install GNU Make.
2. Install gcc (for g++)
3. Install SDL
4. Compile with `$ make linux`.
5. Run the game with `$ ./bin/ejdf`.

# Debug Build

Debug builds contain all of the debug-info print statements that are excluded from production and distribution builds.

To compile a debug build of EJDF, use the `ARGS` Make macro. Compile with `$ make ARGS="-D __EJDF_DEBUG -g" [platform]`.

# Compiler Macros

EJDF building contains a number of C-preprocessor macros to remove unwanted code from different versions of the game.

Currently, the following compiler macros are implemented in the codebase:
```
__EJDF_DEBUG : Compile with debug info in the game (information logging)
```