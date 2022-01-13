On this menu you will activate/deactivate Theme Selector's options.

## Theme Per Folder
![settings](https://i.imgur.com/V5F7ANS.png)

This option `enable/disable` the option that allows you to have one theme for each folder on your UI.  
> **Note:** Instructions on how to do so, please refer to the [Theme Per Folder](https://github.com/DefKorns/om_theme-selector/wiki/Theme-per-folder) section of the wiki. 

## Theme Randomizer
![theme randomizer](https://i.imgur.com/TXNlos3.png)

This option allows you to apply a random theme on folder change or every time you boot up.

> **Note:** This options **isn't** compatible with all available themes due to their complexity.

## Audio Randomizer: Home
![Audio randomizer](https://i.imgur.com/5ur4BDE.png)

This option activates a modified version of `advanced_music_hack.hmod` (by [Bslenul](https://github.com/bslenul), [DanTheMan827](https://github.com/DanTheMan827), [Swingflip](https://github.com/swingflip), [https://github.com/ThanosRD](ThanosRD)), that will only work on Home menu.

### What we have to do in order to make it randomize audio on home menu? 

Simply create a `music_menu` folder inside `/media/hakchi` and place your wav files inside.

Music files should be in **PCM** format, the naming of the music can be whatever you want as long  **it doesn't have any spaces** and the extension is `.wav`.

> **Note:** If you want to use this with NAND instead of USB, just use FTP to `/var/lib/hakchi/rootfs/usr/share/music_menu`

## Audio Randomizer: All Folders
![Audio randomizer](https://i.imgur.com/hK9S1zJ.png)

Same as above, this option activates the ability to add custom audio to your themes, but this time allows you to have a random audio track for each folder on your UI.

> **Note:** This only works with themes without any audio files.

### Uninstall Scripts
![uninstall](https://i.imgur.com/90MY3xv.png)

If selected it will remove the scripts from `/etc/preinit.d/` restoring your system default theme.

> **Note:** This option will **not** delete downloaded themes nor uninstall the mod. To do so use `HakchiCe > Modules > Uninstall extra modules`

