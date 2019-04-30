## Simple alerts

Android toast are a very simple way to show alerts to the user. The full dock of the native toast is on the [Oficial Doc](https://developer.android.com/guide/topics/ui/notifiers/toasts).

![Toast Image Example](https://raw.githubusercontent.com/MatheusAlvesA/react-native-androide/master/Docs/imgs/toast.png)

## How to use

You will need to import the module from the library.

```javascript
import { AndroidToast } from 'react-native-androide'
```

And then you can show a toast alert easly:


```javascript
AndroidToast.show(message, AndroidToast.SHORT)
// OR
AndroidToast.show(message, AndroidToast.LONG)
```

Where _message_ is the String var that contain the text to show on toast, and the second parameter is how much time the toast should be keeped in the screen.

**Note:** The AndroidToast.show() function is async, so the toast will be shown on the screen, but the function returns immediately, before the toast disappear.
