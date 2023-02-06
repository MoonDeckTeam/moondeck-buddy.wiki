# Windows

### Step 1 (optional)

Install the latest [redistributables](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) for Windows.

### Step 2

Go to the [Releases](https://github.com/FrogTheFrog/moondeck-buddy/releases) page and grab the latest release. Either the installer or semi-portable (because it needs redistributables from the previous tep) version will do.

### Step 3

Verify that the app is running:

![image](https://user-images.githubusercontent.com/22381748/217055366-7f0b643d-b238-4596-ade7-e8f94d3683d6.png)

### Step 4 (optional)

If MoonDeckBuddy is unreachable from outside the PC, whitelist it in Windows' firewall.

### Step 5 (optional)

Enable autostart by clicking on the icon (right-click) and selecting the following option:

![image](https://user-images.githubusercontent.com/22381748/217055453-71f3a968-d464-4ddf-aa9f-378530a20056.png)

#### Step 6

Add MoonDeckStream to the Sunshine Apps List (or GFE while it's still kicking).
See below for more info.

## Linux

You'll need to compile it for now :D, check Github's build workflow for linux.

## Note about autostart

It creates the shortcut in the user's startup directory pointing to the executable. If you move the executable around it will point to the invalid location and you will need to recreate the shortcut by turning the autostart off and on again.

Also if you remove the app without turning it off, you will need to remove it manually.