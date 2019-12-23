# Configuration
Invoker uses JSON file format for configuration. Settings directory is %USERPROFILE%\.invoker\. There are global settings stored in InvokerSettings.json and env specific settings in json files with extension .env.json. Out of box there is a default.env.json present. These files are copied from installation directory to user profile upon first use and not overwritten.<br>

Each settings JSON file (global or environment specific) has two primary fields "properties" and "invokes". Properties section stores the map(string to string) of properties. Invokes section is an array of invoke each defining set of commands to run when invoked.<br>

## Properties
Data for Invoker command can come from 4 sources, either property value defined in properties section of environment and global settings, environmental variables, variables from command execution output or special variables. Variables in invoke definitions are replaced with the properties and variables right before triggering/executing an invoke. Properties defined in environment's settings have higher priority over global settings' properties.

Properties from the properties section can be used to define invokes using a ${<variable_name>} syntax.<br>
Environment variables can be access using the syntax $env{<env_variable_name>}.<br>
Variables from execution output and special variables can be accessed using $var{<variable_name>} syntax.<br>

Special variables available as of now are listed as follows<br>
"_invoker_general_properties_file" : replaced by the full path to the general settings file.<br>
"_invoker_environment_settings_file" : replaced by the full path of the current environment's settings file.<br>
"_specialChar_newLine" : replaced by newline character.<br>
"_specialChar_backspace" : replaced by bask-space character.<br>
"_specialChar_escape" : replaced by escape character.<br>

## Invokes
Invoke defines what you want to be executed when invoked. Any invokes defined in the environment's configuration file will add to the list of invokes. Overriding global invokes (addressed by name) is not yet implemented and will cause Invoker to crash.

