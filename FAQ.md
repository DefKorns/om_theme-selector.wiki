### Are themes from NES compatible with SNES?
No, themes aren't compatible across consoles every system has a different file structure, making  them incompatible. 
So if you're downloading from the website instead of the Download section of the mod you need to pay attention to the file prefix (`NES`, `SNES`, `SHONEN`).

### I've downloaded themes from the website and i'm getting a C8 error.
All themes where individually packed and tested by me. And they won't be released if they don't work. If you're getting a C8 error please refer to ["Are themes from NES compatible with SNES?"](https://github.com/DefKorns/om_theme-selector/wiki/FAQ#are-themes-from-nes-compatible-with-snes).

### I have a high loading time when using the Theme Randomizer.
Theme Selector was tested intensively for a few months, and the normal loading time is ~3seconds. Although there where cases that the loading exceeded 7 seconds. 

The only way i can diagnose what is going on is if you send me a  module report from Hackhi.
**1.** Go to your Hakchi CE > Modules > Generate modules report

![module report](https://i.imgur.com/XU56qXC.png)

**2.** Open a [issue](https://github.com/DefKorns/om_theme-selector/issues)

**3.** Add your comment and attach the module report

![attach report](https://i.imgur.com/miZLy39.png)

### I press and **HOLD** `L+R` (`DOWN + B` on NESCE) and nothing happens.

This is a known issue with [CompCom's Options Menu](https://github.com/CompCom/OptionsMenu) and the latest [Hakchi2 CE](https://github.com/TeamShinkansen/Hakchi2-CE/releases). For some reason the init script form the mod isn't loaded.

First of all check if [CompCom's Options Menu](https://github.com/CompCom/OptionsMenu) is installed. 

![install extra modules](https://i.imgur.com/ZHbWsmg.png)

![installed module](https://i.imgur.com/Hbfe141.png)

*When a module is installed it will be with gray text*

If so, proceed to open telnet

![telnet](https://i.imgur.com/RIyicy9.png)

And add the following command
`/etc/init.d/S8103OptionsMenu restart` press **ENTER**

Now you should be able to open [CompCom's Options Menu](https://github.com/CompCom/OptionsMenu)

