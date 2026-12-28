<img src="images/logo.svg" width="96" alt="The logo of Yawamado: a river of evening light in a valley">

# Yawamado

Yawamado gives your Windows desktop a calm look: a wallpaper with a clock, a calendar, a music bar and other small widgets that match it.

![The preset Maple dusk: an autumn evening with a large clock, a calendar and a bar with music](images/maple-dusk.jpg)

**[Download the newest version](https://github.com/Axpredate/Yawamado/releases/latest)** · free · Windows 11, 64-bit

## Two looks to start with

A preset holds the wallpaper, layout, widgets, colors and font together. Switch in the window, in the menu beside the clock of Windows, or
with Ctrl+Alt+P.

| Maple dusk | Moon lake |
|---|---|
| ![Maple dusk](images/maple-dusk-small.jpg) | ![Moon lake](images/moon-lake-small.jpg) |

In the pictures the calendar is turned on and the focus timer is running. At first the calendar is off; turn it on on the page "Widgets".

## Make it yours

![The page Layout, where widgets are dragged on a small picture of the screen](images/window-layout.png)

- **Widgets:** clock, bar, calendar, dock, island, sound bars, and notes with a focus timer. Each has several looks and can be turned off.
- **Layout:** drag the widgets on a small picture of your screen and pull a corner to change their size.
- **Wallpaper:** five drawn pictures come with the app. You can also use your own picture, or a folder of pictures that change by themselves.
- **Moving scenery:** falling leaves, rain, snow, stars or fireflies over the picture.
- **Colors and fonts:** eight color sets, single colors, and the fonts on your PC.
- **Your programs:** put them into the bar, the dock or the island.
- **Sharing:** save your setup as a preset, export it as one file and give it to a friend.

![The page Wallpaper with moving scenery](images/window-wallpaper.png)

## Install

1. Download the file that ends with `-windows-x64.zip` from the [newest release](https://github.com/Axpredate/Yawamado/releases/latest).
2. Right-click it, choose "Extract All", and pick a folder where it can stay, for example `Yawamado` in your user folder.
3. Open `yawamado.exe` in that folder.
4. On the page "General" you can turn on "Start with Windows" and "Show in the Start menu".

It needs no admin rights. The files `mapledesk*.exe` in the folder only start the new programs; they are there for updates from older versions.

**"Windows protected your PC":** Windows may show this at the first start, because the app is not signed with a paid certificate. If you got the
file from the release page here, choose "More info", then "Run anyway".

**Smart App Control:** on some PCs this part of Windows 11 blocks programs without a signature completely, sometimes only some of them. Then the
settings window or the moving scenery does not open, and the app says why. A version from the Microsoft Store is planned for these PCs.

## Updates

15 seconds after it starts, the app asks GitHub once if there is a newer version. If so, it tells you and shows what is new. Nothing is
downloaded until you click "Update now". The download is checked before it is used, your settings and presets stay, and the version from before
is kept in the folder `previous-version`. You can turn off the question at the start on the page "General".

## Privacy

- The question about a new version is the only time the app goes online by itself. It sends its name and version. GitHub also sees your internet address,
  as with every page that you visit.
- There is no account, no advertising and no tracking.
- The title of the music and the sound level come from Windows and are used only to draw them. Sound is not recorded.
- An exported preset has the picture, colors, fonts and layout. Your programs and private settings are not in it.

## What it uses

Measured on one PC on 28 and 29 December 2026, at 1920 x 1080, with Maple dusk and up to seven widgets:

| | Memory of its own | Memory as in the Task Manager's "working set" | Processor |
|---|---|---|---|
| Widgets, no music | 16 to 22 MB | 44 to 62 MB | at most 16 ms in 8 seconds |
| Settings window, only while it is open | 20 to 26 MB | 36 to 52 MB | none without input |
| Moving scenery, if turned on | 9 to 12 MB | 16 to 20 MB | 0.4 % of one core with leaves, up to 3 % at full strength |

The sound bars use about 3 % of one core while music plays. Widgets behind other windows stop, and everything rests while the screen is locked.

## What you need

- Windows 11, 64-bit. Windows 10 may work, but has not been tested.
- About 15 MB of disk space, and the same again for the version before after an update.
- Tested on one screen at 100 % scaling. Other scalings and a second screen may still have mistakes.
- Screen readers cannot read the settings window yet. It can be used with the keyboard.

## Questions

**How do I remove it?** On the page "Presets", choose "My own setup"; that brings back your wallpaper from
before, unless you have picked another one for it. On the page "General", turn off "Start with
Windows" and "Show in the Start menu". Then quit the app in its menu beside the clock of Windows and delete its folder. To delete your settings
too, delete the folder `%APPDATA%\MapleDesk`.

**Where are my settings?** In `%APPDATA%\MapleDesk`. Paste that into the address line of the Explorer.

**How do I share a preset?** On the page "Presets", choose "Export...". The other person chooses "Import a preset...", or drops the file on the window.
Share only pictures and fonts that you may give to others.

**Is the source code here?** No. The code is not public. This page has the finished app, its description and a place to report problems.

**Something is wrong?** Please [report it](https://github.com/Axpredate/Yawamado/issues). The file `%APPDATA%\MapleDesk\logs\mapledesk.log` can help. It can
have folder names of your PC in it, so read it before you share it.

## Planned

Ideas for later versions, without dates: videos as wallpaper, sharing slides together with a preset, and a search for your programs.

## Credits

- Font: [Shippori Mincho](https://github.com/fontdasu/ShipporiMincho), under the SIL Open Font License 1.1 (`OFL.txt` in the download).
- Written in Rust, with the libraries `windows` and `toml` and what they need, under the MIT or Apache 2.0 licences
  (`LICENSES-OF-LIBRARIES.txt` in the download).
- The five wallpapers were drawn for this app.

## Terms of use

Yawamado is free to use, at home and at work. You may share the unchanged download, with a link to this page. You may not publish it, or a changed copy of
it, under another name, or sell it. Presets that you make are yours. The app comes without any warranty. The libraries and the font in it have their
own licences, which these terms do not change.
