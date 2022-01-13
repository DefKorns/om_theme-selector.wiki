On this menu you will activate/deactivate Theme Selector's options.

### Theme Per Folder
![settings](https://i.imgur.com/kJVhj0z.png)

This option `enable/disable` the option that allows you to have one theme for each folder on your UI.  
> **Note:** Instructions on how to do so, please refer to the [Theme Per Folder](https://github.com/DefKorns/om_theme-selector/wiki/Theme-per-folder) section of the wiki. 

### Audio Randomizer
![Audio randomizer](https://i.imgur.com/QNEaIlT.png)

This option activates a modified version of `advanced_music_hack.hmod` (by [Bslenul](https://github.com/bslenul), [DanTheMan827](https://github.com/DanTheMan827), [Swingflip](https://github.com/swingflip), [https://github.com/ThanosRD](ThanosRD)), that will only work on Home menu.

### What we have to do in order to make it randomize audio on home menu? 

Simply create a `music_menu` folder inside `/media/hakchi` and place your wav files inside.

Music files should be in **PCM** format, the naming of the music can be whatever you want as long  **it doesn't have any spaces** and the extension is `.wav`.

> **Note:** If you want to use this with NAND instead of USB, just use FTP to `/var/lib/hakchi/rootfs/usr/share/music_menu`

### Theme Randomizer
![theme randomizer](https://i.imgur.com/NrXFP0d.png)

This options allows you to apply a random theme on folder change or every time you boot up.

> **Note:** This options **isn't** compatible with the theme **Chrono Trigger** due to it's complexity.

### Uninstall
![uninstall](https://i.imgur.com/sCZyMlS.png)

If selected it will remove the scripts from `/etc/preinit.d/` restoring your system default theme.

> **Note:** This option will **not** delete downloaded themes nor uninstall the mod. To do so use `HakchiCe > Modules > Uninstall extra modules`

