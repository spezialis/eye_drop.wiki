## Smartwatch debug inside the Terminal:
Connect the Android smartwatch with a USB cable to the computer, don't forget to activate the debug mode on the smartwatch.
- adb commands:
```
adb help
```

- Check inside the terminal which Android device is/are connected:
```
adb devices
```

- Unistall APK:
```
adb -d uninstall [packageName]
```

- Install APK:
```
adb -d install -r [nameOfApplication].apk
```

- Reboot the watch:
```
adb -d reboot
```

- List all packages installed on the device:
```
adb shell pm list packages
```

- Lauch application directly on the device:
```
adb shell am start -n [packageName]/[.activityName]
```