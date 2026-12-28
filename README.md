# Furby (2012) app, Hacksby edition

A personal preservation patch of Hasbro's 2012 Furby Android app. The ComAir native library is replaced with a Java implementation of the [Hacksby](https://github.com/iafan/Hacksby) audio protocol.

## Status
Working. Tested on a Pixel 6 Pro running Android 17, where everything worked. Other phones and tablets are untested.
Virus Total scan : https://www.virustotal.com/gui/file/7dca33130f1650331c699ddf43f9a33d06141ae56cfb035d0878d77379693cd7?nocache=1

## Install
1. Copy `Furby-Hacksby.apk` to a phone running Android 6 or newer.
2. If another Furby app with a different signature is installed, uninstall it first.
3. Open the APK and allow installs from that source.
4. Allow the permissions (IT WILL CRASH IF YOU DONT!!!!) , turn media volume up and keep the Furby close to the phone.

## What changed
- **ComAir:** replaced by `ComAirWrapper.java`. The 32-bit `libGPLibComAir.so` is removed.
- **Listening:** audio is band-pass filtered (about 15.8-19.2 kHz) before decoding. The tones are 16386, 16943, 17500, 18057 and 18614 Hz.
- **Compatibility:** targets Android 9, requests permissions at the main menu and runs background tasks in parallel.
- **Screens:** the game is centred in a 3:2 to 16:9 area (4:3 to 16:9 on tablets), with black bars elsewhere.

## Source layout
- `src/`: the new Java code
- `app/`: patched Apktool project (smali)
- `full/`: decoded manifest and resources, used for the final package
- `k.jks`: signing key (alias `f`, password `furbyfurby`)

## Rebuild
You need a JDK, Apktool 3.0.3, an Android `android.jar`, and `d8`, `zipalign` and `apksigner` from the Android build tools. This is not an Android Studio project.

```sh
mkdir cls
javac --release 8 -cp android.jar -d cls src/*.java
d8 --min-api 23 --lib android.jar --output . $(find cls -name '*.class')
mv classes.dex classes2.dex
apktool b app -o raw.apk
unzip -o raw.apk classes.dex -d full
apktool b full -o mid.apk
zip -j mid.apk classes2.dex
zipalign -f 4 mid.apk aligned.apk
apksigner sign --ks k.jks --out Furby-Hacksby.apk aligned.apk
```

The original build used `dx` rather than `d8`, so these `d8` lines are untested.

## Reporting a crash
Note your phone model, Android version and the screen you were on. In Android Studio's Logcat, copy the lines starting at `FATAL EXCEPTION`.

## Credits and use
- Protocol research: Igor Afanasyev's Hacksby (MIT licence; keep its licence notice if you share the protocol code).
- Furby, the app, its art and sounds belong to Hasbro. This is unofficial and for personal use; please don't redistribute the APK, the game files or the signing key.
