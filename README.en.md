![Mouse Scroll Toggle icon](img/icon.png)

[日本語](README.md) | **English**

# Mouse Scroll Toggle

A desktop app for macOS

## Download

[Mouse-Scroll-Toggle-140.zip](https://github.com/monokano/Mouse-Scroll-Toggle/releases/download/1.4.0/Mouse-Scroll-Toggle-140.zip)
<br>[Release notes](https://github.com/monokano/Mouse-Scroll-Toggle/releases)

## What it does

Mouse Scroll Toggle is a utility app that stops mouse scrolling. It runs from the menu bar or the Dock.

## Features

- **Stop Scrolling In**: Choose whether to stop scrolling in all apps or only in the apps you register.
- **Directions to Stop**: Choose to stop vertical scrolling only, horizontal scrolling only, or both. You can set this for each registered app.
- **Temporary Override**: While you hold down the modifier key you choose, you can scroll even when scrolling is stopped (the Command key by default).

![Settings](img/setting.png)

For details, see the Mouse Scroll Toggle Help.

### Allowing control of your Mac

To stop scrolling, Mouse Scroll Toggle needs permission to control your Mac. It uses this permission to receive scroll events and stop them. Without it, scrolling can't be stopped. When the permission is missing, the app lets you know in these ways:

- The menu bar icon turns into a warning triangle. Clicking it shows a dialog asking for permission.
- The Dock icon's menu shows "⚠️ Permission to control your Mac required". Choosing it shows a dialog asking for permission.

![Dialog](img/dialog.png)

Click "Open System Settings" in the dialog to open the place where you set the permission.

![Dialog](img/system-setting.png)

Turn on Mouse Scroll Toggle. The permission is now granted.

## Requirements

macOS 13.5 Ventura or later (Universal Binary)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
