## Languages Plugins Can be Programmed With

The bot interprets scripts through the use of the [Java Scripting Engine](https://docs.oracle.com/javase/7/docs/technotes/guides/scripting/programmer_guide/). This means that all compatible languages are supported. By default, Java automatically supports ECMAScript (JavaScript). However additional language support can be added by finding the .jar file for the language you want and placing it in the same directory as the main DiscordBot .jar file, see [here for a list of additional languages](http://java-source.net/open-source/scripting-languages). 

## Steps For Plugin Initialization

1. Bot begins main initialization
2. Bot detects and loads all available scripting engines
3. Bot finds all plugin .zip files and loads each plugin
4. Bot finishes initialization

What occurs when the plugin is loaded:
* The plugin manifest is read
* All scripts are copied into immutable Java Strings (this is done for performance optimization)

## Plugin File Structure

Plugins should be "compiled" into a zip archive, and the structure of this archive should be as follows:
```
Plugin.zip
└── PLUGIN_MANIFEST.json
    └── path
        └── to
            └── scripts
                ├── script1.extension
                └── script2.extension
```

## The Plugin Manifest

The plugin manifest declares required information for the bot to manage. The manifest should be at the base of the working directory and be named ```PLUGIN_MANIFEST.json```. Here is what an example of a plugin manifest looks like:
```json
{
  "plugin_id": "ExamplePlugin",
  "author": "austinv11",
  "version": "1.0.0",
  "description": "Any additional info goes here",
  "commands": [
    {
      "name": "test",
      "aliases": ["t"],
      "removes_command_message": true,
      "usage": "%CONTEXT.plugin.commands[0].name;% <params>",
      "help_message": "This is a demo command",
      "permission_level": "0",
      "executor": "path/to/script/script.extension"
    }
  ],
  "event_handlers": [
    {
      "script": "path/to/script/script.extension",
      "event_filter": "ExampleEvent"
    }
  ]
}
```
**Explanation of each json key and its value:**
* ```plugin_id```: The unique name/id representing the plugin, String
* ```author```: Any credits go here, String
* ```version```: The version of your plugin, String
* ```description```: A brief description about what your plugin does, String
* ```commands```: An array of information relating to command handlers, JSON array
   * ```name```: The primary command name, String
   * ```aliases```: A list of other names that could activate the command, String array
   * ```removes_command_message```: Setting this to true automatically deletes the message which caused the command execution, boolean
   * ```usage```: A message explaining the command syntax, String
   * ```help_message```: A brief explanation of what the command does, String
   * ```permission_level```: The minimum rank required to executed the command this can be a number or a rank name, String
   * ```executor```: The relative path to the script to be executed when the command is executed, String
* ```event_handlers```: An array of information relating to event handlers, JSON array
   * ```script```: The relative path to the script to be executed when the event occurs, String
   * ```event_filter```: The name of the event which cause the script to be executed, String

**Inline programming in the manifest:**

In order to dynamically do things in the manifest, inline programming is possible. Within any string, surrounding a code snippet with ```%``` will cause it to be executed as an EMCAScript (JavaScript) script. 

## APIs

* [CONTEXTTODO](CONTEXT)
* [ConfigTODO](ConfigAPI)
* [FileIOTODO](FileIO)
* [IOModeTODO](IOMode)
* [PermissionsLevelTODO](PermissionsLevel)
* [EventsTODO](Events)
* [UserTODO](User)
* [ChannelTODO](Channel)
* [MessageTODO](Message)

## Disclaimer

Many scripting engines provide ways for scripts to use Java APIs or modify certain Java processes, this **HEAVILY** discouraged for use in this environment. This is because: the bot's code can change without warning, your actions may unintended side effects and it shouldn't be necessary–if the scripting api is lacking, submit an issue on the Github repository and it should get addressed.