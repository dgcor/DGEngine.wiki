# Welcome to the DGEngine wiki!

DGEngine is an implementation of the Diablo 1 game engine.
It uses JSON files as configuration files.

You need the original Diablo game files either as a zip or a folder
in order to run the engine.

You can create a zip with the original DIABDAT.MPQ using this tool:
http://zezula.net/en/mpq/download.html

You run the engine by passing as an argument the path of the archive/folder
with the gamefiles.

To run Diablo 1, you need the following:

* DIABDAT.zip
* gamefiles
* DGEngine.exe

Run the game like this:

`DGEngine.exe gamefiles`

This wiki will be updated with more detailed information about the project,
such as how to alter the game files, what is implemented, what's missing,
the project's vision, etc.

Right now, the engine runs on Linux and Windows.
It builds on android but is not yet playable.

Other projects used in DGEngine:
* PhysicsFS
* RapidJSON
* sfeMovie
* SFML
* Variant