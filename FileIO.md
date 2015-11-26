FileIO is an api which creates a simple way for a script to do File I/O. While most scripting languages provide their own ways of implementing File I/O, this api centralizes all files into an easily manageable ```plugin_data``` directory.

## Methods
|Method|Return Value|Description|
|------|------------|-----------|
|open(_String_ filepath, _[IOMode](IOMode)_ ioMode)|_[FileHandle](https://github.com/austinv11/DiscordBot/wiki/FileIO#file-handle)_ fileHandle|Opens a [FileHandle](https://github.com/austinv11/DiscordBot/wiki/FileIO#file-handle) for the specified file in the given mode|
|listFiles([_String_ path])|_String array_ fileList|Lists the files in the specified directory or the base ```plugin_data``` directory if none are specified|
|delete(_String_ path)|_Boolean_ result|Deletes the specified file, returns whether the action was successful|
|mkDir(_String_ path)|_Boolean_ result|Makes a directory in the specified path, returns whether the action was successful|
|isDir(_String_ path)|_Boolean_ result|Returns whether or not the specified path is a directory|
|exists(_String_ path)|_Boolean_ result|Returns whether or not the specified path exists|
|move(_String_ oldFilePath, _String_ newFilePath)|_Boolean_ result|Attempts to move a file to a new file path, returns whether the action was successful|


## File Handle
The file handle is an object representing a file and it's data stream.

**Fields:**

|Field|Description|
|-----|-----------|
|ioMode|The [IOMode](IOMode) the handle is opened in|

**Methods:**

|Method|Return Value|Description|
|------|------------|-----------|
|readAll()|_String_ contents|Reads the complete contents of the file, **Can only be accessed in READ mode**|
|readLine()|_String_ contents|Reads a line from the file, **Can only be accessed in READ mode**|
|write(_String_ contents)|_Null_|Writes a string to the file, **Can only be accessed in WRITE/APPEND mode**|
|writeLine(_String_ contents)|_Null_|Writes a line to the file, **Can only be accessed in WRITE/APPEND mode**|
|flush()|_Null_|Flushes the file handle, **Can only be accessed in WRITE/APPEND mode**|
|close()|_Null_|Closes the file handle|
|isOpen()|_Boolean_ isOpen|Returns whether the handle is still open|