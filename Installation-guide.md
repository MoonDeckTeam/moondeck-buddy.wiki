# Windows

### Step 1

Install the latest [redistributables](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) for Windows.

### Step 2

Go to the [Releases](https://github.com/FrogTheFrog/moondeck-buddy/releases) page and grab the latest 7z or exe (installer) release.

### Step 3

Verify that the app is running:

![image](https://user-images.githubusercontent.com/22381748/217055366-7f0b643d-b238-4596-ade7-e8f94d3683d6.png)

### Step 4

Add MoonDeckStream to the Sunshine Apps List (or GFE while it's still kicking).
See [Sunshine setup](https://github.com/FrogTheFrog/moondeck-buddy/wiki/Sunshine-setup) for more info.

### Step 5 (optional)

If MoonDeckBuddy is unreachable from outside the PC, whitelist it in Windows' firewall.

### Step 6 (optional)

Enable autostart by clicking on the icon (right-click) and selecting the following option:

![image](https://user-images.githubusercontent.com/22381748/217055453-71f3a968-d464-4ddf-aa9f-378530a20056.png)

## Linux

### Step 1

Go to the [Releases](https://github.com/FrogTheFrog/moondeck-buddy/releases) page and grab the latest AppImage release.

### Step 2

Setup the AppImage however you want or just apply `chmod +x` to the file.

#### Note about binaries

The AppImage contains 2 binaries `MoonDeckBuddy` and `MoonDeckStream`. By default, when executing `MoonDeckBuddy.AppImage` the `MoonDeckBuddy` binary is executed.

A specific binary can be executed like this:
```
$ MoonDeckBuddy.AppImage --exec MoonDeckBuddy  # This will invoke MoonDeckBuddy binary
$ MoonDeckBuddy.AppImage --exec MoonDeckStream # This will invoke MoonDeckStream binary
```

Another option is to create a symlink that contains the correct binary name. For example:
```
$ ln -s <some_path>/MoonDeckBuddy.AppImage ./MoonDeckStream
$ ./MoonDeckStream # This will invoke MoonDeckStream binary
```

### Step 3

Add MoonDeckStream to the Sunshine Apps List.
See [Sunshine setup](https://github.com/FrogTheFrog/moondeck-buddy/wiki/Sunshine-setup) for more info.

## Note about autostart

It creates the shortcut in the user's startup directory pointing to the executable. If you move the executable around it will point to the invalid location and you will need to recreate the shortcut by turning the autostart off and on again.

Also if you remove the app without turning it off, you will need to remove it manually.