# The Hitagi Engine

The Hitagi Engine is a cross-platform custom-built, SDL-based game engine. It utilizes Lua for game logic, but the actual engine was written in C++. Everything about it (excluding SDL and Lua) were built from scratch specifically for Eagle Jump Defense Force. Theoretically, this engine is (sort-of) general-purpose at its core, but it was specially built for EJDF and thus has some quirks associated with that specific project.

The engine uses a custom archive format to load assets ([more info](https://github.com/EJDF/EJDF/wiki/The-Hitagi-Archive-File-Format)).

Levels and menus operate through the abstraction of [Scenes](https://github.com/EJDF/EJDF/wiki/Scenes).