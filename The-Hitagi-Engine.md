# The Hitagi Engine

The Hitagi Engine is a cross-platform custom-built, SDL-based game engine. It utilizes Lua for game logic, but the actual engine was written in C++. Everything about it (excluding SDL and Lua) were built from scratch specifically for Eagle Jump Defense Force. Theoretically, this engine is general-purpose, but it was specially built for EJDF and thus has some quirks associated with that specific project.

The engine uses a custom archive format to load assets and lua scripts. Lua scripts host the actual game logic (how the game actually plays) and the C++ core simply interprets the calls that the Lua scripts are making.