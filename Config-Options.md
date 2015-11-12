* ```commandDiscriminator```: The prefix for commands to be activated, it can ONLY be one character long.
* ```maxUserMessagesPerSecond```: The maximum amount of messages that can be sent by any user in one second, this only has an effect if ```enableSpamFilter``` is true.
* ```cooldownTime```: The amount of time (in seconds) that a user who violated the spam filter must wait before being able to send messages again.
* ```enableSpamFilter```: Setting this to true prevents users from spamming the chat.
* ```databaseFile```: The file where the permissions database is stored into.
* ```runServerFrontEnd```: Set to true to run the web interface.
* ```hostname```: The (optional) hostname for the web interface to be run on.
* ```port```: The port for the interface to be run on.
* ```enableRespectTables```: Setting this to true will teach the chat to respect tables.