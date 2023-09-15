


## Downloading ClickCrystals
### Is this safe?


The downloads on [GitHub](https://github.com/itzispyder/clickcrystals) and [Modrinth](https://modrinth.com/mod/clickcrystals) are completely safe to download! Be sure to not get ClickCrystals from any site other than the ones listed here, there are a lot of fake copies of ClickCrystals out there, so stay safe!


### I've heard that ClickCrystals was a rat, what is that about?


The answer might not be what you think it is, but no, the original one isn't a rat. The original one was made by me, and many other of my friends as well as the community that is constantly supporting it. 
Unfortunately, some greedy hearts did try to take advantage of this free and open-source client, and most of them contained malicious code. A few of these people may include `L0rax`, `Niksa`, or `Krans`.
Please, be mindful of the ClickCrystals version that you are downloading onto your computer, and take note of the author and website that you are downloading it from.

ClickCrystals is open source and always will be. The code is also NOT obfuscated, and if it is, someone messed with it before, so do NOT run.
Once a jar is decompiled, there should only be packages of dependencies mentioned in MY VERSION of `build.gradle`, if anything else were to appear, __dispose of the jar immediately__

**Official links**
- https://modrinth.com/mod/clickcrystals (recommended)
- https://github.com/itzispyder/clickcrystals
- https://www.planetminecraft.com/mods/?keywords=clickcrystals
- https://www.youtube.com/watch?v=4zZtut41gyA
- https://modrinth.com/resourcepack/clickcrystalsplus-pack

**Fake Advertisements to watch out for**
- https://www[.]9minecraft[.]net/click-crystals-mod/
- https://cursefire[.]com/minecraft/mc-mods/clickcrystals
- https://curseforge[.]com/minecraft/mc-mods/clickcrystals
- https://curseforge[.]com/minecraft/mc-mods/clickcrystal
- https://www[.]youtube[.]com/watch?v=GGm2HInk9DE
- *Please report any false advertisements of ClickCrystals to me or obvWolf. Other discord communities with the name of ClickCrystal or ClickCrystals are also fake.*


### Getting ClickCrystals


Downloading ClickCrystals is just as easy as getting any other Minecraft Fabric mod:
1. Download [ClickCrystals](https://modrinth.com/mod/clickcrystals) from any of the provided official links above, then drag it into your `.minecraft/mods` folder. 
2. To get to the `.minecraft/mods` folder, open up your Windows start menu and search up `%appdata%`. Navigate to the folder named `.minecraft` and inside of it open the folder `mods`.
3. Download [Fabric API](https://modrinth.com/mod/fabric-api) `0.14.21` or above. Drop this into your `.minecraft/mods` folder as well.
4. Download [Fabric Loader](https://fabricmc.net/use/installer/).
5. Make sure that your Minecraft Launcher is **closed**, and open the Fabric Loader JAR. Select your target versions and click Install.
6. In your launcher, make sure you choose the correct fabric installation to launch, then launch your game.
7. Your mod is now ready to go, read the content below to help you navigate through the mod.


## ClickCrystals Configuration and Management
### Opening Menu


Due to excessive screen-sharing in servers, the ClickCrystals community has come up with an idea to create custom keybindings for the mod. However, because versions for `1.19.x` have been discontinued, the custom keybindings are only for versions `1.20.x`. This has resulted in two keybinding types in the ClickCrystals version history.

**Keybindings `1.19.x`**
<p>1.19.x still uses Vanilla Minecraft Keybinds to open the ClickCrystals modules screen.
To access the keybindings for this version, open up Minecraft's Game Menu, navigate to Options, then Keybindings, and scroll down to the ClickCrystals section and change the keybindings there.</p>

**Keybindings `1.20.x`**
<p>1.20.x on the other hand, uses a custom keybinding system that is not accessible with Vanilla Minecraft GUI. The default keybinding has also been
set to `APOSTROPHE`. If that keybinding is ever inaccessible to you, you can always execute the command `,keybinds` to open up the custom keybindings 
screen.</p>

<p>If you are still confused about how to open the custom GUI, then executing `,keybinds` could help! This would open up the custom key binds GUI and allow you to change the custom binds there.</p>


### Navigating and Using Module Settings


Once you have opened up your menu, a home page should pop up. Click on `View Modules` to explore what modules this mod has to offer. Each module is neatly sorted into its corresponding category. Once you have gotten used to what each module does and know what you want to toggle, `left-click` on the module button to toggle it on or off. There is also an option to `right-click` on the button to toggle the module's settings.

<p></p>

Now searching through each category tab and looking for one specific module can be a very tedious task. In addition to solving this issue, we've provided a search menu. Look for a magnifying glass on the top left if you are still on the View Modules page, or towards the middle if you are on the Home Page. The Home Page has a search bar on the top of the screen, begin typing your query there.

<p></p>

Key bindings also have their screen. On the same tab list where the magnifying glass is, there should be a keyboard icon too. Clicking on this would take you to the key binding managing screen. Do note that as of version `1.0.2`, left click and right click as well as other special keys are not supported as keybindings.


### Configuration and Settings


When it comes to saving configs and settings, ClickCrystals uses a method that differs from most clients. Some may find this annoying while others may find it more useful. 
For module settings, each module's config is saved in a separate file in the folder `.minecraft/ClickCrystalsClient/modules`. Each module file is saved in JSON format inside of a JSON file. You can share these JSON files with your friends and they will get the same module settings that you have for __that specific module__.

In-game HUDs and other accessories like keybindings are saved in a separate file `.minecraft/ClickCrystalsClient/config.json`. Be mindful that module configs are not saved here, but in the files that are mentioned in the paragraph above. To apply your changes to the config, you would have to restart your client.

If you ever experience issues with crashing because your SilkTouch module is bound to a key bind, you can always delete `silk-touch.json` in `.minecraft/ClickCrystalsClient/modules`. Sometimes updates may also require you to delete configs. In this case, just simply delete the folder `.minecraft/ClickCrystalsClient`.
