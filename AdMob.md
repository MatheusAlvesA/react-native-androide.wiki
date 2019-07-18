# The AdMob Plataform

AdMob is the right arm of [Google Adsense](https://www.google.com/intl/en/adsense/start/) on Mobile World. The AdMob project represents one of the mosts popular and easiest ways to monetise a Application. This library implements a set of modules that provide a practical, easy, and componentized way to deploy AdMob to your React Application.  
You can check the [Official Site](https://admob.google.com/home/) and create a acount if you have not done so yet.

# First Things First

In order to associate you admob account with you App you will need two codes: The `Application's ID` and the `AD Unit ID`. Both this codes you can found in you AdMob Acount. **However**, in the development phase of you App, it is nescessary use the `test application's id` and `test unit id`, otherwise you account can be banned from AdMob Plataform, [see more](https://developers.google.com/admob/android/test-ads).

To configure the `Application's ID` open the Manifest file located in `android\app\src\main\AndroidManifest.xml` and add the test id inside the `application` tag:
```XML
<application>

   ...

  <meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-3940256099942544~3347511713"
  />
</application>
```

`ca-app-pub-3940256099942544~3347511713` is the test Applicaton ID that must be replaced later when you finish the project and build the release version of you React App.

To display any AD you will need a `test AD Unit ID`. There are one id for each type of AD, the table bellow will help you to choose the right one:

| Ad Type | Test ad unit ID |
| ------- | --------------- |
| **Banner**  | ca-app-pub-3940256099942544/6300978111 |
| **Interstitial** | ca-app-pub-3940256099942544/1033173712 |
| **Interstitial Video** | ca-app-pub-3940256099942544/8691691433 |
| **Rewarded Video** | ca-app-pub-3940256099942544/5224354917 |

**Remember:** When you finnish you application change the `Application's ID` and the `AD Unit ID` for the IDs provided by the AdMob Plataform on you account.

# Banner

Todo