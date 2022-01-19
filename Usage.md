Here you will find detailed instructions on how to get themes to use with Theme Selector. Due to extensive size the mod may obtain, I'll always recommend the usage of an Wi-Fi adapter and USB/SD host.

## Online

**Keep in mind to use the online features of this mod, you'll need to have [Hakchi Wi-Fi mod (WPA Supplicant)](https://hakchi.net/hakchi/hmods/wpa-supplicant.hmod) installed.**
 
**1.** Press `L+R` (`DOWN+B` NESCEC ) to open Option Menu and navigate to `Themes`.

![om_selector](https://i.imgur.com/XUXGCCO.png)

**2.**  Now you should see a `Downloads` menu

![downloads](https://i.imgur.com/wDgT9o9.png)

**3.** Enter it and select `Update Theme List` to download the available theme list

![update theme list](https://i.imgur.com/3baWONY.png)

**4.** Select the theme you want to download (you have a bundle with all of them but keep in mint that is over 400Mb, **not** suitable for NAND)

![download theme](https://i.imgur.com/SMwflpw.png)

**5.** You'll see a console output with the log of the process

![download CT](https://i.imgur.com/LpcJqIt.png)

It will ask you to `press B` when the process finishes

![B to back](https://i.imgur.com/LBN44Fy.png)

**6.** Now return to the theme menu by selecting `back`

![return to main](https://i.imgur.com/VIfSlZg.png)

**7.** At this point you should see all your downloaded themes 

![themes in folder](https://i.imgur.com/CVAC0V2.png)

**8.** After you select your theme, the console will reboot and activate a settings option, so you can activate theme randomizer, audio randomizer and uninstall

![settings](https://i.imgur.com/yelzOGb.png)

## Offline
**If you don't have Wi-Fi adapter on your mini, this sections covers how to install custom themes on mini using a PC and FTP connection or USB drive**

**1.** Press `L+R` (`DOWN+B` NESCEC ) to open Option Menu and navigate to `Themes`

![om_selector](https://i.imgur.com/XUXGCCO.png)

**2.**  Once on theme menu you should press `Refresh` and select your theme

![first usage](https://i.imgur.com/vwOSAbs.png)

If you don't have, already any themes on your NAND or USB, it should only show 2 themes. at this point if you select a theme it will be your default theme for the entire system.

> **Note:** Theme Selector will remove the theme matching your region, keeping only the other two original themes, in my case removed the european theme, since i have an european console.

![themes in folder](https://i.imgur.com/vyTYWSs.png)

**3.** After you select your theme, the console will reboot and activate a settings option, so you can activate theme randomizer, audio randomizer and uninstall

![settings](https://i.imgur.com/qcO1Cz4.png)
### Adding extra themes
**4.** Download the themes from ModMyClassic [repository](https://classicmodscloud.com/Hakchi_Themes/themes/).
![ModMyClassic](https://i.imgur.com/qmOkMat.png)
_please notice that themes are identified with a system prefix (NES for NESCE, SNES for SNESCE and SHONEN for Famicom Anniversary)_

**5.** Place the `*.tar.gz` files inside your themes directory

**USB/SD:** `/media/hakchi/themes/your-system`

**NAND:** `/var/lib/hakchi/rootfs/usr/share/themes/your-system`

> **Note:** where `your-system` means `nes`, `snes`, `shonen`

![offline usb](https://i.imgur.com/icAuKN5.png)

**6.** Redo steps 1 to 3
