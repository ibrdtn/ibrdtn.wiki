![IBR-DTN on Google Play](https://raw.githubusercontent.com/ibrdtn/ibrdtn/master/docs/ibr-play.png "IBR-DTN on Google Play")

  * Install [IBR-DTN from Google Play](https://play.google.com/store/apps/details?id=de.tubs.ibr.dtn) and then [client apps for IBR-DTN from Google Play](https://play.google.com/store/apps/developer?id=IBR,+TU+Braunschweig)
  * To create DTN aware applications, an API library is provided to talk to IBR-DTN. The library source is available in the GIT repository [ibrdtn-android-library](https://github.com/ibrdtn/ibrdtn-android-library) and for usage with Gradle include the following dependency:

```groovy
dependencies {
    compile 'de.tubs.ibr.dtn:library:1.1.2'
}
```
  * Alternative: A binary [jar file is available for download](https://jenkins.ibr.cs.tu-bs.de/jenkins/job/android-ibrdtn-api-release/lastSuccessfulBuild/artifact/android/ibrdtn-api/bin/android-ibrdtn-api.jar).
  * GIT repositories of the clients apps are organized in our Github organization: https://github.com/ibrdtn
  * [JavaDoc of the IBR-DTN for Android API](http://www.ibr.cs.tu-bs.de/trac/ibr-dtn/chrome/site/android/api/doc/index.html)
  * APK archives of available apps:
    * [IBR-DTN Services](https://jenkins.ibr.cs.tu-bs.de/jenkins/job/android-ibrdtn-release/lastSuccessfulBuild/artifact/android/ibrdtn/bin/ibrdtn-release.apk)
    * [Whisper](https://jenkins.ibr.cs.tu-bs.de/jenkins/job/android-whisper-release/lastSuccessfulBuild/artifact/android/Whisper/bin/whisper-release.apk)
    * [Talkie](https://jenkins.ibr.cs.tu-bs.de/jenkins/job/android-talkie-release/lastSuccessfulBuild/artifact/android/Talkie/bin/talkie-release.apk)
    * [ShareBox](https://jenkins.ibr.cs.tu-bs.de/jenkins/job/android-sharebox-release/lastSuccessfulBuild/artifact/android/ShareBox/bin/sharebox-release.apk)
  * [Google+ Beta Community](https://plus.google.com/communities/114246100407002740200)

## Permission to use the DTN service

In order to use the DTN service to register or send/receive bundles you need to request the permission for this in your AndroidManifest.xml.

```xml
<uses-permission android:name="de.tubs.ibr.dtn.permission.DTN_COMMUNICATION"/>
```

## Listed in the DTN apps

To list your app in the list of DTN applications inside of IBR-DTN you just need to declare the Activity with the intent "de.tubs.ibr.dtn.intent.DTNAPP".

```xml
<activity android:icon="@drawable/ic_launcher" android:label="@string/app_name" android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
    <intent-filter >
        <action android:name="de.tubs.ibr.dtn.intent.DTNAPP" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```

## Intent

  * *de.tubs.ibr.dtn.intent.STATE*: Signals the state of the daemon to the application. With this you can wake-up your app if the daemon is switched on.
  * *de.tubs.ibr.dtn.intent.REGISTRATION*: The REGISTRATION intent is fired on a successful registration of your application.
  * *de.tubs.ibr.dtn.intent.RECEIVE*: Each time a bundle is ready to receive by your app, the RECEIVE intent is called.
  * *de.tubs.ibr.dtn.intent.STATUS_REPORT*: If a status report has been received for a bundle, this intent will summarize the report.

To register to one or more of these intents use an IntentReceiver as shown in this definition of the AndroidManifest.xml.

```xml
<receiver android:enabled="true" android:name=".service.EventReceiver" android:exported="true" android:permission="de.tubs.ibr.dtn.permission.DTN_SERVER">
    <intent-filter>
        <action android:name="de.tubs.ibr.dtn.intent.STATE" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
    <intent-filter>
        <action android:name="de.tubs.ibr.dtn.intent.REGISTRATION" />
        <!-- IMPORTANT: The category has to be the package name of the app! -->
        <category android:name="de.tubs.ibr.dtn.app" />
    </intent-filter>
    <intent-filter>
        <action android:name="de.tubs.ibr.dtn.intent.RECEIVE" />
        <!-- IMPORTANT: The category has to be the package name of the app! -->
        <category android:name="de.tubs.ibr.dtn.app" />
    </intent-filter>
</receiver>
```

## Example Application

An example app using the DTN service for Android is provided in the [GIT repository](https://github.com/ibrdtn/ibrdtn-android-library/tree/master/library.example).

## Work with the emulator

Since the emulator is not able to provide a wifi device, we need to forward the listening port (4556) of the daemon to outside of the emulator. First, we need to configure the IBR-DTN daemon on the mobile phone to listen on the local loopback device (lo). Next we can configure the adb daemon to forward the local port inside the emulator to a port of the host machine.

```bash
$ ./platform-tools/adb forward tcp:4559 tcp:4556
```

Now the daemon is reachable on port localhost:4559. Test this with telnet! You should get some output like this.

```bash
$ telnet localhost 4559
Trying ::1...
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
dtn!
dtn://emulator01.dtn
```

### Connecting local dtnd and the emulator

To connect a locally running DTN daemon on the PC with the IBR-DTN Daemon running in the  emulator together we need to specify a static route. Just add these four lines to the IBR-DTN configuration configuration on the PC and restart the daemon:

    static1_uri = dtn://emulator01.dtn
    static1_address = 127.0.0.1
    static1_port = 4559
    static1_proto = tcp

The value of the parameter static1_uri should match the name of the daemon.