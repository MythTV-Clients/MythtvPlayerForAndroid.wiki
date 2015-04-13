MythTV Player For Android is currently available to alpha testers only.
Users must have a working MythTV backend running 0.27 or 0.28-pre.

Please see the [Google Play Store](https://play.google.com/store/apps/details?id=org.mythtv.android) for a description of this app.

**Special note**. In a previous life, MythTV Android Frontend received a
number of negative comments about Live TV playback. This app, as well as its
predecessor, **DOES NOT PLAY Live TV**. It can't because it connects to the
MythTV backend via the Services API. That API runs on the backend and it
does not have support for Live TV. The Services API is not controlled by
the developer of this app.

To become an alpha tester, visit [this link](https://play.google.com/apps/testing/org.mythtv.android)
Then download the app to your device.

Users interested in building from source should go to the [Development Environment](https://github.com/MythTV-Clients/MythtvPlayerForAndroid/wiki/_Development-Environment-Setup) section.

Users interested in adding translations should go to the [Translations Process](https://github.com/MythTV-Clients/MythtvPlayerForAndroid/wiki/_Translation-Process) section.

Known Decoding Status (testing in progress):

MythTV Version | Def. | Player | VLC | JW Player
-------------- | ---- |------ | --- | ---------
0.28-pre | SD | Fails @ |OK | Fails @@
0.28-pre | HD | OK | OK | OK
0.27 | SD | OK |OK | OK
0.27 | HD | Fails @ | Fails † | Fails ††

@  Picture is scribbled, mythtranscode.log has thousands of *AFD: Audio stream changed* errors.

@@ Picture is scribbled (near horizontal lines), audio OK.

† Likely to be jumpy and/or pixelated

†† Gets: *No AAC audio or AVC video stream found.* error message.