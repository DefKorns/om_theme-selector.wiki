A collection of technical and non technical, tutorials and reference guides with examples for Theme Selector.

## Theme per Folder

If you are like me and have tons of games organized with tons of system folders... Wouldn't be nice if you could have a theme associated with each system? Now you can, just create your own theme and add it to the HMOD or directly to your USB/SD theme folder.

**On this version the theme is applied to all it's subfolders!**

### How To
Lets take my folder structure as an example

![Folder Structure](https://i.imgur.com/sDDU7Xi.png)

Now let's assume I want to add a specific theme to the `Nintendo Entertainment System` folder. 

what I have to do is simply rename the desired theme folder to `nintendo_entertainment_system` (lower `snake_case` aka no capital letters and all spaces are underscores)
![specific theme](https://i.imgur.com/7JP80EM.png)

Valid naming schemes
```
this_is_snake_case
ThisIsCamelCase
this-is-kebab-case
```

### On your previous mod we where able to set a theme to the main menu
This is still a feature on this version. Simply add/rename a theme as before but name it `default` in order to make it you home menu theme.

![default theme](https://i.imgur.com/aqa0TDx.png)

### Can I use `audio randomizer` with a Default theme?
Sure, just make sure your `default` theme don't contain any audio files

## Audio Randomizer

**Keep in mind that this mod was designed for USB-HOST, as the themes may include audio files and they may get over 10mb. Using in on NAND may cause issues with your system**

### What we have to do in order to have random audio on my mini? 

Simply create a `music_menu` folder inside `/media/hakchi` and place your wav files inside.

Music files should be in **PCM** format, the naming of the music can be whatever you want as long it **it doesn't have any spaces** and the extension is `.wav`.

Valid naming schemes
```
this_is_snake_case
ThisIsCamelCase
this-is-kebab-case
```

> **Note:** If you want to use this with NAND instead of USB, just use FTP to `/var/lib/hakchi/rootfs/usr/share/music_menu`