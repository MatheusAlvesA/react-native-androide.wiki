# Device Infos

This module is designated to provide information about device status, like battery and Connection status.

## How to use

You will need to import the module from the library.

```javascript
import { AndroidSystemStatus} from 'react-native-androide'
```

**Note:** All the functions of this module are async and return [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). So you can use await to see de results or use _.then()_.

## Constants

Some informations about the Android system is fixed, or at least does not change frequently. Information like this has been wrapped in constants described below.

```javascript
  AndroidSystemStatus.brand            // "Samsung" for example
  AndroidSystemStatus.deviceCountry    // "US" for example
  AndroidSystemStatus.systemVersion    // "8.1.0" for example
  AndroidSystemStatus.isEmulator       // true if the application is running in a emulator Android
  AndroidSystemStatus.apiLevel         // 27 for example
  AndroidSystemStatus.model            // "SM-J7008" for example, if the device is a Samsung J7
```

## Current language of the device

```javascript
  // Note: this Promise will never reject
  let lang = await AndroidSystemStatus.getCurrentLanguage();
  // OR
  AndroidSystemStatus.getCurrentLanguage().then(lang => {/* do something with the lang */});
```

Some examples of languages returned: pt-BR, pt-PT, en-US...

## Free available storage 

This function returns a Promise which, when it resolves, gives the number of free bytes in the disk.
The Promise will reject if it's not possible to get this info for some reason.
See more about it in the [Documentations](https://developer.android.com/reference/android/os/Environment#getExternalStorageDirectory()) of Android system.

> Take care, the free disk space changes frequently

```javascript
try {
  let nBytes = await AndroidSystemStatus.getFreeDiskStorage();
  /* Do Something */
} catch(error) {
  /* Work Around */
}

// OR

AndroidSystemStatus.getFreeDiskStorage()
.then(nBytes => {
 /* Do Something */
}
).catch(error => {
 /* Work Around */
});
```

## Battery

You can see how much charge the battery have:

```javascript
let level = await AndroidSystemStatus.getBatteryLevel();
// OR
let level = 0;
AndroidSystemStatus.getBatteryLevel().then(result => level = result);
```
On both situations the var _level_ receives a int value on range 0 to 100 that represent how much the battery is charged in percent.

Get if battery is charging or not:

```javascript
if(await AndroidSystemStatus.batteryIsCharging()) {
  alert('Battery is charging right now');
} else {
  alert('Battery is not charging :(');
}

// OR

AndroidSystemStatus.batteryIsCharging().then(result => {
  if(result) {
    alert('Battery is charging right now');
  } else {
    alert('Battery is not charging :(');
  }
});
```

When resolved, the promise give you a boolean that represents if the battery is charging.