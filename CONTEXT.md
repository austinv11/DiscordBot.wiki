Every script is loaded in an environment which contains the ```CONTEXT``` object. This object represents the context for which the script is called with. There are three main context types, the base context, the command context and the event context.

## The Base Context
The base context from which all other context types are extended from. Meaning that every context type is an instance of the base context (never vice versa). The base context has only one field: ```plugin```. This variable represents the plugin manifest for the plugin the script is executed in. The ```plugin``` field is an object with fields into it each named the same way as they are in the [PLUGIN_MANIFEST.json](https://github.com/austinv11/DiscordBot/wiki/Plugin-Development#the-plugin-manifest).

## The Command Context
The command context contains all the information relating to the execution of a command. In addition to the ```plugin``` field, it contains: ```parameters```, ```executor```, ```channel```, and ```originalMessage```.
* ```parameters```: A string which represents the parameters of the command, i.e. the contents of the executing message without the command in the string. Ex. "!command lorem ipsum", the parameters would be "lorem ipsum".
* ```executor```: The [User](User) who executed the command.
* ```channel```: The [Channel](Channel) where the command was executed.
* ```originalMessage```: The original [Message object](Message) for the command execution.

## The Event Context
The event context contains all the information relating to an event. In addition to the ```plugin``` field, it contains the ```event``` field. The event field contains the [Event object](Events) for the event causing the execution of the script.