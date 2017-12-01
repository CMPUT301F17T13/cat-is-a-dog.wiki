Prerequisites:
* node v6.0.0 or higher

run the emulator
run `adb pull /system/etc/hosts C:/Users/<username>/Desktop/hosts`

Append to the hosts file:
`10.0.2.2 test.firebaseio.com`

```
# Use emulator -list-avds to get the emulator and fill <emulator-name>
# Shutdown the emulator and run the next two commands in 2 terminals in quick succession (within 2 seconds)

emulator -writable-system -netdelay none -netspeed full -avd <emulator-name>
adb root && adb -s emulator-5554 remount && adb -s emulator-5554 push C:/Users/<username>/Desktop/hosts /system/etc/hosts
```

Open Android Studio
Select Build -> Select Build Variant
Change the build variant to mock

Now to fix black screen in the emulator, close the emulator then run:
```
$ emulator -writable-system -netdelay none -netspeed full -avd <emulator-name>
$ adb root
$ adb shell
# su
# mount -o ro,remount /system
```
Now restart the emulator


To start the mock server go to the mock-firebase-server directory and run:
```
npm install
npm start
```
