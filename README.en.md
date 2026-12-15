![Mouse Scroll Toggle icon](img/icon.png)

[日本語](README.md) | **English**

# Mouse Scroll Toggle

A desktop app for macOS

## Download

[Mouse-Scroll-Toggle-141.zip](https://github.com/monokano/Mouse-Scroll-Toggle/releases/download/1.4.1/Mouse-Scroll-Toggle-141.zip)
<br>[Release notes](https://github.com/monokano/Mouse-Scroll-Toggle/releases)

## What it does

Mouse Scroll Toggle is a utility app that stops mouse scrolling. It runs from the menu bar or the Dock.

## Features

- **Stop Scrolling In**: Choose whether to stop scrolling in all apps or only in the apps you register.
- **Directions to Stop**: Choose to stop vertical scrolling only, horizontal scrolling only, or both. You can set this for each registered app.
- **Temporary Override**: While you hold down the modifier key you choose, you can scroll even when scrolling is stopped (the Command key by default).

![Settings](img/setting.png)

For details, see the Mouse Scroll Toggle Help.

## Allowing control of your Mac

To stop scrolling, Mouse Scroll Toggle needs permission to control your Mac. It uses this permission to receive scroll events and stop them. Without it, scrolling can't be stopped. When the permission is missing, the app lets you know in these ways:

- The menu bar icon turns into a warning triangle.
- The Dock icon's menu shows "⚠️ Permission to control your Mac required".

Click the icon or choose the menu item to open the place in System Settings where you set the permission. The first time, a dialog asking for permission also appears.

![Dialog](img/dialog.png)

Where you set the permission depends on your version of macOS:

- macOS 26 or earlier: Privacy & Security › Accessibility
- macOS 27 to 27.2: Privacy & Security › Device Control and Data Access
- macOS 27.3 or later: Privacy & Security › System & App Protection Override

### macOS 27.2 or earlier

Turn on Mouse Scroll Toggle in the list. The permission is now granted.

![System Settings](img/system-setting.png)

### macOS 27.3 or later

Allow it like this:

1. Click the "+" button below the list, then choose Mouse Scroll Toggle.

2. In the dialog that appears, click "Override System Protections".

3. On the confirmation screen, click every "OK" button, then click "Allow System & App Protection Override".

4. Mouse Scroll Toggle appears in the list. The permission is now granted.

   ![System Settings](img/system-setting-273.png)

## Requirements

macOS 13.5 Ventura or later (Universal Binary)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
