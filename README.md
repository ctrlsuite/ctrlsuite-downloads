# CTRLSuite

Standalone desktop app for Windows that gives you the same control over your controller
that is usually reserved for drivers: deadzones, LEDs, calibration, polling rate.

## Installing

CTRLSuite for Windows comes in two forms — pick either:

- **Installer** (`CTRLSuite-Setup-<version>.exe`) — recommended. Installs the app with Start menu and desktop
  shortcuts and an uninstaller, and it can update itself.
- **Zip** (`CTRLSuite-<version>-win.zip`) — no installer: extract the folder anywhere and run `CTRLSuite.exe`. It
  tells you when a new version exists, but updating means downloading the zip again.

Both do exactly the same thing. Your profiles and settings are kept apart from the program, so you can switch from one
to the other, or update, without losing them.

> **Windows may warn you the first time** ("Windows protected your PC"): the app isn't code-signed yet. Click
> **More info → Run anyway**.

> **CTRLSuite asks for administrator permission every time it opens** (a Windows permission prompt). Accept it:
> HidHide and HIDMaestro (the virtual controller driver), which apply the deadzone to games, both need it.

> **Xbox controllers:** turn the deadzone on first, then open the game. A game that was already open keeps reading the
> real controller too: close it and open it again.

The interface uses **Microsoft WebView2**, which Windows 11 already has. If the window does not appear on an older
Windows 10, install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) from Microsoft.

## Where things are

