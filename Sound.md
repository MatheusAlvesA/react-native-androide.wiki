# The Sound Module

This module allow you to perform sound on media stream of the device, as well as having controls over the volume of that stream.

![Print of media stream control](https://raw.githubusercontent.com/MatheusAlvesA/react-native-androide/master/Docs/imgs/media_stream_control.jpg)

## First look

To use this module you will need to import it:
```javascript
import { Sound } from 'react-native-androide';
```

The source of the song to be played *must* be one of these three options:

* Todo

## The easiest way

If you just want to play a song, you can call the `Sound.playNow(source)`. The variable sound stands for the _source_ of the song to be played. If there are no problems, the song will be played from beginning to end.