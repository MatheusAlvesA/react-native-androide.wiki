# Download Manager

The Android System provides, since the version 3.0, a Download Manager that can be used by any application installed on the device. This module provides a small API to interact with this Download Manager and make downloads through http/https requests.  
Make sure that you have `<uses-permission android:name="android.permission.INTERNET" />` and `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />` on the manifest file of you application, and take a look of how to get permission to the file system in [File System Module](https://github.com/MatheusAlvesA/react-native-androide/wiki/FileSystem)

Before anything import the module:
```javascript
import { Downloader} from 'react-native-androide';
```

## Downloading

To download files use the `Downloader.download(config);` function. `config` is a object with 5 attributes:
 
| Attribute  | Type | Description | Required |
| ------ | -------- | ----------- | -------- |
| **url** | \<string\> | The full url to the file that will be downloaded | yes |
| **title** | \<string\> | The title to the notification bar | no |
| **description** | \<string\> | The description to the notification bar | no |
| **destination** | \<string\> | The full path to the file on the system, see [FileSystem Module](https://github.com/MatheusAlvesA/react-native-androide/wiki/FileSystem) | no |
| **headers** | \<object\> | The [HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) to be sended to the remote server | no |
| \***hide** | \<bool\> | If true, the download will not be shown on the notifications bar | no |

\*To Hide a Download from the notifications bar you will need to put `<uses-permission android:name="android.permission.DOWNLOAD_WITHOUT_NOTIFICATION" />` in the application's manifest.

The download function returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that resolves with the `id` of the download. This `id` can be used to see the status of the download or cancel it.

Example:
```Javascript
const config = {
		url: 'http://speedtest.ftp.otenet.gr/files/test1Mb.db',
		title: 'The Title',
		description: 'The Description',
		destination: FileSystem.DownloadDir+'/test.txt',
                headers: {
                           'User-Agent': 'My Application'
                         },
		hide: false
	};

// Starting download

const id = await Downloader.download(config);
/* Do something */

// OR

Downloader.download(config).then(id => {
/* Do something */
});
```

The example above will produce this download:  
![Print Download](https://raw.githubusercontent.com/MatheusAlvesA/react-native-androide/master/Docs/imgs/download.jpg)

## Watch download progress

To see the status of a initialized download you can use a event listener function. To set the listener use `Downloader.setProgressListener(func)`, `func` is you defined function to watch the status. The `func` will receive a object with following attributes:

| Attribute  | Type | Description |
| ------ | -------- | ----------- |
| **id** | \<string\> | The unique id of this download |
| **progress** | \<number\> | A number from 0 to 1 that stands for the progress of the download. (0.25 = 25%) |
| **finished** | \<bool\> | If the download is finished or not |
| **error** | \<bool\> | If the download failed or not |

**Note:** The callback function func will be called every 1 second (average), but the data may be equal to data from the previous call.

Example:
```Javascript

async function download(url) {
  // Starting download
  const id = await Downloader.download({url}); // Equivalent to { url: url }
  // Setting the event listener
  Downloader.setProgressListener(r => {
    if(r.id == id) {
      this.setState({downloadProgress: r.progress});
      if(r.finished && !r.error) {
        alert('Download completed');
      }
    }
  });

}
```

## Canceling a download

To cancel a download call `Downloader.cancel(id);`, *id* is the unique id of the started download. This function return a Promise that resolves with *true* if the download was canceled and *false* if the download can not be canceled for any reason.

Example:
```Javascript
if(await Downloader.cancel(id)) {
  // Dawnload Canceled
} else {
  //  fail to cancel
}
```