| | |
|---|---|
| Installer and zip | [Latest release](https://github.com/ctrlsuite/ctrlsuite-downloads/releases/latest) |
| `latest.yml`, `.blockmap` | read by the app's own updater: there is no need to download them |
| Your profiles, themes and settings | `%APPDATA%\CTRLSuite` |
| License texts | in the app, *Settings → About and licenses* (summary [below](#licenses)) |

## What you need to download separately

Two features depend on third-party tools you install once:

**[HidHide](https://github.com/nefarius/HidHide/releases)** is required to apply deadzones to games.
It hides the physical controller from all other apps so games only see the corrected virtual one.
Requires a restart after install.

**HIDUSBF** is required only for the Overclock section. The app will walk you through downloading it and
pointing it to the right folder — you don't install it manually. The download link is inside the app.

## Welcome screen

On first launch, the app shows a prompt to move a stick or press a button. This isn't an aesthetic choice:
a controller is **not shown to the app until it sends something**. That's why a button press is needed before the app
can detect your controller.

As soon as the controller responds, the screen disappears. After **2 seconds**, *Continue without
controller* also appears — the app works fully without one (sticks can be simulated by dragging inside the
stick map with the mouse, and themes, licenses, and overclock don't need a controller).

If you turn on **Enable the deadzone at startup** in *Settings*, this is also the moment the deadzone switches on
by itself — once the controller has responded, never if you choose *Continue without a controller*.

## If the app crashed last time

If a session ended with the deadzone still active — a crash, a forced shutdown, a power outage — on the
next launch the app detects it automatically, makes the controller visible again **and restarts it**, the
same as pressing the *Restart controller* button. Without that step the pad would be unresponsive until
unplugged. The app reports this with a message when it happens.

Closing CTRLSuite with the deadzone on no longer leaves the controller unresponsive either. Shutting Windows down or restarting it is handled too: the app makes the controller visible again as Windows
ends the session, so the next start doesn't begin with a hidden controller. Turn on **Start CTRLSuite with
Windows** (*Settings → Startup*) and the app is also back by itself the moment you sign in.

## Sections

### Deadzone

Each stick (left and right) has its own **Custom deadzone** switch, in the header of its card:

- **Off** (how a new stick starts): the stick is **not filtered at all** — the input goes through raw, with no deadzone
  and no shape — and there is nothing to choose. The card shows only the map, the readout and the curve, greyed like a
  disabled control so that it reads as inactive at a glance.
- **On**: the stick gets the shape and the values chosen below. Switching it off again keeps them, so switching it on
  gets them back.

The **Same settings for both sticks** switch, just above the two sticks, links them: whatever you set on one applies to
the other, turning the custom deadzone on or off included. If you switch it on while the custom deadzone is on for one
stick and off for the other, the one that is on is used for both.

The **inner** deadzone and the **outer limit** are chosen separately. The inner deadzone has a switch of its own and starts
off (most people do not need it); switched on, its shape and size appear. The inner zone has two shapes, from
the *Inner deadzone shape* dropdown:

- **Cross** (default): each axis has its own threshold and is rescaled independently, so near center the
  stick snaps to the X/Y axes. This is what drivers and games have always done.
- **Round**: only the distance from center matters and the direction stays intact, with no axis snapping.
  Useful for those who want clean diagonals even with a barely-moved stick.

The shapes below instead change the **outer limit**. The old **Default** shape is not one of the choices any more:
a stick with the switch off is not filtered at all. A profile saved with it comes back with the switch **off**, so its
input is now raw, and the values it had are kept for when it is switched on.

| Shape | Behavior |
| --- | --- |
| **Default +** | Square outer limit with adjustable corner rounding: **Corners** at 100% = full square, 0% = circle. Recommended: **15–25%**. |
| **Circle** | Circular outer limit: the maximum output is a circle. |
| **Square** | Projected onto a square: at full diagonal both axes reach 100% (X = Y = 1). |
| **Limit** *(in testing)* | Past the inner deadzone (the same one the other shapes have) the input goes through unchanged, and the stick may run past the circle up to the **Outer tolerance** (recommended: **10–15%**); beyond that it is held on the edge of a square with rounded corners; the map tints what lies past that edge. A software fix for a stick whose gate is not quite round. |

Each stick also has a **Response curve** switch, off to begin with: switched on, it lets you choose how the output grows with
the deflection — **Linear** (as it comes), **Exponential** (finer near the centre), **Sinusoidal** (soft at the centre and
near the edge) or **Custom**, which you draw: drag the points, click in the empty to add one, double-click a point to remove it
(the *Start from a curve…* menu gives you a linear, exponential, sinusoidal or ease-out curve to bend). The direction is never
touched and full deflection is still full. The drawn line is part of the profile, so exporting a profile exports it too.
The chart under the map shows the result as you change it. The custom editor works with the mouse (or touch), not yet with the keyboard.

The **Deadzone in games** card has two buttons: **Enable deadzone** and **Restart controller** (the
latter with a border and text in the theme's secondary color, to tell it apart from the main action).
The device to hide from games is chosen **automatically**, by matching the vendor and product ID of the
controller the app is reading against the devices listed by HidHide. A device you pick yourself is kept while it is
connected; plug in a different controller instead and the app moves to that one.

The automatic match steps back when it's not sure: with **two identical pads connected** the two are
indistinguishable by vendor/product ID, and if the controller doesn't appear among HidHide's devices (can
happen over Bluetooth) there's nothing to match. In those cases *Advanced settings* opens automatically
and the message explains what to choose. A manually made choice is **never** overwritten by the automatic
logic.

The **Emulate** menu — inside *Advanced settings* — chooses what type of controller games will see. It is
**Xbox 360 (XInput)** by default for every controller, PlayStation ones included: games understand it best (DS4Windows
does the same), and it avoids problems like Rocket League ignoring a DualSense. If you'd rather have the PlayStation
button symbols in games that support them, choose **DualSense**. Your choice is remembered for each controller, so you
don't have to pick it again next time.

**To apply deadzones to games (Windows):**

1. Install [HidHide](https://github.com/nefarius/HidHide/releases) (once, requires a restart).
2. Open CTRLSuite and accept the administrator permission prompt.
3. In the Deadzone section, press a button on the physical controller to detect it, choose what to emulate
   (Xbox 360 or DualSense), and press **Enable deadzone** (or use the tray menu — or let it start by itself, see *Settings*).
4. In the game, set the deadzone to 0 and let the app handle it.

Editing a profile does **not** write over it. What you change is a working copy: the profile's name gets a **star** and three
buttons appear next to its menu — **Save** (into the profile), **Save as new** (a new profile; the one you started from stays as it was) and **Restore** (throws the changes away).
Something that would take the changes away — picking another profile, importing one, closing the app — asks first. The
working copy is kept on disk as you edit: after a crash or a power cut, the next start says what was left unsaved and asks
whether to update the profile, create a new one or discard it. Themes work the same way, and on their own: changing the theme never asks about the deadzone profile, and choosing another profile never asks about the theme (only closing the app is about both).

Profiles can be created, renamed, deleted, exported, and imported
(`.ctrlsuite.json`; files exported by earlier versions still import). You can also switch profile from the tray icon's
menu (see [Tray](#tray)). *New* buttons are green, buttons that delete or remove are red, and buttons that apply something (*Apply now*, *Apply*) are blue.

### Buttons

Right under *Deadzone* in the sidebar.

Every binding has its own switch.

**Back buttons (DualSense Edge).** *Add binding*, choose **Left back button (DualSense Edge)** or the right one, then what it
becomes: another controller button (with the deadzone on) or a keyboard key. If the profile saved on the controller already
gives them a function, the controller may send that too: remove it there, with a PS5 or PlayStation Accessories.

**Mute button → Discord.** *Add binding*, choose **Mute button (DualSense)** as the button (DualSense or DualSense Edge),
press *Record* and press a combination you never use (for example Ctrl + Alt + M). Then in Discord go to **User Settings →
Keybinds**, add a keybind with the **Toggle Mute** action and record the same combination there — you can even press the
controller's mute button while Discord is recording. It has to be a keybind added there: Discord's built-in shortcuts, such as
Ctrl + Shift + M, only work while Discord's window is in front. If a game runs as administrator, Discord only hears its
keybinds if you start Discord as administrator too. It works with or without the
deadzone, as long as CTRLSuite is open (the notification area is enough). The mute button's light stays off: Discord already
plays a sound. Over Bluetooth the button may only be seen after the app has sent the controller its LED settings or the deadzone
has been on once. For a few seconds after the app starts, and after the deadzone is switched on or off, the mute button isn't read
while Windows restarts the controller.

**Bindings.** *Add binding*, choose a controller button, then what it becomes:

- **Another controller button** (for example, swap Cross and Circle): only works **with the deadzone on**, because games then
  read CTRLSuite's virtual controller. With the deadzone off they read your real controller, which can't be changed.
- **A keyboard key or combination** (press *Record*, then the keys; Esc cancels): works **always**, while CTRLSuite is open.
  With the deadzone on, the game no longer gets the original button; with it off, it gets both the button and the keys, so
  it's best for buttons your game doesn't use (PS, touchpad, Share).

### Controller test

Inspired by [GuliKit Test & Cal](https://test.gulikit.com) (independent implementation). Works with any
controller read by the Gamepad API: Xbox One/Series/Elite, DualShock 4, DualSense, Switch Pro, XInput pads.

- **Sticks and circularity**: trace of the reached edge and average error relative to a perfect circle.
- **Buttons and triggers**: names based on controller type (Xbox, PlayStation, Nintendo), count of already
  tested buttons, analog trigger values, raw values for all axes and buttons.
- **Vibration**: strong/weak motors with adjustable duration and, where the controller supports it (Xbox
  One/Series on Windows), trigger vibration.
- **Stick resolution**: minimum step between two axis values and estimated number of levels (e.g. 256 = 8 bit).
- **Update rate**: current, maximum, and average frequency, average interval and jitter — via Gamepad API
  (limited by the browser to roughly 250 Hz) or via HID, reading device reports directly.

With the deadzone active the controller is hidden from the Gamepad API: the section still follows it,
reading it via HID (the header indicates this). Only **vibration** and the *Measure (Gamepad API)* button
require the deadzone to be off — use *Measure over HID (precise)* as an alternative for the update rate.

### LED Lights

As in Steam Input, for DualShock 4, DualSense, and DualSense Edge:

- **light bar**: color (picker, hex code, or preset) and brightness;
- **player LEDs** (DualSense): off, 1, 2, 3, 4, or all;
- **microphone LED** (DualSense): off, on, or blinking.

Settings are per model and are automatically reapplied when the controller connects, even with the app
minimized to the tray (the color is not saved to the controller, exactly as with Steam). Controllers added
once are recognized automatically on subsequent launches. After using PlayStation calibration, which resets
the light bar, the colors are restored when leaving the section.

Via USB it works without limitations. Via Bluetooth it must be explicitly permitted: the first command puts
the controller in extended mode and, until it is turned off and on again, the Gamepad API (and therefore
the Deadzone section) and games that read it in standard mode might stop receiving its input.

### PlayStation Calibration

Stick center and range calibration for Sony controllers, powered by an offline build of
[DualShock Tools](https://dualshock-tools.github.io/) (v2.34). The controller must be connected **via USB**.
Supports DualShock 4 v1/v2, DualSense, DualSense Edge, and PS VR2.

> Xbox controllers, clones, and third-party pads **cannot** be calibrated here — this uses factory
> commands specific to Sony firmware.

Features beyond the original site:

- Each calibration entry can have a **name**. It is asked for before saving to the controller, so *Cancel* really stops the
  save; a calibration that is already in the history (for example one you just restored) is saved without asking. The name
  can be changed later with *Rename*. Questions and names appear in the app's own dialog (not a system window):
  **Enter** confirms and saves the name, **Esc** cancels, and a deletion starts with *Cancel* selected.
- **If the calibration in the controller is not the one the app last knew** (for example you calibrated with another tool), or
  it is the same but you deleted it from the history, the app tells you when you connect a DualSense or DualSense Edge and
  lets you **Save** it with a name, **Restore another** calibration (the current one is kept in the history first) or
  **Ignore** it (it is not added to the history, and you are not asked again). Nothing is asked if it is the same as before
  and it is in the history.
- The entire calibration history can be **exported** to a JSON file and **imported** back — existing
  calibrations are not duplicated.
- **25 calibrations** are kept per controller instead of 10.
- If your controller was already authorized elsewhere in the app, the Connect step is skipped automatically.
- The language follows the app — changing it in *Settings* also changes it here, without reopening the
  section.
- Fix: saving a calibration restored from history no longer creates a copy with the current date; the
  original remains, moved to the top and marked *Current* only once.

### Switch Pro Calibration *(experimental)*

For the original Nintendo Switch Pro Controller, connected via USB:

1. **Center**: average of the resting position (the measurement is discarded if the sticks move).
2. **Range**: rotate the sticks along the edge, with a completion indicator.
3. **Save**: plausibility checks, writing to the *user* calibration area of the controller's memory
   (`0x8010`) and readback for verification.

The factory calibration is never overwritten: *Restore factory* only clears the user calibration. On first
connection the app saves a backup of whatever user calibration it finds, which can be restored at any time.

### Overclock *(Windows only)*

Raises the frequency at which Windows reads the USB controller (polling) using
[HIDUSBF](https://github.com/LordOfMice/hidusbf) by SweetLow.

> **The HIDUSBF driver is not included in the app.** The section shows **Download the driver**, which
> opens its author's GitHub page, and **Choose the folder…**, which asks where it was extracted. The app
> recognizes the official archive structure and copies the right files automatically — you don't need to
> place them manually. Files it can't place with certainty are left alone: installing the wrong version
> is worse than not finding it.

When a newer HIDUSBF comes out (new versions are often needed after a Windows update), the app tells you at start-up
and shows a note in the Overclock section: download it, extract it, press **Choose the folder…** and reinstall the
driver.

Two driver variants:

- *Standard, up to 1000 Hz*: signed, no other requirements. **Recommended.**
- *Patched, up to 4000 / 8000 Hz*: requires a USB 3.x controller, the Microsoft `usbxhci` driver, and
  **Windows Memory Integrity disabled**, otherwise the driver won't load. Point the app at the folder where you extracted
  HIDUSBF: it takes the builds signed by Microsoft (`AMD64_AS`), which also load with **Secure Boot** on. If Windows
  refuses the driver anyway, the app tells you and puts the controller back to its default rate. Turning Secure Boot off is not recommended:
  anti-cheat systems such as Easy Anti-Cheat may then refuse to start your games.

How to use: install the driver once (requires running as administrator), then select your target frequency
and press **Apply**. The app restarts the device and the **Measured rate** counter shows actual reads
per second when you move a stick. If the requested frequency isn't reached, the app says so and notes the
actually measured value next to the controller (e.g. *measured 1000 Hz*).

With a PlayStation controller you can let the app find the best setting: **Find the maximum** tries each rate, counts
how many readings really arrive, and keeps the lowest rate that reaches the highest count (about half a minute; switch
the deadzone off first). Every time it starts, the app checks that the overclock you chose is still active — a Windows
update or another USB port can remove it — and tells you what to do if it is not.

The overclock applies to one controller on one USB port. If you plug in another controller, or move yours to a
different port, the app tells you it is running without the overclock, so you can apply it there too. Keyboards and
mice that also act as a joystick are hidden from the list; **Show all USB devices** shows them.

*Default (remove)* removes the filter and frequency. Set all devices back to *Default* before clicking
**Remove driver** — a device pointing to a missing filter driver stops working until you uninstall and
rescan it from Device Manager.

> This section has not yet been tested on real Windows hardware.

### Settings

Open from the sidebar or from **Edit → Settings…** (`Ctrl+,`). It has the language and theme,
the **Startup** option, **Updates**, and **About and licenses**.

**Language.** The app starts in **English** and can be switched to **Italian** from the *Language* menu.
The choice applies immediately, **without restarting**, and the tray menu follows it too.

**Theme.** A theme is made of **three colors**: background, primary, and secondary. Everything else —
panels, borders, grids, dimmed text, transparencies, hover tints — is derived from those three
automatically, so it works with a light background too. Button text contrast is calculated via WCAG and
picks the more legible between light and dark, but can be forced with *Button text* when you prefer the
aesthetic.

Two built-in read-only themes are included: **Default** and **Neon** (`#00FFFF` and `#FF00FF` on black).
Changing the colors shows a live preview but does not write over the theme: the name gets a star and **Save** / **Save as new**
appear. **Save** writes into a theme of your own; a built-in theme is never modified, so for it there is only **Save as new**.
Your own themes can be renamed and deleted. The theme also applies to the PlayStation Calibration section.

**Startup.** **Start CTRLSuite with Windows** (Windows only) opens the app by itself when you sign in, in the notification
area, with the administrator permission it needs and without asking you every time. (A shortcut in Windows' own Startup folder
doesn't work for this app: Windows silently skips programs that need administrator rights there.) Open the app from the
tray whenever you like. If you uninstall CTRLSuite, untick it first.

**Controller overlay.** **Show the controller overlay over games** (off by default) puts a small drawing of your controller on
your screen, showing the buttons, triggers and sticks as you press and move them. Choose a corner under **Position**, or **Custom**
to put it anywhere: press **Move the overlay**, drag it where you like and press **Done**. **Reset position** puts it back
where it was before you moved it. You also choose its size
(small, normal or large). It recognizes the controller by itself: a DualSense gets the PS5 drawing, a DualShock 4 the PS4
one, and Xbox and other controllers the Xbox one, each with its own button symbols (✕ ○ □ △ or A B X Y). If your controller is
none of these, pick the drawing closest to it under **Drawing**. The triggers fill up as you press them. It is see-through,
and faded while no controller is connected. Its colours are yours to choose, in the same card: **Controller color** and
**Button color**, each Primary or Secondary (your theme's) or Custom, with a colour picker. Pressed buttons light up in a
clearly lighter shade of the button colour, or in the colour you pick under **Pressed button color**. The **Opacity** slider sets how see-through it is, from 20 % to 100 %.
The mouse goes straight through it and it never takes control away from the game. It does not show over games running in
**exclusive fullscreen**: switch the game to borderless window (often called "borderless" or "windowed fullscreen").

The **Enable the deadzone at startup** checkbox is off by default. When it is on, the deadzone
switches itself on as soon as the controller is recognized — you open the app, move a stick, and you're set. You can
still adjust the deadzone live while it's on.

- It only happens if the controller is confirmed (a button pressed or a stick moved), **not** if you choose
  *Continue without a controller*, and only **once per launch**: if you switch it off, it doesn't come back on its own.
- It needs the same things as the *Enable deadzone* button: Windows, HidHide installed, and the app running as
  administrator (it asks for that itself when it opens). If something is missing, or the app can't be sure which device to hide from games, a notice says so
  and nothing is switched on.
- PlayStation controllers work from the first time you plug them in. Only one you took out with **Remove** in *LED lights*
  needs you to press **Enable deadzone** yourself once.
- The virtual controller is an Xbox 360 pad by default, which games handle best, so it works even when the game
  opens with the deadzone already on. If you switch **Emulate** to *DualSense*, a game that doesn't know it (Rocket
  League) may ignore it.

**Updates.** At every start CTRLSuite looks online for a newer version (untick *Check for updates at startup* to stop
that; *Check for updates now* looks on demand). That is the only network connection it makes, and it sends no personal
data. **It never downloads or installs anything without your yes**:

- With the **installer** version, yes downloads the update and installs it by itself — the app closes and reopens in the
  new version. If the deadzone is running it is switched off first, the same way its own button does it, so your
  controller is ready again afterwards.
- With the **zip** version, yes opens the download page: get the new zip and extract it over the old one, or install with
  the installer.
- *Cancel* means "not now": you'll be asked again the next time you open the app.

## Tray

The **X closes the app**, with the usual cleanup (virtual controller removed and device visible again). To
keep applying the deadzone while gaming, use the **first button in the title bar**, which hides the window
to the notification area instead of closing it, while **Minimize** sends it to the
taskbar.

**Double-click** the tray icon to open the window again. Right-clicking it gives you: *Open CTRLSuite*, *Enable/Disable deadzone*, *Profiles*, and
*Close CTRLSuite*.

Both the X and *Close CTRLSuite* ask **Close CTRLSuite?** first, so the deadzone is not switched off by a slip.
Pressing Enter answers *Cancel*.

*Profiles* lists the **five profiles you used most recently**, the latest first, with the active one ticked; pick one
and it becomes the active profile at once, even while the deadzone is running. It never lists them all, so it stays
usable however many profiles you have: when there are more, the last entry is *More profiles…*, which opens the
window, where they all are. The menu, its tooltip and the notification you get the first time the window goes to the
tray are in the language you chose in the app.

The icon is **colored in the theme colors** when the deadzone is active (body in secondary color, buttons
in primary) and **light gray** when it's off. *Close CTRLSuite* hides the window and icon immediately, then
removes the virtual controller and makes the hidden device visible again before fully exiting — this usually
takes less than a second.

## Licenses

CTRLSuite is proprietary: all rights reserved. From 2.0 it is written in Rust and contains these third-party components,
each under its own license:

- Rust libraries (tao, wry, hidapi and the ones they use): MIT, Apache 2.0 and similar.
- Microsoft WebView2 loader: BSD. The engine itself is the one already in Windows.
- .NET runtime, in the virtual controller program: MIT.
- HIDMaestro © HIDMaestro Contributors: MIT.
- DualShock Tools © the_al: MIT.
- Bootstrap and jQuery: MIT. Font Awesome Free: icons CC BY 4.0, fonts SIL OFL 1.1, code MIT.

HidHide (Nefarius) and HIDUSBF (SweetLow) are **not** included: they are installed or downloaded separately.
