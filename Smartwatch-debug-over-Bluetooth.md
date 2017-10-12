You need to use an Android smartphone and install [Android Wear](https://play.google.com/store/apps/details?id=com.google.android.wearable.app&hl=it) from Google play store. Don't forget to [enable developer mode](https://github.com/spezialis/eye_drop/wiki/Enable-developer-mode).

Follow the instruction above to connect the smartwatch and the smartphone after connecting the smartphone to the computer over USB cable.

## Smartphone
1 - Open the Android Wear app
[[https://github.com/spezialis/eye_drop/blob/master/readme_data/screenshots/Screenshot_20170906-131322.png|alt=screenshot]]

2 - Open Android Wear **settings**
[[https://github.com/spezialis/eye_drop/blob/master/readme_data/screenshots/Screenshot_20170906-131329 2.png.png|alt=screenshot]]

3 - Get the name of the smartwatch you need to debug
[[https://github.com/spezialis/eye_drop/blob/master/readme_data/screenshots/Screenshot_20170906-131334 2.png|alt=screenshot]]

| Device Name | App Name (bottle color)|
|:--|:--|
| 7e6f | blue |
| 0409 | cyan |
| 0215 | red |

4 - Scroll down to **Debugging over Bluetooth** and click on **Device to Debug**
[[https://github.com/spezialis/eye_drop/blob/master/readme_data/screenshots/Screenshot_20170906-131348.png|alt=screenshot]]

5 - Select which device you want to debug
[[https://github.com/spezialis/eye_drop/blob/master/readme_data/screenshots/Screenshot_20170906-131355.png|alt=screenshot]]

6 - Open the **Terminal**

## Terminal
- Check which devices are connected:

```
adb devices
```

- Connect to the smartwatch via Bluetooth:

```
adb forward tcp:4444 localabstract:/adb-hub
adb connect 127.0.0.1:4444
```

If the smartwatch and the smartphone are connected via Bluetooth, you should see on the **Android Wear** application that the **Host** and the **Target** are connected.
[[https://github.com/spezialis/eye_drop/blob/master/readme_data/screenshots/Screenshot_20170906-131348 2.png|alt=screenshot]]

- Start activity on device:

```
adb -s 127.0.0.1:4444 shell am start -n processing.test.[AppName]/.MainActivity
```

- Reboot the device:

```
adb -s 127.0.0.1:4444 reboot
```

## Path to the applications forlder
```
cd /Users/stella_speziali/Documents/Github/eye_drop/Processus/Processing/Final_apk
```
