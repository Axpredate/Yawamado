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

![The page Widgets, where a widget is dragged on a small picture of the screen](images/window-layout.png)

- **Widgets:** clock, bar, calendar, dock, island, sound bars, and notes with a focus timer. Each has several looks and can be turned off.
- **Your order:** on the page "Widgets", drag them on a small picture of your screen and pull a corner to change their size.
- **Wallpaper:** five drawn pictures come with the app. You can also use your own picture, or a folder of pictures that change by themselves.
- **Moving scenery:** falling leaves, rain, snow, stars or fireflies over the picture.
- **Video:** an MP4 file as wallpaper, without sound, up to 3840 x 2160. It rests when windows cover the desktop.
- **Colors and fonts:** eight color sets, single colors, and the fonts on your PC.
- **A bar of its own:** on any edge of the screen, floating or along the whole edge, clear, tinted or with a blurred piece of the wallpaper. It shows your
  programs, the open windows with their names and the clock, and, if you like, music, sound, network, battery, processor, memory and graphics card. Off at first.
  Right-click a program to pin it, to start it as administrator or to see where its file is, or drop a program on the bar to pin it. The bar can stay, hide until the mouse comes, or hide only while a window reaches it.
- **A quick panel:** click the sound, the network or the battery on the bar for volume, brightness, music and the next preset. First turn these values on for the bar.
- **Its own Start menu:** search for programs, settings and files, type `12*3` or `5 km in mi` for the answer, your pinned programs, and the buttons to lock or shut down the PC. The button in the bar opens it, and the Windows key too if you turn that on.
- **Only one bar:** ours can hide the taskbar of Windows completely while it is on. This is new and hardly tested yet. The icons of other programs beside the clock stay in the taskbar: the arrow on our bar shows it for a moment. Turn the bar off or close Yawamado, and the taskbar comes back.
- **Taskbar:** a preset can hide the taskbar or give it the color of the preset. It can move its buttons to the left, show the names of programs on them, show seconds in the clock, and
  hide the search or the button "Task view".
- **Look of Windows:** a preset can choose light or dark, the accent color and the mouse pointer. It can hide the desktop icons, make the lists in the Explorer compact, and bring
  back the classic menu. Folders that you pick get an icon in the color of the preset.
- **Easy to find:** the first page has the looks and four large switches. Search every setting with Ctrl+F, and take back a change with Ctrl+Z.
- **Nothing is lost:** your own settings of Windows come back with another preset and when you quit the app.
- **Your programs:** put them into the bar, the dock or the island.
- **Sharing:** save your setup as a preset and export it as one file for a friend. You can also share only its colors, layout or single widgets.

![The quick panel above the bar, with music, volume and brightness](images/quick-panel.png)

![The page Wallpaper with moving scenery](images/window-wallpaper.png)

## Install

1. Download the file that ends with `-windows-x64.zip` from the [newest release](https://github.com/Axpredate/Yawamado/releases/latest).
2. Right-click it, choose "Extract All", and pick a folder where it can stay, for example `Yawamado` in your user folder.
3. Open `yawamado.exe` in that folder.
4. The first page asks if the app shall start with Windows. You can change that later on the page "General", and turn on "Show in the Start menu" there.

It needs no administrator rights. The files `mapledesk*.exe` in the folder only start the new programs; they are there for updates from older versions.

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
- The names of open windows are used only to draw them in the bar. They are never saved or sent.
- The option "Windows key" of the bar is off at first. If you turn it on, the app asks at each key only "is it the Windows key?". Nothing is kept or sent. A virus scanner may still ask about it.
- An exported preset has the picture, colors, fonts and layout, and up to 20 pictures of its slide show with their names. A video is not in it. Your programs and private settings are not in it.

## What it uses

Measured on one PC on 28 and 29 December 2026, at 1920 x 1080, with Maple dusk and up to seven widgets:

| | Memory of its own | Memory as in the Task Manager's "working set" | Processor |
|---|---|---|---|
| Widgets, no music | 16 to 22 MB | 44 to 62 MB | at most 16 milliseconds in 8 seconds |
| Settings window, only while it is open | 18 to 26 MB | 36 to 52 MB | none without input |
| Moving scenery, if turned on | 9 to 12 MB | 16 to 20 MB | 0.4 % of one core with leaves, up to 3 % at full strength |
| Video of 1920 x 1080, if turned on | 96 to 105 MB | not measured | about 4 % of one core |

The sound bars use about 3 % of one core while music plays. Widgets behind other windows stop, and everything rests while the screen is locked.

## What you need

- Windows 11, 64-bit. Windows 10 may work, but has not been tested.
- About 15 MB of disk space, and the same again for the version before after an update.
- Tested on one screen at 100 % scaling. Other scalings and a second screen may still have mistakes.
- Screen readers cannot read the settings window yet. It can be used with the keyboard.

## Questions

**How do I remove it?** On the page "Presets", choose "My own setup"; that brings back your wallpaper from
before, unless you have picked another one for it. On the page "General", turn off "Start with
Windows" and "Show in the Start menu". That also removes its task in the Task Scheduler of Windows, which starts it soon after you sign in. Then quit the app in its menu beside the clock of Windows and delete its folder. To delete your settings
too, delete the folder `%APPDATA%\Yawamado`, and `%APPDATA%\MapleDesk` if it is there.

**Where are my settings?** In `%APPDATA%\Yawamado`. Paste that into the address line of the Explorer.
In older versions the folder was `MapleDesk`. It stays as a copy; you may delete it.

**The app says that my settings file was damaged?** That can happen when the PC loses power while it saves. The app then uses the copy from before the last change. The damaged
file is kept beside it as `config.toml.damaged` at the next change.

**How do I share a preset?** On the page "Presets", choose "All of it..." or "Only some of it..." in the row "Share this preset". The other person chooses "Import a preset...", or drops the
file on the window, and sees what is in it first. Files with only some parts need version 0.2.0 or newer.
Share only pictures and fonts that you may give to others.

**Is the source code here?** No. The code is not public. This page has the finished app, its description and a place to report problems.

**Something is wrong?** Please [report it](https://github.com/Axpredate/Yawamado/issues). The file `%APPDATA%\Yawamado\logs\yawamado.log` can help. It can
have folder names of your PC in it, so read it before you share it.

## Planned

Ideas for later versions, without dates: widgets that you build yourself, and presets that change by the time of day.

## Credits

- Font: [Shippori Mincho](https://github.com/fontdasu/ShipporiMincho), under the SIL Open Font License 1.1 (`OFL.txt` in the download).
- Written in Rust, with the libraries `windows` and `toml` and what they need, under the MIT or Apache 2.0 licences
  (`LICENSES-OF-LIBRARIES.txt` in the download).
- The five wallpapers were drawn for this app.

## Terms of use

Yawamado is free to use, at home and at work. You may share the unchanged download, with a link to this page. You may not publish it, or a changed copy of
it, under another name, or sell it. Presets that you make are yours. The app comes without any warranty. The libraries and the font in it have their
own licences, which these terms do not change.
