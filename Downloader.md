# Download Manager

The Android System provides, since the version 3.0, a Download Manager that can be use by any application installed on the device. This module provides a small API to interact with the Download Manager and make downloads through http/https requests.  
Make sure that you have `<uses-permission android:name="android.permission.INTERNET" />` on the manifest file of you application.

Before anything import the module:
```javascript
import { Downloader} from 'react-native-androide';
```

## Downloading

To download files use the `Downloader.download(config);` function. `config` is a object with 5 attributes:
 
| Attribute  | Type | Description | Required |
| ------------- | ------------- | ------------- | ------------- |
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
ToDo

## Watch the progress of a download

### ToDo