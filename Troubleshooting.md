## Bot does nothing

Check if you can take screenshots of your phone with adb. Try the following command and check if `screenshot.png`contains an actual image.

```shell
adb exec-out screencap -p > screenshot.png
```