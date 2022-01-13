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