```PermissionsLevel``` is an API which allows plugins to gather information relating to different [Permissions](https://github.com/austinv11/DiscordBot/wiki/Feature-List#permissions) levels. 

## Fields
|Fields|Description|
|------|-----------|
|ANYONE|The permissions level equating to the ```Anyone``` rank|
|DEFAULT|The permissions level equating to the ```Default``` rank|
|ADMINISTRATOR|The permissions level equating to the ```Administrator``` rank|
|OWNER|The permissions level equating to the ```Owner``` rank|

## Methods
|Method|Returns|Description|
|------|-------|-----------|
|getLevelForRank(_String_ rank)|_Integer_ level|Gets the level equating to the specified rank|
|getRankForLevel(_Integer_ level)|_String_ rank|Gets the rank equating to the specified permissions level|