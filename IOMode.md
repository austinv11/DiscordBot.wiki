```IOMode``` is an object loaded into every script environment to be used in conjunction with the [FileIO](FileIO) api. The object has three fields which each have an integer value corresponding an IO Mode.

|Field|Description|
|-----|-----------|
|READ|The value which corresponds to a read-only mode, equal to -1|
|APPEND|The value which corresponds to a write-only mode which appends to the file, equal to 0|
|WRITE|The value which corresponds to a write-only mode which clears the file before writing to it, equal to 1|