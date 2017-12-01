Prerequisites:
* node v8.0.0
* 

run the emulator
run `adb pull /system/etc/hosts C:\Users\<username>\Desktop

Append to the hosts file:
`10.0.2.2 test.firebaseio.com`

```
# Use emulator -list-avds to get the emulator 
emulator -writable-system -netdelay none -netspeed full -avd <emulator-name>

./adb root && ./adb -s emulator-5554 remount && ./adb -s emulator-5554 push ~/Desktop/hosts /system/etc/hosts
```
