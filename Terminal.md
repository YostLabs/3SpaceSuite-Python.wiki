The **Terminal** tab of a connected sensor allows sending ascii commands directly to the sensor and viewing responses. The terminal can also save off multiple **Macros** to allow faster configuration or access to frequently used actions.

# Terminal
The terminal can be sent commands via the **Command** text input. After typing in a command, it can be sent either by clicking the **Send** button, or pressing *Enter* on your keyboard. Any command entered into the terminal will be displayed, as well as its response. The *Up/Down Arrow Keys* can be used to go through the history of sent commands to more easily send recent commands.

General Command Structure:
* ':' followed by command number.
  * EX: ":0" gets the tared orientation as a quaternion.
* ';' followed by a valid command number.
  * Same as ':', but also returns enabled header information
* '?' followed by a setting key.
  * EX: "?timestamp" retrieves the current time.
* '!' followed by a setting key and its new value.
  * EX: "!timestamp=0" sets the system time to 0.

For more information on sending commands, check the [user manual](https://yostlabs.com/wp-content/uploads/pdf/tss-3_manual_rev1.0.pdf#h.81fhyngma57w).

## Demo
![](https://github.com/YostLabs/3SpaceSuite-Python/blob/main/docs/assets/gifs/TerminalWindow.gif)

# Macros
Macros are named buttons that when clicked send pre-configured text/commands to the terminal. To create/remove/edit macros, press the *Gear* icon on the far right-hand side of the **Macros** field. Here you can select existing macros on the left hand side to edit their name and/or text. You can press the **Remove** button to delete the currently selected macro, or the **Add** button to create a new macro. The *Up* and *Down* arrow buttons can also be used to reposition the selected macro in the list. The order the macros are in the list will also determine the order they are shown in the macro bar.

**Note:** A feature to allow importing macros is currently being worked on. In the meantime, macros can be transferred between computers by transferring the `terminal_macros.json` setting file. This file is located in `AppData\Roaming\{user}\TSSv3_Suite\settings` on Windows.

## Creating Macros
![](https://github.com/YostLabs/3SpaceSuite-Python/blob/main/docs/assets/gifs/CreateMacro.gif)

## Reordering Macros
![](https://github.com/YostLabs/3SpaceSuite-Python/blob/main/docs/assets/gifs/MacroReorder.gif)


