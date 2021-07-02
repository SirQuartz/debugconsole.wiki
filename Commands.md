### Opening The Console
in order to open the console simply press the "debug" action. This will make the console appear or disappear if it's already visible. When the console is brought up it pauses the game, and when it's closed it unpauses the game.

### Using Commands
Commands work in a prefix-command system, that is you type the prefix, followed by a space, followed by the command/value you wish to alter. Some commands are just the prefix, like the `help` command. Others, like the `cr` command, expect a value to input.

There are several commands that the console will accept. You can consult the built-in help menu by opening the console and typing the `help` command and pressing enter. This will make a window popup with all the commands available.

![Help Command](https://raw.githubusercontent.com/SirQuartz/debugconsole/main/screenshots/Debug%20help.PNG)

Capitalization is ignored for commands and so is trailing and leading spaces. If an unknown command is entered it will simply be ignored. Regardless of the command entered it will be printed to the output log just above the input line (except the `clear` command which clears itself in the process).

### Variables
There are three exported variables on the "Input" control that comes with this addon to extend/modify its functionality. First is the `enable_console` variable which will either enable or disable the console in-game. By default, it's enabled. The second is the `mouse_visible_on_unpause` variable which will either make the mouse visible or invisible when the console is closed. By default, it's enabled. Regardless of this setting, the mouse is made temporarily visible any time the console is opened. The third setting is `user_space` which when enabled will make the console save screenshots to the `user://` space. If it's disabled it will save to the `res://` space instead. By default it's disabled.