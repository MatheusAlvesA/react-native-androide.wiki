## Playing videos

If you want to display videos from the Filesystem or the Internet use the Video Module.

```javascript
import { Video } from 'react-native-androide';
```

This module allows you to display video through a simple visualization box with basic controls.

![Print Video View](https://raw.githubusercontent.com/MatheusAlvesA/react-native-androide/master/Docs/imgs/video_view_print.jpg)

## Usage

A video from the Internet that starts as soon as the buffer is ready and is stretched to fit the display:
```javascript
      <Video
          style={{
            width: '100%',
            height: 300
          }}
          url='https://www.radiantmediaplayer.com/media/bbb-360p.mp4'
          autoPlay={true}
          stretch={true}
      />
```

A video from the Filesystem that starts as soon as the buffer is ready and do not allow seek to any point:
```javascript
      <Video
          style={{
            width: '100%',
            height: 300
          }}
          url={FileSystem.DownloadDir + '/video.mp4'}
          autoPlay={true}
          disableSeekTo={true}
      />
```
