
# ClickCrystalsScript
aka ClickScript or CCS- a fast and easy way to create modules from simple swapping, to selective interactions in game! CCS consists of a lot of CCS commands, and can be either executed separately or together in a .ccs file, like a Minecraft datapack!

Not enough modules? Your wonderful ideas aren't getting accepted? Want private features but don't know how to code? No worries, make your own modules with ClickCrystalsScripts (CCS)!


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
| if | Runs a CCS command line if condition satisfies | if `<condition type>` `<value>` | `if holding :diamond say Got a diamond`, `if target_block #glass say Glass` |
| if_not | Runs a CCS command line if condition DOES NOT satisfy | if_not `<condition type>` `<value>` | `if_not target_entity :player say Not looking at player` |
| send | Sends a message to the client player | send `<message>` | `send Hello World!` |

















 
