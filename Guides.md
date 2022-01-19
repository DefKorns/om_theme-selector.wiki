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

## DiY Theme

This is a new feature for Theme Selector 2.0 which scans your entire theme library for resources and use them to build your own theme.
DiY Theme a few options depending on the system you have, SNESCE (7 options) and NESCE (3 options).

### Super Nintendo Classic Edition
* Base UI
* Background
* Demo: Character #1 - Mario
* Demo: Character #2 - Luigi
* Demo: Pole

### Nintendo/Famicom Classic Edition
* Base UI
* Demo: Characters
* Background Color

## How-To
When you first enter each option, you'll see a `LOADING ASSETS...` message, keep in mind that this may take a while (2-3 minutes) depending on the number of themes you have.

You can also add custom assets.

> Note: The assets will keep the name of it's theme. For example the UI `Coregrafx mini Theme` will be listed as `Coregrafx mini Theme`.

There isn't much to say about this, it's very straight forward.

### 1. Select `DiY Theme` and enter one of it's submenus.
![diy theme](https://i.imgur.com/0eooVpR.png)

### 2. Select the asset you want.
![list assets](https://i.imgur.com/I58yZxs.png)

### 3. Press A to select it and you'll see this screen.
![apply asset](https://i.imgur.com/gyQsE6p.png)

### 4. Repeat steps 2 & 3 for all the assets you want (only one per option).
![background](https://i.imgur.com/s5rSsSp.png)

### 5. Preview the final result of your custom theme.
![preview diy theme](https://i.imgur.com/LPIaCFf.png)

### 6. What a ugly combination! Just select a new asset to replace the one you dislike.
![ugly theme](https://i.imgur.com/jJ8PI04.png)

### 7. Everything ok? Save it.
![save theme](https://i.imgur.com/LBiCko2.png)

### 8. Go back to the main `Theme Selector` screen and press `Refresh`.
![refresh](https://i.imgur.com/eeNntTT.png)

### 9. Your new theme should listed as `Diy Theme` or `Diy Theme-**`.
![diytheme-1](https://i.imgur.com/z5xmyKT.png)

### 10. Enjoy your newly created theme.
![final diy theme](https://i.imgur.com/61suma8.png)

## Create Theme Preview

So you created your own theme or even downloaded one and on the theme list it only displays the default image or `Diy Theme`. That's because Theme Selector didn't found any artwork for your theme and it's loading default images instead.

To start you have 2 options: Use hakchi to capture a screen grab or create your own artwork.

> **Note:** Theme Selector is configured to accept only **PNG** files and the max size is **569x320**

## Creating preview images for your themes Hakchi

**1. Load the desired theme using Theme Selector.**

**2. Connect the your mini directly to your PC.**

> **Note:** Even if you use Wi-Fi, for this step your mini should be connected directly to your computer, using the USB cable.
If connected over Wi-Fi, sometimes there's an issue with hakchi and the screenshot tool, that will freeze the console and hakchi too.

**3. Open Hakchi.**

![hakchi](https://i.imgur.com/NYxUVsJ.png)

**4. Navigate to `Tools > Take Screenshot` or  Press `F8`.**

![take SS](https://i.imgur.com/4sk8Dql.png)

**5. A new window will popup.**

![screenshot window](https://i.imgur.com/Kku5lax.png)

**6. Right click on it and select `Save image to file`.**

![save to file](https://i.imgur.com/sEsJzL2.png)

**7. Now you should resize the image to `569x320` using your preferred image editor.**

**8. At this point rename your resized image to the same name as your theme.**

![rename image](https://i.imgur.com/8KI76hY.png)

**9. FTP to your mini using Hakchi**

![ftp](https://i.imgur.com/U9ZQzs8.png)

**10. Copy the image to the same directory as your themes.**

**NAND:** `/usr/share/themes/your-system`

![themes nand](https://i.imgur.com/0ygfqYA.png)

**USB/SD:** `/media/hakchi/themes/your-system`

![themes usb](https://i.imgur.com/mIP25Ey.png)

> **Note:** `your-system` should match your mini eg: `nes`, `snes` or `shonen`

And that's it!

## Add Custom Assets

To create DiY Themes you can also add your custom assets to Theme Selector and select them to create your own themes.

> **Note:** For this tutorial I won't be covering asset creation, assuming you already know how to do so. Also I'll be using a SNES as example.

### 1. Create your own assets.

### 2. Add assets to Theme Selector
**1. Using Hakchi FTP into `/etc/options menu/themes/creator/sprites/assets`.**

![ftp](https://i.imgur.com/U9ZQzs8.png)

**2. Open the folder for your desired asset (in my case i'll be using Mario).**

![Mario asset](https://i.imgur.com/TDws9DK.png)

**3. Create a folder for your asset.**
> **Note:** Keep in mind that the folder should not contain any spaces.

![create asset folder](https://i.imgur.com/by52vWX.png)

**4. Add your sprites to the folder you just created.**

![add sprites](https://i.imgur.com/XwKj6Tx.png)

**5. Open theme selector > DIY Theme.**

![diy theme](https://i.imgur.com/SxqtXu3.png)

**6. Select `Refresh Assets` to load your new sprites.**

![refresh assets](https://i.imgur.com/0eooVpR.png)

Now just open the category of the asset you just created and use your custom sprite on your diy theme.

