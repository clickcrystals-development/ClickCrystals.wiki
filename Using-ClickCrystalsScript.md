# Introduction<a id="docs-internal-guid-1c76ef3c-7fff-a686-3ecc-8191c9cdf628"></a>

_ClickCrystalsScript (or CCS) is a custom scripting language used to create modules, macros, auto farms, hotkey binds, and much more through the mod ClickCrystals._

Welcome to the Google Docs version of ClickCrystals’ scripting documentation.

In this Wiki, we’ll cover these aspects of scripting with ClickCrystals:

- More information

* Downloading and installing ClickCrystals

* Locating the **.minecraft** folder, and the **.clickcrystals** folder

* Reloading your scripts or the entire client

* Writing and running your own scripts

_This documentation is written for versions of ClickCrystals_ **_1.2.2_** _or above. Please note that there are versions of Minecraft that may be unsupported for this version of ClickCrystals._

_Before you continue, it is_ **_strongly_** _recommended you click on “Show document outline” on the side to help you see the overview\._

__![](https://lh7-us.googleusercontent.com/6qksJit6EDDAUi3A-mWfEV98Odui0HIrYmy_p49C1apkc4kaX2y7oAas9hEIk1zEH8wzySwqvT6Rp4Zt_VZ3v_9AB8F88iWgvcz8vsDGCBFIY8sAuHkyb7Q6goKjmZY4UwajlUZXtPfFf00bBX0oy50)__


## More Information

CCS is an interpreted script language, meaning that it determines what each execution does before it runs and does not require compilation. This allows ClickCrystals users to easily reload or run their scripts in game.

All ClickCrystal scripts are run first thing upon game launch. This either includes the creation of new modules or other tasks such as saving the config or printing something into the console. If you want to execute scripts after launch, you can run the command **,ccs compile \<your script>**. If you want to execute a script file, **,ccs run \<file path>**.

_All script files must have a file extension of_ **_.ccs_** _or_ **_.txt_**_. If the file does not have either one of these extensions, they will be skipped._


## Downloading ClickCrystals

Hyped up and ready to script? Let’s download the mod itself!

To download ClickCrystals, you must first acknowledge the fake copies that exist on the internet out there. When things like this happen, it is least likely that someone is using the name of ClickCrystals to get their name out there; most of the time it is someone taking advantage of <70 IQ people to download their infected software.

Be sure that you only download the **.jar** from trusted sources. We would encourage most users to download our project on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/clickcrystals). If you don’t trust the CurseForge site, you can always visit [Modrinth](https://modrinth.com/mod/clickcrystals), **but it is not recommended due to content rule compatibility issues** and has been discontinued.

If you are a developer and would rather build the jar yourself, ClickCrystals is a free and open source software on [GitHub](https://github.com/itzispyder/clickcrystals).


## Opening GUI

When in-game, you can press on the apostrophe key on your keyboard. The key should look like this: **‘** .  Another name for the apostrophe is called _the single quote_**_._** 

![](https://lh7-us.googleusercontent.com/tD6x-lIHqd1o95kehFAO2JssxJS8mz4kIBoWFpnSoOkG7qnOTj5ahNSygitilJ8DEnNsOD1Vf72PHmQKUmwAAroC2hFXVGOAoz80zLUqVg6OV0YsqC5aJSfJNwc8GWeZ3nWP7kQBPYplSXFoNveq5Jc)


## Navigating GUI

Once the home page has opened, you can either search up modules from the search bar or Browse the client options. For the sake of this tutorial, we will be checking out the “Browse Modules” option.

![](https://lh7-us.googleusercontent.com/YFIKroeX0HcF85DZE6W9FxnYnmSCccB_1h1J4t45WUXqUo1LXA0_oG1yLd42UzcRhUOwrRGzgyB7o6pbQIZEe1kS1f_8p54HE6Tjpq079H0UAkBfprQ7EWkiLslC80Kd5N3Xuva8AfQ-s01VxXPMCkc)

***


# Navigating Files

When ClickCrystals first launches, it would create a folder named **.clickcrystals** inside of your **.minecraft** folder.

![](https://lh7-us.googleusercontent.com/9orsTKfSrsi1GPtL1dioMWvxsJS3Iu4yxXbKzJFAnRsmo62rv6N0D8YhZ3YuRTZAf5W-2mlqEyLysuJCFPWOl9MneLnNhJ7GKDx4pw4BcqfySTZkJRk-mFugEByDAl1MaM_dkGjvfUtdN_r8qMoN_O0)![](https://lh7-us.googleusercontent.com/e_7UFK7lWsnGq-AYE-W_jnO_cGiQPZFhRFn49eCGNKoA2srdAsz-AkDoqfqZo_s7xwTCsvbQ3kK6hy37aboqbDv3Z1nHlk6v3jN_Ej1Y4_8ls1cjddJX9ekt8rEkocfHaGdaEc38FzA_Hj9XkCgK7HY)

To access your **.minecraft** folder, press **Win+R** and type the following. A folder should pop up and in it select **.minecraft**. Inside of that folder you should see another one at the top named **.clickcrystals.**

There are a few key components in your **.clickcrystals** folder. These include your config, clickcrystals log, profile data, profiles folder, and scripts folder. This wiki will be covering the **scripts folder** located in **.minecraft/.clickcrystals/scripts**.

![](https://lh7-us.googleusercontent.com/ip5bCt7T_vdKxhcB9JZXQr_HXzV1JzgXxPVRYMFTCqN8BpJMzf18PIiQwXEB7Qoyjs0O5iNs-H6zWSWFURKs67yDcuio7--Fm8_588J3f4u2BaW7ithcz1OVKwDgY9gf6U1Se8ohV6yAGev3zxZoH5U)


## Navigating With VSCode

VSCode provides a fast and easier way to navigate your folders and files. The auto bracket enclosure and indentation provides a smoother development experience. If you do not have VSCode installed, you can use their [web version](https://vscode.dev/).


## Opening ClickCrystals Folder In-Game

To use VSCode, you must first open a folder locally. To do this type the command **,folder** in chat. Remember that the default command prefix bind is set to **comma**.

![](https://lh7-us.googleusercontent.com/RD3A_q4r4baLgaCjndvEGEltAaQ4Dg9-9zGeQh9Cy5EJh0BwIWPZ28YhY_lur2EadYqIUWyn8gDrIit6ryh_WXHxRsaWuW1hauVm62DX3bFib0bX0zqefeLsw8B42MIOwJrcwih5oX1xN0YYz4z_X5k)

You can then open this folder to VSCode by clicking on the “Open Folder” button and then selecting the **.clickcrystals** folder.

![](https://lh7-us.googleusercontent.com/rrxdl9C-gJqpExDnXJbsRFqDoGi0LlM7tZd1L5ekR77QU2meLDO_d1eEfC0LCSTyjaHX1-XT2GgHdogc5WpCuI2dLIZr37oYy6vKHpG43MQ2IvjVoV7yMGsaJ-NjJrOTj68kKSEizSGomHceMivLjnI)


## Creating Script Files

Now that you have everything set up in VSCode, you can start creating your script files. To do this click on the “New File” icon at the top of the navigation bar.

![](https://lh7-us.googleusercontent.com/m-g--zDFEIo9WLEV5fjKCTZ_NOSgzw6qxoysHJhVcrRaPCtBMfTw4ykHCIKX1OU0VT3ZHVnfg_KQxxoF5_cDCRHj0OVq32GIX29zl5c5375gzhB5QBHWhKaf0y0NDdwAnhSWB3rkN5uec7a6AVoxODg)

Name the file whatever you want, but the convention is to have all lowercase with hyphens instead of spaces or underscores. The file name extension, however, remains as **.ccs** at all times.

![](https://lh7-us.googleusercontent.com/GUCGfWU5yt-pFyOpMWPX70j3hq83TNk1JiMUjtxo4TMOdgAb0PeZNMmZwRqYAUXeenKHcQ_5NCqgWLREjkpqoh5i1_qAD1jUCPx5VNOxdGGk2w0UxeH3lB7L40ps6aeBf6hjlfF2EVFfJ-KWFxQnjPE)

Once the file has been created, a preview would open to the right. Now you can start scripting! Remember to **Ctrl+S** to save any changes.


## Reloading Scripts

All script files can be reloaded by simply executing our custom client command **,ccs reload-scripts**

Do note that upon reloading scripts, all custom scripted modules will be disabled. Scripted modules save to the same config that other modules do. To avoid this, there is a new command **,reload** that reloads the entire ClickCrystals Client. This would reload all scripts along with the client, and turn back on the modules that were disabled before.

***


# ClickCrystals Script

CCS is an interpreted script language, meaning that it determines what each execution does before it runs and does not require compilation. This allows ClickCrystals users to easily reload or run their scripts in game.

All ClickCrystal scripts are run first thing upon game launch. This either includes the creation of new modules or other tasks such as saving the config or printing something into the console. If you want to execute scripts after launch, you can run the command **,ccs compile \<your script>**. If you want to execute a script file, **,ccs run \<file path>**.

Now, let’s dive deep into scripting.


## All Script Commands

|              |                                                                                                                                |                                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| **Category** | **Name**                                                                                                                       | **Description**                                                                                                       |
| Syntax       | [on](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.68ad8617vwvo)              | Registers an event listener.                                                                                          |
|              | [if](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.drvcx4ppbh6q)              | Evaluates an if statement.                                                                                            |
|              | [if\_not](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.drvcx4ppbh6q)         | Evaluates an if statement and tests if value is false.                                                                |
|              | [while](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.s7qlp26pq8nq)           | Loops a CCS block or line until the condition is false.                                                               |
|              | [while\_not](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.s7qlp26pq8nq)      | Loops a CCS block or line until the condition is true.                                                                |
|              | [execute](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.fsosf32qtl33)         | Executes any CCS script block or line.                                                                                |
|              | [execute\_random](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.t86h6x5ac07g) | Executes ONE RANDOM CCS script line from the next script block.                                                       |
|              | [loop](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.jda36zpg1qs9)            | Repeats a CCS block or line for the specified amount of times.                                                        |
|              | [loop\_period](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.e3tajwrc0y1)     | Repeats a CCS block or line for the specified amount of times, while also waiting a period before the next iteration. |
|              | [print](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.7dbp4thmr63c)           | Prints the next quoted message in the console.                                                                        |
|              | [throw](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.7dbp4thmr63c)           | Throws an exception (error) with the message from the next quoted message.                                            |
|              | [exit](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.rnpsxqns4k63)            | Exits the Java JVM with the specified exit code.                                                                      |
|              | [function](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.v8yhw1p7dxf5)        | Calls a script function with the specified name.                                                                      |
| Client       | [module](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.vc6hnel42q1j)          | Manages modules with the specified module id.                                                                         |
|              | [description](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.7dbp4thmr63c)     | Sets the description of the current script module to the next quoted message.                                         |
|              | [config](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.jq4n9f4d6g99)          | Manages the config for ClickCrystals.                                                                                 |
|              | [say](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.7dbp4thmr63c)             | Make the client type or execute the message of the next quote in chat.                                                |
|              | [send](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.7dbp4thmr63c)            | Direct messages the session user with the message of the next quote.                                                  |
|              | [notify](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.e7cyxneto106)          | Sends a notification to the session user with the specified stay time and the message of the next quoted message.     |
|              | [playsound](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.phh40zfa6bsp)       | Plays a sound to the client session user with the specified volume and pitch.                                         |
|              | [define](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.ltce9uul4i0b)          | Defines a specific object for the client. Mostly used for scripting.                                                  |
| Macros       | [drop](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.mdtadi58dwpz)            | Drop the item you have in your main hand with the specified amount.                                                   |
|              | [teleport](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.mcjf45p20j8u)        | Send a teleport packet to the server to change your position instantly.                                               |
|              | [velocity](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.mcjf45p20j8u)        | Send a velocity packet to the server to change your velocity                                                          |
|              | [turn\_to](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.pd8p24oxci6n)        | Slowly turn your head camera to a specified object in the world to simulate player input.                             |
|              | [snap\_to](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.pd8p24oxci6n)        | Snaps your head camera instantly to a specified object in the world. Does not simulate player input.                  |
|              | [damage](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.4uvkbh1488s8)          | Sends an attack packet to the nearest of the specified entity.                                                        |
|              | [switch](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.13tm22sxe8aw)          | Hotkeys to the specified item in your hotbar.                                                                         |
|              | [swap](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.8emvga7zys3q)            | Swap the item in your main hand with the one in your offhand.                                                         |
|              | [input](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.69cd2gahfhn9)           | Simulates a player input: attack, use, walk, etc...                                                                   |
|              | [gui\_drop](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.yjdedsqzlhuh)       | If inventory is opened, drop the specified item with the specified amount.                                            |
|              | [gui\_switch](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.jqka0cwa5lal)     | If inventory is opened, hover the cursor over the specified item.                                                     |
|              | [gui\_swap](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.jqka0cwa5lal)       | If inventory is opened, swap the specified item with your offhand item.                                               |
|              | [gui\_quickmove](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.jqka0cwa5lal)  | If inventory is opened, quickmove the specified item.                                                                 |


## Argument Abbreviation Key

|            |                                                                                                                                                                                    |                           |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **Symbol** | **Meaning**                                                                                                                                                                        | **Example**               |
| \*\*       | Argument format may not be uniform, some may require you to provide another one. A \[\*\*] prefix would indicate the argument is only needed for some specific previous arguments. | \*\*N                     |
| ..         | \[..] argument would indicate any CCS script block or line can follow after.                                                                                                       | ..                        |
| N          | \[N] argument indicates any decimal number.                                                                                                                                        | N                         |
| n          | \[n] argument indicates any whole number (integer).                                                                                                                                | n                         |
| +N         | \[+N] argument indicates an operator in front of a decimal number, there are NO SPACES between the two.                                                                            | +N                        |
| +n         | \[+n] argument indicates an operator in front of the whole number (integer), there are NO SPACES between the two.                                                                  | +n                        |
| ID         | \[ID] argument indicates minecraft identifiers. Prefix \[:] implies exact match, prefix \[#] implies match contains.                                                               | :diamond\_sword_Or_#sword |
| “”         | A quoted message                                                                                                                                                                   | “Hello World!”            |


## Script Blocks & Lines

_A script line is a singular script command. This could sometimes be chained using then-chains. A script block is a collection of one or more script lines surrounded by brackets. If a script block is typed all on one line, semicolons are needed at the end of each line to distinguish it from the rest in the block._

|                                                                                                                                                                                                   |                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A Script Line**                                                                                                                                                                                 | **A Script Block**                                                                                                                                                                                |
| ![](https://lh7-us.googleusercontent.com/zQbLYEoZXeswslqxC5IUAaa1STE0mIG3jZkclNn6qdGT-EMFiP0uGCJetPL9P1kDmh5xYuajM-lKz9NfPbGYAv-yHPXLoCwl84UbJyvFdfD2f7ggg9dwGyYg5nfINhrnV3bSWwdqMuTCAz-Edn7lLHw) | ![](https://lh7-us.googleusercontent.com/2WXKDV5a4zwBALDt5e8ckjjxlFVadZPpllWCte6AyuByOW2wy8KF96sFZXCw51JZ88ttgSSzS7V4Qpuf95kO75EdNo68iZPxuwiQEppW0I7U4KHAziUE0QCHSxsNC19UxD5qKdc2z3Q4uIP6pjCPyt8) |


## Declaring a Custom Module![](https://lh7-us.googleusercontent.com/1rW-jhQEb1csq-oLXdaYFLZxIuQ-z_mxdBLu9xLb63q13QIFnO3l5JgAb-B8vFH3ZvW2w4kKYm1_R5D73Pj02nscYvkwoV-1qVqpUJFEdTpia_Dh-h_rhVOuC8EvaWMaIU9LvYW-UU3qUd6HBDi34wc)

_All custom modules have a module id and a description to start off with. A module id is a singular lower-case string with hyphens instead of spaces. A description is surrounded by quotations. Both of these elements can be declared using the “_[_define_](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.ltce9uul4i0b)_” command._





## Script Abbreviations & Aliases

_Sometimes some script commands may be a hassle to type for what it’s worth, so there are a few abbreviations that could come in handy._

_Here’s a table of them:_

|                    |                  |
| ------------------ | ---------------- |
| **Pattern**        | **Abbreviation** |
| if\_not            | !if              |
| while\_not         | !while           |
| function           | func             |
| description        | desc             |
| define             | def              |
| define description | def desc         |
| define function    | def func         |


### Command: on

_Registers an event listener._


#### All Events & Emissions

|                 |                                 |                                                                        |               |
| --------------- | ------------------------------- | ---------------------------------------------------------------------- | ------------- |
| **Name**        | **Usage**                       | **Example**                                                            | **Emission**  |
| right\_click    | on right\_click ..              | on right\_click { send "Hello world!"; }                               | pre           |
| left\_click     | on left\_click ..               | on left\_click { send "Hello World!"; }                                | pre           |
| middle\_click   | on middle\_click ..             | on middle\_click { send "Hello World!"; }                              | pre           |
| right\_release  | on right\_release ..            | on right\_release { send "Hello world!"; }                             | pre           |
| left\_release   | on left\_release ..             | on left\_release { send "Hello World!"; }                              | pre           |
| middle\_release | on middle\_release ..           | on middle\_release { send "Hello World!"; }                            | pre           |
| place\_block    | on place\_block ..              | on place\_block { if holding :dirt { send "Hello World!"; } }          | pre           |
| break\_block    | on break\_block ..              | on break\_block { if target\_block :dirt { send "Hello World!"; } }    | post          |
| punch\_block    | on punch\_block ..              | on punch\_block { if target\_block :dirt { send "Hello World!"; } }    | pre           |
| interact\_block | on interact\_block ..           | on interact\_block { if target\_block :dirt { send "Hello World!"; } } | pre           |
| tick            | on tick ..                      | on tick { send "Hello World!"; }                                       | post          |
| item\_use       | on item\_use ..                 | on item\_use { send "Hello World!"; }                                  | pre           |
| item\_consume   | on item\_consume                | on item\_consume { send "Hello World!"; }                              | pre           |
| totem\_pop      | on totem\_pop ..                | on totem\_pop { send "Hello World!"; }                                 | post          |
| module\_enable  | on module\_enable ..            | on module\_enable { send "Hello World!"; }                             | post          |
| module\_disable | on module\_disable ..           | on module\_disable { send "Hello World!"; }                            | post          |
| move\_pos       | on move\_pos ..                 | on move\_pos { send "Hello World!"; }                                  | pre           |
| move\_look      | on move\_look ..                | on move\_look { send "Hello World!"; }                                 | pre           |
| key\_press      | on key\_press \*\*key ..        | on key\_press e { send "Hello World!"; }                               | pre           |
| key\_release    | on key\_release \*\*key ..      | on key\_release e { send "Hello World!"; }                             | pre           |
| damage          | on damage ..                    | on damage { send "Hello World!"; }                                     | post          |
| respawn         | on respawn ..                   | on respawn { send "Hello World!"; }                                    | post          |
| death           | on death ..                     | on death { send "Hello World!"; }                                      | post          |
| game\_join      | on game\_join ..                | on game\_join { send "Hello World!"; }                                 | pre           |
| game\_leave     | on game\_leave ..               | on game\_leave { send "Hello World!"; }                                | pre           |
| chat\_send      | on chat\_send \*\*message ..    | on chat\_send "real" { send "Hello World!"; }                          | pre           |
| chat\_receive   | on chat\_receive \*\*message .. | on chat\_receive "real" { send "Hello World!"; }                       | post          |


### Command: if, if\_not

_Evaluates an if statement._


#### All Conditions & Examples

|                   |                                                                                                                                              |                                                                 |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Name**          | **Usage**                                                                                                                                    | **Example**                                                     |
| holding           | if holding \*\*ID ..                                                                                                                         | if holding :diamond { send "Hello World!"; }                    |
| off\_holding      | if off\_holding \*\*ID ..                                                                                                                    | if off\_holding :diamond { send "Hello World!"; }               |
| inventory\_has    | if inventory\_has \*\*ID ..                                                                                                                  | if inventory\_has :diamond { send "Hello World!"; }             |
| hotbar\_has       | if hotbar\_has \*\*ID ..                                                                                                                     | if hotbar\_has :diamond { send "Hello World!"; }                |
| target\_block     | if target\_block \*\*ID ..                                                                                                                   | if target\_block :diamond\_block { send "Hello World!"; }       |
| target\_entity    | if target\_entity \*\*ID ..                                                                                                                  | if target\_entity :creeper { send "Hello World!"; }             |
| targeting\_entity | if targeting\_entity ..                                                                                                                      | if targeting\_entity { send "Hello World!"; }                   |
| targeting\_block  | if targeting\_block ..                                                                                                                       | if targeting\_block { send "Hello World!"; }                    |
| input\_active     | if input\_active \*\*[input](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.mepejugzm16c) .. | if input\_active attack { send "Hello World!"; }                |
| block\_in\_range  | if block\_in\_range \*\*ID \*\*N ..                                                                                                          | if block\_in\_range #diamond\_ore 16.0 { send "Hello World!"; } |
| entity\_in\_range | if entity\_in\_range \*\*ID \*\*N ..                                                                                                         | if entity\_in\_range :zombie 16.0 { send "Hello World!"; }      |
| attack\_progress  | if attack\_progress \*\*+N ..                                                                                                                | if attack\_progress >=0.9 { send "Hello World!"; }              |
| health            | if health \*\*+N ..                                                                                                                          | if health >=20.0 { send "Hello World!"; }                       |
| armor             | if armor \*\*+N ..                                                                                                                           | if armor >=20.0 { send "Hello World!"; }                        |
| pos\_x            | if pos\_x \*\*+N ..                                                                                                                          | if pos\_x >=20.0 { send "Hello World!"; }                       |
| pos\_y            | if pos\_y \*\*+N ..                                                                                                                          | if pos\_y >=20.0 { send "Hello World!"; }                       |
| pos\_z            | if pos\_z \*\*+N ..                                                                                                                          | if pos\_z >=20.0 { send "Hello World!"; }                       |
| module\_enabled   | if module\_enabled \*\*a-module-id ..                                                                                                        | if module\_enabled armor-hud { send "Hello World!"; }           |
| module\_disabled  | if module\_disabled \*\*a-module-id ..                                                                                                       | if module\_disabled armor-hud { send "Hello World!"; }          |
| block             | if block \*\*N \*\*N \*\*N \*\*ID ..                                                                                                         | if block ^ ^ ^1 :diamond\_block { send "Hello World!"; }        |
| dimension         | if dimension \*\*dimension\_name ..                                                                                                          | if dimension the\_nether { send "Hello World!"; }               |
| effect\_duration  | if effect\_duration \*\*ID \*\*+N ..                                                                                                         | if effect\_duration :poison >=1 { send "Hello World!"; }        |
| effect\_amplifier | if effect\_amplifier \*\*ID \*\*+N ..                                                                                                        | if effect\_amplifier :poison >=1 { send "Hello World!"; }       |
| in\_game          | if in\_game ..                                                                                                                               | if in\_game { send "I'm in the world, but I could be AFK."; }   |
| playing           | if playing ..                                                                                                                                | if playing { send "I'm in the world and not AFK."; }            |
| chance\_of        | if chance\_of \*\*N ..                                                                                                                       | if chance\_of 50 { send "A 50/50 chance!"; }                    |


#### All Conditions & Meanings

|                   |                                                                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**          | **Meaning and What For**                                                                                                                           |
| holding           | If the player is holding this item in main hand                                                                                                    |
| off\_holding      | If the player is holding this item in off hand                                                                                                     |
| inventory\_has    | If the player’s inventory has this item                                                                                                            |
| hotbar\_has       | If the player’s hotbar has this item                                                                                                               |
| target\_block     | If the player is targeting this block                                                                                                              |
| target\_entity    | If the player is targeting this entity                                                                                                             |
| targeting\_entity | If the player is targeting any entity                                                                                                              |
| targeting\_block  | If the player is targeting any block                                                                                                               |
| input\_active     | If the player has this [input ](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.mepejugzm16c)active |
| block\_in\_range  | If the player is around this block within this range                                                                                               |
| entity\_in\_range | If the player is around this entity within this range                                                                                              |
| attack\_progress  | If the player’s attack cooldown is this range                                                                                                      |
| health            | If the player’s health value is this range                                                                                                         |
| armor             | If the player’s armor value is this range                                                                                                          |
| pos\_x            | If the player’s x position is this range                                                                                                           |
| pos\_y            | If the player’s y position is this range                                                                                                           |
| pos\_z            | If the player’s z position is this range                                                                                                           |
| module\_enabled   | If the client has this module enabled                                                                                                              |
| module\_disabled  | If the client has this module disabled                                                                                                             |
| block             | If the client world has this block at this x, y, z coordinates                                                                                     |
| dimension         | If the player is in this dimension (overworld, the\_nether, the\_end)                                                                              |
| effect\_duration  | If the player has this effect with duration in this range                                                                                          |
| effect\_amplifier | If the player has this effect with amplifier in this range                                                                                         |
| in\_game          | If the player is inside of a world or a multiplayer server, but could be afk.                                                                      |
| playing           | If the player is inside of a world or a multiplayer server and not afk.                                                                            |
| chance\_of        | A random chance in %                                                                                                                               |


### Command: while, while\_not

_Loops a script block or line until a condition is not met._


#### All Conditions & Examples

|                   |                                                 |                                                                         |
| ----------------- | ----------------------------------------------- | ----------------------------------------------------------------------- |
| **Name**          | **Usage**                                       | **Example**                                                             |
| holding           | while \*\*N holding \*\*ID ..                   | while 0.05 holding :diamond { send "Hello World!"; }                    |
| off\_holding      | while \*\*N off\_holding \*\*ID ..              | while 0.05 off\_holding :diamond { send "Hello World!"; }               |
| inventory\_has    | while \*\*N inventory\_has \*\*ID ..            | while 0.05 inventory\_has :diamond { send "Hello World!"; }             |
| hotbar\_has       | while \*\*N hotbar\_has \*\*ID ..               | while 0.05 hotbar\_has :diamond { send "Hello World!"; }                |
| target\_block     | while \*\*N target\_block \*\*ID ..             | while 0.05 target\_block :diamond\_block { send "Hello World!"; }       |
| target\_entity    | while \*\*N target\_entity \*\*ID ..            | while 0.05 target\_entity :creeper { send "Hello World!"; }             |
| targeting\_entity | while \*\*N targeting\_entity ..                | while 0.05 targeting\_entity { send "Hello World!"; }                   |
| targeting\_block  | while \*\*N targeting\_block ..                 | while 0.05 targeting\_block { send "Hello World!"; }                    |
| input\_active     | while \*\*N input\_active \*\*input ..          | while 0.05 input\_active attack { send "Hello World!"; }                |
| block\_in\_range  | while \*\*N block\_in\_range \*\*ID \*\*N ..    | while 0.05 block\_in\_range #diamond\_ore 16.0 { send "Hello World!"; } |
| entity\_in\_range | while \*\*N entity\_in\_range \*\*ID \*\*N ..   | while 0.05 entity\_in\_range :zombie 16.0 { send "Hello World!"; }      |
| attack\_progress  | while \*\*N attack\_progress \*\*+N ..          | while 0.05 attack\_progress >=0.9 { send "Hello World!"; }              |
| health            | while \*\*N health \*\*+N ..                    | while 0.05 health >=20.0 { send "Hello World!"; }                       |
| armor             | while \*\*N armor \*\*+N ..                     | while 0.05 armor >=20.0 { send "Hello World!"; }                        |
| pos\_x            | while \*\*N pos\_x \*\*+N ..                    | while 0.05 pos\_x >=20.0 { send "Hello World!"; }                       |
| pos\_y            | while \*\*N pos\_y \*\*+N ..                    | while 0.05 pos\_y >=20.0 { send "Hello World!"; }                       |
| pos\_z            | while \*\*N pos\_z \*\*+N ..                    | while 0.05 pos\_z >=20.0 { send "Hello World!"; }                       |
| module\_enabled   | while \*\*N module\_enabled \*\*a-module-id ..  | while 0.05 module\_enabled armor-hud { send "Hello World!"; }           |
| module\_disabled  | while \*\*N module\_disabled \*\*a-module-id .. | while 0.05 module\_disabled armor-hud { send "Hello World!"; }          |
| block             | while \*\*N block \*\*N \*\*N \*\*N \*\*ID ..   | while 0.05 block ^ ^ ^1 :diamond\_block { send "Hello World!"; }        |
| dimension         | while \*\*N dimension \*\*dimension\_name ..    | while 0.05 dimension the\_nether { send "Hello World!"; }               |
| effect\_duration  | while \*\*N effect\_duration \*\*ID \*\*+N ..   | while 0.05 effect\_duration :poison >=1 { send "Hello World!"; }        |
| effect\_amplifier | while \*\*N effect\_amplifier \*\*ID \*\*+N ..  | while 0.05 effect\_amplifier :poison >=1 { send "Hello World!"; }       |
| in\_game          | while \*\*N in\_game ..                         | while 0.05 in\_game { send "I'm in the world, but I could be AFK."; }   |
| playing           | while \*\*N playing ..                          | while 0.05 playing { send "I'm in the world and not AFK."; }            |
| chance\_of        | while \*\*N chance\_of \*\*N ..                 | while 0.05 chance\_of 50 { send "A 50/50 chance!"; }                    |


#### All Conditions & Meanings

|                   |                                                                               |
| ----------------- | ----------------------------------------------------------------------------- |
| **Name**          | **Meaning and What For**                                                      |
| holding           | If the player is holding this item in main hand                               |
| off\_holding      | If the player is holding this item in off hand                                |
| inventory\_has    | If the player’s inventory has this item                                       |
| hotbar\_has       | If the player’s hotbar has this item                                          |
| target\_block     | If the player is targeting this block                                         |
| target\_entity    | If the player is targeting this entity                                        |
| targeting\_entity | If the player is targeting any entity                                         |
| targeting\_block  | If the player is targeting any block                                          |
| input\_active     | If the player has this input active                                           |
| block\_in\_range  | If the player is around this block within this range                          |
| entity\_in\_range | If the player is around this entity within this range                         |
| attack\_progress  | If the player’s attack cooldown is this range                                 |
| health            | If the player’s health value is this range                                    |
| armor             | If the player’s armor value is this range                                     |
| pos\_x            | If the player’s x position is this range                                      |
| pos\_y            | If the player’s y position is this range                                      |
| pos\_z            | If the player’s z position is this range                                      |
| module\_enabled   | If the client has this module enabled                                         |
| module\_disabled  | If the client has this module disabled                                        |
| block             | If the client world has this block at this x, y, z coordinates                |
| dimension         | If the player is in this dimension (overworld, the\_nether, the\_end)         |
| effect\_duration  | If the player has this effect with duration in this range                     |
| effect\_amplifier | If the player has this effect with amplifier in this range                    |
| in\_game          | If the player is inside of a world or a multiplayer server, but could be afk. |
| playing           | If the player is inside of a world or a multiplayer server and not afk.       |
| chance\_of        | A random chance in %                                                          |


### Command: execute

_Executes a script block or line. Most of the time this is used as an execution for script blocks as script lines can be executed individually._

|            |                                             |
| ---------- | ------------------------------------------- |
| **Usage**  | **Example**                                 |
| execute .. | execute { send “Hello World”; send “Lol”; } |


### Command: execute\_random

_In a script block, choose a random line in it and execute it._

|                    |                                                     |
| ------------------ | --------------------------------------------------- |
| **Usage**          | **Example**                                         |
| execute\_random .. | execute\_random { send “Hello World”; send “Lol”; } |


### Command: loop

_Execute a script line or block N times._

|               |                                 |
| ------------- | ------------------------------- |
| **Usage**     | **Example**                     |
| loop \*\*N .. | loop 10 { send “Hello World”; } |


### Command: loop\_period

_Execute a script line or block Ntimes times with a period of Nperiod seconds._

|                                            |                                           |
| ------------------------------------------ | ----------------------------------------- |
| **Usage**                                  | **Example**                               |
| loop\_period \*\*_Ntimes_ \*\*_Nperiod_ .. | loop\_period 10 1 { send “Hello World”; } |


### Command: send, throw, say, description, print

_Does something with the next quoted message._

|             |                                                    |                            |
| ----------- | -------------------------------------------------- | -------------------------- |
| **Command** | **Action**                                         | **Example**                |
| send        | Sends the message to the client                    | send “Hello world!”        |
| throw       | Throws an exception/error with with the message    | throw “Hello world!”       |
| say         | Say the message in chat to the server              | say “Hello world!”         |
| description | Sets the current module description to the message | description “Hello world!” |
| print       | Prints the message in console/log                  | print “Hello world!”       |


### Command: exit

Exits the Java JVM with the specified exit code.

|            |             |
| ---------- | ----------- |
| **Usage**  | **Example** |
| exit \*\*n | exit -1     |


### Command: module

Manages modules

|              |                              |                              |
| ------------ | ---------------------------- | ---------------------------- |
| **Argument** | **Usage**                    | **Example**                  |
| create       | module create \*\*module-id  | module create kill-aura      |
| enable       | module enable \*\*module-id  | module enable click-crystal  |
| disable      | module disable \*\*module-id | module disable click-crystal |




### Command: function

Calls a defined function in the current script file.

|                   |                                    |
| ----------------- | ---------------------------------- |
| **Usage**         | **Example**                        |
| function \*\*name | function _anyDeclaredFunctionName_ |

To define or declare a function, [see the define command](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.ltce9uul4i0b).


### Command: define

Defines an object

|              |                             |                                                                        |
| ------------ | --------------------------- | ---------------------------------------------------------------------- |
| **Argument** | **Usage**                   | **Example**                                                            |
| function     | define function \*\*name .. | define function _anyFunctionName { send “Hello World!”; send “Lol”; }_ |
| description  | define description ””       | define description “This is a description”                             |
| module       | define module \*\*module-id | define module new-module                                               |


### Command: config

Manages your current configuration profile.

|              |               |               |
| ------------ | ------------- | ------------- |
| **Argument** | **Usage**     | **Example**   |
| save         | config save   | config save   |
| load         | config load   | config load   |
| reload       | config reload | config reload |


### Command: notify

Sends a notification to the client

|                 |                        |
| --------------- | ---------------------- |
| **Usage**       | **Example**            |
| notify \*\*N ”” | notify 3 “Hello World” |


### Command: playsound

Plays a sound to the client with Nvolume volume and Npitch pitch.

|                                         |                                |
| --------------------------------------- | ------------------------------ |
| **Usage**                               | **Example**                    |
| playsound \*\*ID \*\*Nvolume \*\*Npitch | playsound #trident.throw 1 0.1 |


### Command: input

Simulates a player input

|                                                                                                                                      |              |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------ |
| **Usage**                                                                                                                            | **Example**  |
| input \*\*[input\_name](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.mepejugzm16c) | input attack |


#### All Input Names

|                |                                            |                                            |
| -------------- | ------------------------------------------ | ------------------------------------------ |
| **Input Name** | **Action**                                 | **Conditional**                            |
| attack         | Attacks with current hand item             | If player is holding down attack key       |
| use            | Uses current hand item                     | If player is holding down use key          |
| forward        | Presses forward key for 10 ticks           | If player is holding down forward key      |
| backward       | Presses backward key for 10 ticks          | If player is holding down backward key     |
| strafe\_left   | Presses left key for 10 ticks              | If player is holding down left key         |
| strafe\_right  | Presses right key for 10 ticks             | If player is holding down right key        |
| jump           | Jumps                                      | If player is holding down jump key         |
| sprint         | Turns on toggle sprint then presses sprint | If player is sprinting                     |
| sneak          | Presses sneak key for 10 ticks             | If player is sneaking                      |
| lock\_cursor   | Locks your cursor                          | If player’s cursor is locked               |
| unlock\_cursor | Unlocks your cursor                        | If player’s cursor is unlocked             |
| left           | Presses left mouse button                  | If player’s left mouse button is clicked   |
| right          | Presses right mouse button                 | If player’s right mouse button is clicked  |
| middle         | Pressed middle mouse button                | If player’s middle mouse button is clicked |
| inventory      | Opens inventory if closed, closes if open. | If players inventory is open               |




### Command: gui\_switch, gui\_swap, gui\_quickmove

Manages inventory

|                |                       |                                    |
| -------------- | --------------------- | ---------------------------------- |
| **Command**    | **Usage**             | **Example**                        |
| gui\_switch    | gui\_switch \*\*ID    | gui\_switch :totem\_of\_undying    |
| gui\_swap      | gui\_swap\*\*ID       | gui\_swap :totem\_of\_undying      |
| gui\_quickmove | gui\_quickmove \*\*ID | gui\_quickmove :totem\_of\_undying |


### Command: gui\_drop

Drops a certain item type with N amount, or “al”l for the entire stack.

|                        |                     |
| ---------------------- | ------------------- |
| **Usage**              | **Example**         |
| gui\_drop \*\*ID \*\*N | gui\_drop :dirt 45  |
| gui\_drop \*\*ID all   | gui\_drop :dirt all |


### Command: switch

Hotkeys to a certain item in the hotbar, or “back” to the previous slot.

|               |               |
| ------------- | ------------- |
| **Usage**     | **Example**   |
| switch \*\*ID | switch #totem |
| switch back   | switch back   |





### Command: swap

Swaps current hand item with offhand item.

|           |             |
| --------- | ----------- |
| **Usage** | **Example** |
| swap      | swap        |


### Command: turn\_to, snap\_to

Slowly turn to or snap instantly to a target, then when done, execute a callback.

|                                                                                                                                                                   |                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Usage**                                                                                                                                                         | **Example**                                        |
| turn\_to \*\*[filtered\_target\_type](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.drq4vmsvc224) \*\*ID then .. | turn\_to nearest\_entity :player then input attack |
| turn\_to \*\*[singular\_target\_type](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.drq4vmsvc224) then ..        | turn\_to any\_block then input use                 |





#### All Target Types

|                           |                                          |
| ------------------------- | ---------------------------------------- |
| **Filtered Target Types** | **Description**                          |
| nearest\_entity           | Nearest entity, but specifies which type |
| nearest\_block            | Nearest block, but specifies which type  |
| **Singular Target Types** |                                          |
| any\_block                | Nearest block of any type                |
| any\_entity               | Nearest entity of any type               |


### Command: damage

Sends a damage packet to the server

|                                                                                                                                                               |                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| **Usage**                                                                                                                                                     | **Example**                     |
| damage \*\*[filtered\_target\_type](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.drq4vmsvc224) \*\*ID \*\*N | damage nearest\_entity :creeper |
| damage \*\*[singular\_target\_type](https://docs.google.com/document/d/1S6KsBGq7zUvMBJRfUI_S0BDn9SPHDZ_zN5tIXILWE6k/edit#heading=h.drq4vmsvc224) \*\*N        | damage any\_entity              |


### Command: drop

Drops the current hand item for N amount, or all for the entire stack.

|            |             |
| ---------- | ----------- |
| **Usage**  | **Example** |
| drop \*\*N | drop 32     |
| drop all   | drop all    |


### Command: velocity, teleport

Modify movement/position

|                                  |                     |
| -------------------------------- | ------------------- |
| **Usage**                        | **Example**         |
| teleport \*\*\~N \*\*\~N \*\*\~N | teleport \~ \~10 \~ |
| velocity \*\*\~N \*\*\~N \*\*\~N | velocity ^ ^ ^3     |

\~N is a very special kind of decimal argument that allows: 

- \~ to represent relativity position-wise

- ^ to represent relativity vector-wise





## Our Example Scripts

Here are some of our working example scripts provided by the community:


```
def module silk-touch
def desc "Makes any tool silk touch - I_Got_You_Dead"

on module_enable {
   say "I just made my tool silk touch, this is not possible and I will now crash my game."
   module disable silk-touch
   exit -1
}
```

```
def module potion-switch
def desc "Right click your sword to throw a potion"

on right_click if playing if holding #sword {
   switch #splash_potion
   wait 0.05 !if holding #sword {
      switch #sword
   }
}
```

```
def module command-macros
def desc "All kinds of command macros, add more in the script file!"

on key_press j if playing say /spawn
on key_press k if playing say /home home
on key_press l if playing say /dupe
```

```
def module right-click-aim
def desc "Real not hax"

on right_click if playing {
   if holding #sword {
  	turn_to nearest_entity :player then {
         if attack_progress >=0.9 input attack
      }
   }
}
```
