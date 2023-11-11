
# ClickCrystalsScript
aka ClickScript or CCS- a fast and easy way to create modules from simple swapping, to selective interactions in game! CCS consists of a lot of CCS commands, and can be either executed separately or together in a .ccs file, like a Minecraft datapack!

Not enough modules? Your wonderful ideas aren't getting accepted? Want private features but don't know how to code? No worries, make your own modules with ClickCrystalsScripts (CCS)!


## CCS Command Arguments
CCS Command Lines have a variety of commands with their own specific arguments. Below is a table of arguments and their behaviors.

| Argument | Description | Possible values |
|:-|:-|:-|
| `<CCS args...>` | Any command line | Any CCS command line |
| `<N>` | A number | Decimal or whole number depending on the command line | 
| `<item>`, `<block>` | An item, `:` means direction name, `#` means name contains | `#sword`, `#totem`, `:totem_of_undying`, `#glass`, etc. |
| `<message>` | A string | Any string/text |
| `<input>` | User input type | `attack`, `use`, `forward`, `backward`, `strafe_left`, `strafe_right` |
| `<event>` | Event listener type | `left_click`, `right_click`, `middle_click`, `left_release`, `right_release`, `middle_release`, `break_block`, `place_block`, `interact_block`, `punch_block`, `tick` |
| `<condition type>` | Conditions for blocks and items | `inventory_has`, `hotbar_has`, `target_block`, `target_entity`, `holding` |
| module: `<action>` | Module action | `create`, `enable`, `disable` |
| module: `<name>` | A module ID, spaces should be `-` instead, all lowercase letters | `custom-module`, `new-module`, etc. |


## CCS Command Lines
Below is a table of current CCS command lines that are available for custom module or util development.

| Command | Description | Usage | Example |
|:-|:-|:-|:-|
| exit | Crashes the program | exit `<exit code>` | `exit -1` |
| print | Prints something into the console | print `<message>` | `print Hello World!` |
| throw | Throws an error in the console | throw `<message>` | `throw You can't do that!` |
| execute | Runs any CCS command line | execute `<CCS args...>` | `execute print Hello World!` |
| loop | Loops any CCS command line N times | loop `<N>` `<CCS args...>` | `loop 5 print Hello World!` |
| module | Module management | module `<action>` `<name>` | `module create my-first-module`, `module enable anchor-switch` |
| description | Sets custom module's description | description `<message>` | `description This is my first module!` |
| on | Registers an event listener | on `<event>` `<CCS args...>` | `on right_click if holding :diamond send This diamond is shiny!` |
| switch | Searches for an item in your hotbar | switch `<item>` | `switch :end_crystal`, `switch #sword` |
| say | Says or executes a command in chat | say `<message>` | `say Hello everyone`, `say /give @s diamond 64` |
| input | Simulates a user input | input `<input>` | `input attack`, `input use`, `input forward`, `input strafe_left` |
| wait | Waits for N seconds before running a CCS command line | wait `<N>` `<CCS args...>` | `wait 0.5`, `wait 3.7`, `wait 1` |
| if | Runs a CCS command line if condition satisfies | if `<condition type>` `<item/block>` | `if holding :diamond say Got a diamond`, `if target_block #glass say Glass` |
| if_not | Runs a CCS command line if condition DOES NOT satisfy | if_not `<condition type>` `<item/block>` | `if_not target_entity :player say Not looking at player` |
| send | Sends a message to the client player | send `<message>` | `send Hello World!` |
















 
