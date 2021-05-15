# Welcome to the DGEngine wiki!

[![Build status](https://github.com/dgcor/DGEngine/workflows/CI/badge.svg)](https://github.com/dgcor/DGEngine/actions?query=workflow%3ACI)

DGEngine is an implementation of the Diablo 1 game engine.
It uses JSON files as configuration files.

[Diablo video](https://user-images.githubusercontent.com/84206890/118375457-4e27c480-b5b1-11eb-8a11-241f9c136f53.mp4)

[Hellfire video](https://user-images.githubusercontent.com/84206890/118375467-5d0e7700-b5b1-11eb-8c8b-83eeab4f50d6.mp4)

[Diablo Extended video](https://user-images.githubusercontent.com/84206890/118375472-63045800-b5b1-11eb-9872-1016610e063f.mp4)

You need the original Diablo game files either as an MPQ, zip or folder
in order to run the engine. MPQ support was added to [[this|https://github.com/dgengin/physfs]] project.

You can create a zip with the original DIABDAT.MPQ using this tool:
http://zezula.net/en/mpq/download.html

You run the engine by passing as an argument the path of the archive/folder
with the gamefiles.

To run **Diablo**, you need the following:

* DGEngine
* DIABDAT.MPQ
* gamefilesd

Run the game like this:

`DGEngine gamefilesd`

To run **Hellfire**, you need the following:

* DGEngine
* DIABDAT.MPQ
* gamefilesd
* gamefileshf
* hellfire.mpq
* hfmonk.mpq
* hfmusic.mpq
* hfvoice.mpq

Run the game like this:

`DGEngine gamefileshf`

### Flare

![flare](https://user-images.githubusercontent.com/20025614/37241587-65586a1c-2453-11e8-87b8-1956eeb09acd.png)

[Diablo Flare video](https://user-images.githubusercontent.com/84206890/118375470-60096780-b5b1-11eb-8d25-89d8e272d4ba.mp4)

As of v0.2.1, DGEngine can run using [[Flare|http://flarerpg.org/]] gamefiles.

To run with **Flare**, you need the following (flare/mods):

* fantasycore

**Note:** use version 1.0 or greater [[1.08|https://github.com/clintbellanger/flare-game/tree/branch1.08]]

Run the game like this:

`DGEngine gamefilesflare`

Flare gamefiles are provided to test the engine and help make it more generic.

### Play using Diablo Battle.net Beta - ISO File

You can download a beta version of Diablo and use the provided `DIABDAT.MPQ`.  
Get it from [[here|http://www.diablo-evolution.net/index.php?pageid=files]].

Note: The provided Hellfire gamefiles require the original game's `DIABDAT.MPQ`.

Extract the files inside `DIABDAT.MPQ` using this tool:  
http://zezula.net/en/mpq/download.html  
Note: you can get this tool from the first link as well.  
If you need the games list files to extract from the MPQ, go to the first link and download them from there.

Compress those files into a .ZIP archive, or leave the extracted folder DIABDAT next
to the `DGEngine` and `main.json` files.

The files in the beta are not the same as in the original, so some things don't show (scrollbars on hero selection, etc), but you can use these to load the town level and see what's the engine's progress.

### Diablo 2

![Diablo 2](https://user-images.githubusercontent.com/20025614/62253488-e8734400-b3ed-11e9-9265-d37b89eea241.png)

[Diablo 2 video](https://user-images.githubusercontent.com/84206890/118375560-d908bf00-b5b1-11eb-99c7-5e57673529b6.mp4)

As of v0.3.7, DGEngine can run using Diablo 2 gamefiles.

To run **Diablo 2**, you need the following:

* DIABDAT
* d2*

The d2*** MPQ files aren't supported by physfs (only v1 MPQ files are supported)
You have to use diablo 2's gamefiles extracted into folders.
If you're using the windows provided binary, adding an external [[StormLib.dll|https://github.com/ladislav-zezula/StormLib]] next to DGEngine.exe will add support for Diablo 2 MPQ files.

Right now, you can load any of diablo 2's assets except level textures.

Run the game like this:

`DGEngine gamefilesd2`

If you're using linux or another OS with a case sensitive file system and you're using the extracted MPQ files, rename them to all lowercase like this:

```
find d2* -depth -exec rename 's/(.*)\/([^\/]*)/$1\/\L$2/' {} \;
```

### Portable mode

to run in portable mode, create a folder `portable` next to the DGEngine binary.

### Configuration files

You can see more information about configuration files [[here|Configuration-files]].

### Current Status

The engine with the gamefiles provided mimics all of the original game's menus (pixel perfectly)
and allows you to load levels (click on the town passages).
Most of the effort has been put into getting all the required primitives done to mimic the original's UI.
What's missing is basically all inside the game itself (items, players, spells, etc).
Everything else (apart from multi player) is done. You can even set the music volume when the game
is playing and the music will stop/restart if the volume reaches 0, just like the original (and it will persist that information).

![DGEngine Running Diablo](https://cloud.githubusercontent.com/assets/20025614/16467025/4bd77ef0-3e3d-11e6-872a-38ca8eb2c9f8.gif)

![dgengine_1](https://user-images.githubusercontent.com/20025614/57727911-917d8e80-768a-11e9-9d39-6b7a7370716b.png)
![dgengine_2](https://user-images.githubusercontent.com/20025614/57727912-917d8e80-768a-11e9-993f-5bd669925d01.png)
![dgengine_3](https://user-images.githubusercontent.com/20025614/57727914-917d8e80-768a-11e9-8300-bb700ab249d3.png)
![dgengine_4](https://user-images.githubusercontent.com/20025614/57727916-917d8e80-768a-11e9-8fc2-8d7c897b6252.png)
![dgengine_5](https://user-images.githubusercontent.com/20025614/57727917-92162500-768a-11e9-9f61-58c46dc8bd54.png)
![dgengine_6](https://user-images.githubusercontent.com/20025614/57727918-92162500-768a-11e9-80c6-59e6a057fefb.png)
![dgengine_7](https://user-images.githubusercontent.com/20025614/57727919-92162500-768a-11e9-96dd-107206ad4562.png)
![dgengine_8](https://user-images.githubusercontent.com/20025614/57727920-92aebb80-768a-11e9-9be1-d5808341080e.png)
![dgengine_9](https://user-images.githubusercontent.com/20025614/57727921-92aebb80-768a-11e9-8a14-a97cfb49d6c9.png)
![dgengine_10](https://user-images.githubusercontent.com/20025614/57727922-92aebb80-768a-11e9-82c1-706214f477ba.png)
![dgengine_11](https://user-images.githubusercontent.com/20025614/57727923-92aebb80-768a-11e9-9573-1e9a324eca89.png)
![dgengine_12](https://user-images.githubusercontent.com/20025614/57727924-93475200-768a-11e9-8dd9-a409bf664e5a.png)
![dgengine_13](https://user-images.githubusercontent.com/20025614/57727926-93475200-768a-11e9-995a-e78e3573b302.png)
![dgengine_14](https://user-images.githubusercontent.com/20025614/57727928-93475200-768a-11e9-9fec-098d738e05ea.png)
![dgengine_15](https://user-images.githubusercontent.com/20025614/57727929-93dfe880-768a-11e9-9b20-5d97353beb66.png)
![dgengine_16](https://user-images.githubusercontent.com/20025614/57727930-93dfe880-768a-11e9-9b63-a5cc1942aaa7.png)

Right now, the engine runs on Linux and Windows.

Other projects used in DGEngine:
* PhysicsFS
* RapidJSON
* sfeMovie
* SFML
* StormLib

### Vision

The project's vision is to become an RPG game engine, that just happens to be able to run Diablo, given the appropriate game files.
This means that nothing can be hard coded in the game.

### Contributing

See how to contribute [[here|Contributing]].