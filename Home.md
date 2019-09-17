Welcome to the **ngdesktopfile** wiki! This wiki provides comprehensive documentation to using the **ngdesktopfile** web service. This service works with the NGDesktop Client as a bridge to execute client side calls dealing with files management from Servoy.


# Getting Started
First import the service using one of the release [binaries](https://github.com/Servoy/ngdesktopfile/releases) or via Servoy's Web Package Manager.

# Example Usage

# API Documentation 

## Method Summary

### homeDir
Returns the home dir of the user like c:/users/[username] under windows. Will return always a both with forward slashes.

### tmpDir
Returns the tmp directory of the client machine. Will return always a both with forward slashes.

### listDir
returns an array of filenames that are in the given path. Please use forward slashes (/) instead of backward slashes.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
path | string | Path to lookup | Required

### watchFile
Watches a give path, that should represent a file, for modifications. Please use forward slashes (/) instead of backward slashes in the path/filename.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
path | string | Path to file | Required
callback | function | callback for events | Required

### unwatchFile
Removes the watch to the file that was added by the watchFile() function. Please use forward slashes (/) instead of backward slashes in the path/filename.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
path | string | Path to file | Required

### writeFile
Writes the given bytes to the path, if the path has sub directories that are not there then those are made. If the path is missing or contain only the file name then the native system dialog for saving files it is called. Please use forward slashes (/) instead of backward slashes in the path/filename.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
path | string | Path to file | Required
bytes | byte array | File bytes | Required

### readFile
Reads the given bytes of a path, the callback is a function that will get as parameters the 'path' as a String and the 'file' as a JSUpload object. If the path is missing or contain only the file name then the native system dialog for opening files it is called. Please use forward slashes (/) instead of backward slashes in the path/filename

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
callback | function | callback for events | Optional
path | string | Path to file | Required

### deleteFile
Delete a files at given path. Please use forward slashes (/) instead of backward slashes in the path/filename.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
path | string | Path to file | Required
errorCallback | function | callback for events | Optional
