# Niya

A desktop shell for Windows 10 and 11: Dock, menu bar, notch, search, Alt+Tab, Task Manager and liquid glass widgets that match your wallpaper.

![The desktop with Niya](desktop.webp)

**[Download Niya](../../releases/latest/download/Niya.zip)** (ZIP, about 1.4 MB, free). In English or French: Niya follows the language of Windows.

## In motion

**The notch** opens under the mouse: music, synced lyrics, calendar, timer, tasks, clipboard, system.

![The notch opens and goes from one tab to the next](notch.gif)

**The Dock** grows under the mouse and shows your windows live.

![The Dock, then the previews of open windows](dock.gif)

**Alt+Tab** shows your windows live on a sheet of glass, and a bubble slides from one to the next.

![Alt+Tab: the bubble goes from window to window](alt-tab.gif)

**At startup**, a line of light follows the loading, then flies into the notch.

![The line of light, then the desktop arrives](welcome.gif)

## New in version 2

- **Automatic desktops:** write a rule and your desktop follows what you do. After Effects opens: the Dock hides and notifications go quiet. A game starts: your gaming desktop comes up. When it ends, everything comes back. Rules can watch apps, games, OBS, a focus session or the time of day.
- **Shortcut guide:** hold the `Windows` key to see every shortcut that works on your PC.
- **Full screen:** the notch turns translucent instead of leaving, and comes back to full strength under the mouse. In games, your clicks go through it. Each game can have its own setting.
- **Settings search:** type anywhere in Settings, or in `Alt+Space`, and change the option right there.
- **Capture** (`Win+Shift+S`): an area, a window or the whole screen, then arrows, boxes, text, numbers and blur. Also video, GIF, text on screen and a color picker.
- **Notifications in the notch**, with their history and "Do not disturb", which turns itself on in games and while you stream.
- **Shelf:** drop files on the notch while you switch folders or apps.
- **Workspaces:** one click reopens a set of apps, each in its place. **Overview** (`Win+Tab`): every window at a glance.
- **Game mode:** as soon as a game takes the screen, Niya almost falls asleep and gives its memory back.
- **Dock:** app groups, separators, and progress on the icons.
- **Widgets:** stacks, five-day forecast, batteries, shortcuts.
- **Music:** big lyrics on the whole screen, and a mini player you can put anywhere.
- **Files:** color tags, batch rename, ZIP files that open like folders, folder sizes.
- **And also:** pointer motion blur, timer and stopwatch, OBS scenes, pinned clipboard, smarter search, hot corners, automatic backups of your settings.

Each of these can be turned off. Settings > General > All features lists the switches.

| Overview | Capture |
| :---: | :---: |
| <img src="overview.webp" width="400" alt="The overview: four windows side by side, with their names"> | <img src="capture.webp" width="400" alt="A captured window with an arrow, a box, numbers and a blurred address"> |
| **Shortcut guide** | **Settings search** |
| <img src="guide.webp" width="400" alt="The shortcut guide, while the Windows key is held"> | <img src="settings-search.webp" width="400" alt="Settings: typing “notif” shows every matching option, ready to change"> |
| **Shelf and notifications** | **New widgets** |
| <img src="shelf.webp" width="400" alt="The shelf in the notch, with pictures, a folder and a video"><br><br><img src="notifications.webp" width="400" alt="Notifications in the notch, grouped by app"> | <img src="widgets.webp" width="400" alt="Forecast, batteries, shortcuts, and a stack showing the calendar"> |

## A closer look

| Control center | Search and apps |
| :---: | :---: |
| <img src="control-center.webp" width="400" alt="The control center, over the widgets"> | <img src="search.webp" width="400" alt="Search: 10 km in miles"><br><br><img src="apps.webp" width="400" alt="The apps panel"> |
| **Task Manager** | **Glass borders around windows** |
| <img src="task-manager.webp" width="400" alt="The Task Manager: programs, processor, memory, disk and graphics card"> | <img src="borders.webp" width="400" alt="Three windows with rounded glass borders"> |
| **Files** | **Settings** |
| <img src="files.webp" width="400" alt="The Files window"> | <img src="settings.webp" width="400" alt="The Appearance settings"> |

The files, windows, messages and figures in these pictures are made up. Wallpaper: [Awakening Sora - WALLHACK](https://steamcommunity.com/sharedfiles/filedetails/?id=3591326656), from the Wallpaper Engine Workshop. Song: *eternally* by outoftouch.

## Install

1. Right-click the ZIP > **Extract All**, for example into Documents. Niya does not open from inside the ZIP.
2. Open `Niya.exe`.
3. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. Niya has no paid signature, hence this warning.

Nothing is installed in Windows: everything, including your settings, stays in that folder.

## Good to know

- **Quit:** click the disc at the top left, then "Quit Niya". The Windows taskbar comes back right away.
- **Start with Windows, pin to the taskbar:** switches in Settings > General. “Without waiting” removes the ten seconds or so that Windows imposes on startup programs. Windows itself does the pinning: right-click Niya in the Start menu.
- **Windows Start menu:** `Ctrl+Esc`. The `Windows` key opens Niya's own apps panel.
- **Alt+Tab, Task Manager, glass borders:** adjust them or turn them off in Settings > Windows and files. `Ctrl+Alt+Tab` always opens the Windows switcher, and it is the Windows one that answers in full-screen games.
- **Win+Tab and Win+Shift+S** open Niya's overview and capture. To get the Windows ones back: Settings > Windows and files, and Settings > Capture and games, under “More options”.
- **Updates:** Niya looks for new versions and installs them the next time it starts. It only accepts versions signed by its author. You can turn this off in Settings > General.
- **What Niya looks at:** a few areas of the screen for the glass effect, a few keys for its shortcuts, the sound of Apple Music and Spotify for the spectrum, your notifications if you allow it in Windows, and the running programs while its Task Manager is open. None of it is saved or sent.
- **Internet:** updates, plus weather, lyrics, sharp covers and calendars if you turn them on.
- **Windows 11:** Niya was written and tested on Windows 10. If something looks wrong, on Windows 11 above all: Settings > General > About > Report a problem checks every part of Niya and writes a report with nothing personal in it. Please paste it into an issue.
- **Language:** English or French, following Windows. To choose yourself: Settings > General > Language.
- **Uninstall:** turn off "Launch Niya when you sign in", "Without waiting" and "Niya in the Windows Start menu" in Settings > General, quit Niya, then delete its folder and `%LOCALAPPDATA%\Niya`.