Invokes can have the following fields.<br>
<br>
. name: String depicting the name of the invoke. This must be unique.<br>
<br>
. description: String depicting the description of the invoke.<br>
<br>
. hotkeyString (optional): The hotkey combination in string format to invoke this command. If hotkey field is also      provided this is ignored. Keep in mind that hotkeyString /hotkey field should use a unique hotkey combination. Hotkeys are enabled by clicking on enable hotkeys in the UI.<br>
<br>
. hotkey(optional): The hotkey object which has two integer fields named "key" and "modifier" indicated the key code and modifier combination for the hotkey.<br>
<br>
. enableButton (optional): boolean true of false indicating whether a button should be displayed in the UI for this invoke. By default false. All commands are added to the invokes combo box so even if a button is not added for an invoke, it can be invoked via selecting the command from combo box and clicking execute or by using the hotkey directly.<br>
<br>
. commands  Invoke has an array of command objects to be invoked. Command object schema is documented below
"type": This field as a string and can be one among "exec" (executable),  "reloadSettings" (reloads Invoker settings) , "toggleShowInvokerWindow" (toggles Invoker's visibility) and "info" (to display some comments to the user.<br>
"comments": This string field is displayed as the message if type is "info".<br>
"path": This string field is the path of the executable if type is "exec".<br>
"args" : This string array is the list of arguments to be passed to the executable. Can be an empty array.<br>
"shell": This optional boolean field indicates if executable is to be invoked from the OS shell. Defaults to false.<br>
"env": This optional map(string to string) field maps environment variables to be set for the executable.<br>
"waitForExit": This optional boolean field indicates whether to wait for command to complete. Default is false.<br>
"saveOutput": This optional boolean field indicates whether to save the output to an output variable for further use. Using this option makes Invoker wait for command regardless of value of "waitForExit" field.<br>
"outputProperty": This optional string field is the name of the field where output property value is to be saved. Defaults to "exec.out".<br>
"hideWindow": This optional boolean field indicates whether to hide the executable window. Defaults to false. Don't hide windows for interactive executables with "waitForExit" option set to true as there might not be a way to unblock invoker until you kill the command's process manually.<br>
<br>

```json
{
    "name": "String depicting the name of the invoke. This must be unique.",
    "description": "String depicting the description of the invoke.",
    "hotkeyString": "The hotkey combination in string format to invoke this command. If hotkey field is also provided this is ignored. Keep in mind that hotkeyString /hotkey field should use a unique hotkey combination. Hotkeys are enabled by clicking on enable hotkeys in the UI.",
    "hotkey":
    {
        "key":"key code of the hotkey",
        "modifier": "modifier bitmap for the hotkey bit 1 is for ALT key, 2 for CTRL, 3 for SHIFT and 4 for WIN"
    },
    "enableButton": true, //Indicates whether a button should be displayed in the UI for this invoke. By default false. All commands are added to the invokes combo box so even if a button is not added for an invoke, it can be invoked via selecting the command from combo box and clicking execute or by using the hotkey directly.
    "commands": [ //Invoke has an array of command objects to be invoked. Command object schema is documented below
        {
            "type": "This field as a string and can be one among exec(executable), reloadSettings(reloads Invoker settings), toggleShowInvokerWindow(toggles Invoker's visibility) and info(to display some comments to the user",
            "comments": "This string field is displayed as the message if type is info",
            "path": "This string field is the path of the executable if type is exec",            
            "args": [
                "This string array is the list of arguments to be passed to the executable.",
                "Can be an empty array."
            ],
            "shell": false, //This optional boolean field indicates if executable is to be invoked from the OS shell. Defaults to false.
            "env": {}, //This optional map(string to string) field maps environment variables to be set for the executable.
            "waitForExit": false, //This optional boolean field indicates whether to wait for command to complete. Default is false.
            "saveOutput": false , //This optional boolean field indicates whether to save the output to an output variable for further use. Using this option makes Invoker wait for command regardless of value of waitForExit field.
            "outputProperty": "This optional string field is the name of the field where output property value is to be saved. Defaults to exec.out",
            "hideWindow": false //This optional boolean field indicates whether to hide the executable window. Defaults to false. Don't hide windows for interactive executables with waitForExit option set to true as there might not be a way to unblock invoker until you kill the command's process manually.
        }
    ]
}
```
Examples: "InvokerSettings.json" configuration file serves as the example for configuration.<br>
## Creating an environment file:
Say your environment name is "newhost", create a file "newhost.env.json" under %USERPROFILE%\.invoker\ and copy contents from an existing environment settings file like "default.env.json" or type the new environment name in the environment combo box in the UI and click on + button next to it.<br>
<br>
Note: Refer Microsoft Windows reference on [key combinations and modifiers](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registerhotkey).<br>
## Launching a product specific URL using Invoker
Lets say your product has an administrative console running on port 8080 and has the URL suffix /admin/index eg "https://<hostIP>:8080/admin/index"
You can define these in the environment's properties section with property name as you choose.<br>
```json
{
    "properties": {
        "host.IP": "192.168.0.1"
    },
    "invokes": []
}
```
Define an invoke called "Launch Admin console" as follows in InvokerSettings.json. Lets say we also need to associate the hotkey combination Control+ Shift+ A to invoke admin console for an environment.<br>

```json
{
    "properties": {
        "chrome.path": "C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe"
    },
    "invokes": [
        {
            "name": "Launch Admin Console",
            "description": "Opens Admin console for the environment",
            "hotkeyString": "CTRL+SHIFT+A",
            "enableButton": true,
            "commands": [
                {
                    "type": "exec",
                    "path": "${chrome.path}",
                    "args": [
                        "--ignore-certificate-errors",
                        "https://${host.IP}:${adminConsole.port}/admin/index"
                    ],
                    "shell": false,
                    "env": {},
                    "waitForExit": false
                }
            ]
        }
    ]
}
```
Note that the property value "host.IP" is sourced from environment's setting file in the above example.<br>
Now to launch admin console for your environment/host, click on Launch Admin Console button in the UI or select the Launch Admin Console command in the command select and click on execute or simply enable hotkeys from UI and click CTRL+SHIFT+A to launch admin console. Note that the hotkeys are global and work even if Invoker is running in the background. Changing environment also does not need Invoker to be visible and can be done from the Tray icon.