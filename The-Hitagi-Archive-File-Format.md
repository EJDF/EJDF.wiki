# .Hitagi Files

EJDF is based on a custom-built game engine called the "Hitagi Engine". The Hitagi Engine uses a custom archive format for game data consisting of two files: a meta-data file and an archive file. The meta-data file is a table-of-contents type file (generated with `toc-gen.sh`). The archive is simply a blob of binary data with pre-defined offsets with each file being approximately 10 bytes apart. This is not done for obfuscation purposes (you can just read the metadata with a text editor after all); this is done to create a pragmatic system for bundling together the scripts, art, and music that make up the actual game portion of EJDF.

## Hitagi Archive Files
Hitagi Archives (signature: 48 69 74 67 61 69 01) are the primary format by which assets are stored to be accessed by the Hitagi engine. These archives contain images (`.bmp`), scripts (`.lua`), and music (`.ogg`). The engine uses the abstraction of "scenes", similar to other commercial engines like Unity. Each different "scene" gets its own archive. The only additional scene beyond the number of scenes is the main archive which is started at runtime. Inside of an archive, there exists an `assets/` folder, a bunch of lua scripts, and a `main.lua` which is run at archive load-time. Inside of the `assets/` folder, there exist two sub-folders: `sound/`and `image/`.

Although inside of a Hitagi archive there don't exist literal folders, files that were originally in folders (ie: images or sounds) will be closer together inside of the archive. Images will all be loaded into the archive together, same goes for sounds. This provides a (theoretical) speed improvement for loading images all at once into memory from the asset LUT as opposed to loading sounds and images intermittently.

In order to generate an archive, use the `archive-generator.py` script in `scripts/`. It takes one command line argument: the directory that is being archived. This will produce an archive called [directoryname].hitagi in the proper format. 

## Meta-data Files
Meta-data files are the `.toc` files that exist alongside every `.hitagi` archive in the game data. They store the byte-offsets for every asset in the archive.

Meta-data files will always have the same name as the archive that they accompany. If they do not this will cause the engine to throw an error. When an archive is loaded by the engine, it seeks out the `.toc` file accompanying it to be able to access the data inside of it. Without a meta-data file, it simply exists as a binary monolithic block of data. Each meta-data file contains a list of entries in the format `NAME=START,STOP`. These meta-data files are generated using the `toc-gen.sh` bash script in the root of the project. At archive load time, a lookup table for the data is created in the core engine.

Each element in the meta-data file is stored at `(size_of_previous_files + 10) + size_of_file` where the 10 byte offset exists simply to ensure that each element is separated safely. 

Avuxo
