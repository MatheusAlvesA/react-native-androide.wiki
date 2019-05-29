# Accessing the File System

This module allow access to the file system of the device. You can create file; write/append data to a created file; list files of a directory and more.

To use this module it's necessary garant the access to write on the file system. To grant the required permission, add this line:  
`<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />` to the Manifest File located in `android\app\src\main\AndroidManifest.xml`.

Then, call `FileSystem.requestPermission()`. This function is async. When called, this functions ask the user to grant the access, then the promise is resolved with _true_ if the user accepted the request or otherwise resolves with _false_.
Example:

```Javascript
if(!await FileSystem.requestPermission()) {
	AndroidToast.show('Access Denied to filesystem', AndroidToast.SHORT);
	// Work around the access denied from the user
}
```

If this permission are not guaranteed the promises of all functions of this module will be rejected.

## Some useful constants

This module provide some paths to known folders of the android system. The paths can be accessed by the constants listed below:

```Javascript
FileSystem.DownloadDir; // The default path to the Download folder
FileSystem.DocumentsDir; // The default path to the Documents folder
FileSystem.DCIMDir; // The default path to the user camera images folder
FileSystem.PictureDir; // The default path to the pictures that is available to the user
FileSystem.MusicDir; // The default path to the Music folder
FileSystem.RingtoneDir; // The default path to the Ringtone folder
FileSystem.DataAppDir; // The path to the installation folder of you App
FileSystem.RootDir; // The path to the Root of the system
FileSystem.separator; // The separator charactere of the filesystem, aka "/"
```

**Take care**, there is no guarantee that these folders actually exists.

## Listing files

### To Do