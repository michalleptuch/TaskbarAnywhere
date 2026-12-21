# Taskbar Anywhere

![](images/Screenshot.png)

Move the Windows 11 taskbar to any edge of the screen: pick **Left**, **Top**, **Right** or
**Bottom** from its right-click menu, or drag it with the mouse.

- **From the menu:** right-click an empty spot on the taskbar. Below *Taskbar settings* you'll see
  four new entries, each with an icon. Pick one and the taskbar moves to that edge.
- **With the mouse:** grab an empty spot on the taskbar and drag it to any edge of the screen.

> [!IMPORTANT]
> This app does not unlock any hidden Windows 11 features or feature flags. Dragging the taskbar isn't a built-in or hidden Windows 11 mechanism either - the app provides it. Windows 11 doesn't offer a way to add items to the taskbar's context menu, so the app adds the four entries to it. Clicking an entry writes the standard taskbar location value in the registry. Nothing else in the system is changed, and the app doesn't need to modify any system files to work properly.

> [!WARNING]
> The app depends on how Explorer works internally, and a Windows update may change that. If the entries stop showing up or you can no longer drag the taskbar after an update, please open an issue.

ℹ️ Other apps that change how the taskbar looks or behaves can interfere with Taskbar Anywhere and cause problems. If something doesn't work as expected, try turning those apps off first.

## Requirements

✅ Windows 11 **26H2** (build **26300**) or newer  
✅ x64 or ARM64

## Installation

### Microsoft Store

Get the app from the [Microsoft Store](https://apps.microsoft.com/detail/9NWCGKV5JSGF). The Store
installs it and keeps it up to date.

<a href="https://get.microsoft.com/installer/download/9nwcgkv5jsgf?referrer=appbadge" target="_self">
  <img src="https://get.microsoft.com/images/en-us%20light.svg" width="240"/>
</a>

### App Installer

Or download the installer for your architecture and open it:

| Architecture | Installer |
|---|---|
| x64 | [TaskbarAnywhere_x64.appinstaller](https://github.com/michalleptuch/TaskbarAnywhere/releases/latest/download/TaskbarAnywhere_x64.appinstaller) |
| ARM64 | [TaskbarAnywhere_arm64.appinstaller](https://github.com/michalleptuch/TaskbarAnywhere/releases/latest/download/TaskbarAnywhere_arm64.appinstaller) |

Click **Install**. Required components are installed automatically, and the app keeps itself up to
date in the background.

## Feedback

Bugs and suggestions are welcome in [Issues](https://github.com/michalleptuch/TaskbarAnywhere/issues).
