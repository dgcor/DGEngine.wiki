# Configuration files

DGEngine use JSON files to create user interfaces and everything that happens in-game.  
These JSON files are not 100% valid JSON files, since you can have repeated elements (not standard JSON).  
They are processed in order.

First, let's analyse the provided `main.json`.

```json
{
  "title" : "Diablo",
  "version": "1.09",
  "refWindowSize": [640, 480],
  "minWindowSize": [800, 600],
  "windowSize": [800, 600],
  "framerate": 60,
  "keepAR": true,
  "stretchToFit": true,
  "smoothScreen": true,
  "init": true,
  "mountFile": [
    { "file": "DIABDAT.zip", "append": true }
  ],
  "action": {
    "name": "if.fileExists",
    "param1": "ui_art/title.pcx",
    "then": { "name": "load", "file": "ui/loadMain.json" },
    "else": { "name": "load", "file": "ui/dataMissing.json" }
  }
}
```

**title** - String that is shown in the game window's title.

**version** - String that identifies the version. Can be used with `if` clauses when making mods that use previous game files.

**refWindowSize** - Array with reference width and height. Used to position game elements on screen. Diablo's reference size is `[640, 480]`, so if you add an element at position `[10, 10]` that is anchored to nothing, it will be positioned in the appropriate screen position of the current window size.  
Default value is `[640, 480]`.

**minWindowSize** - Array with the minimum window width and height. You can't resize the window below this.  
Default value is `[640, 480]`.

**windowSize** - Array with the current window width and height. Change this to resize the game window.  
Default value is `[640, 480]`.

**framerate** - Game frame rate. Use value between 30 and 60.  
Default value is `60`.

**keepAR** - Boolean that defines if game windows keeps the aspect ratio when resizing and stretching is on.  
Default value is `true`.

**stretchToFit** - Boolean that defines if the game windows stretches the content when resized. It uses the minWindowSize as the stretching size.  
Default value is `false`.

**init** - initializes (opens) the game window. call only once at game initialization.
