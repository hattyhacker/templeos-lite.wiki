## New Features

- [Functions](#Functions)
- [Eve](#Eve)
- [Visual Improvements](#Visual-Improvements)
- [Simpler, Backwards-Compatible UI](#Simpler-UI-Defaults-while-Retaining-the-Original-Functionality)
- [New Keyboard Shortcuts](#New-Keyboard-Shortcuts)

### Functions

- `MouseSet(<uint>)`: Changes the mouse cursor based off of the (unsigned int) index number, defaults to the classic cursor

---

## Eve

`Eve` is a supplemental library to `Adam`, made to mirror Adam while providing new functionality.
All the new improvements and changes will be applied under the `/Eve/` folder.
New files and folders will be set up similar to `/Adam/` but will be a bit more accurate to the new functionality they provide.
The goal of `Eve` is to integrate seamlessly with TempleOS while being modular and optional.

---

### Visual Improvements

TOSL applies visual improvements to make use a bit more friendly.
New mouse cursors have been added and can be changed with `MouseSet`.

---


### Simpler UI Defaults while Retaining the Original Functionality

TOSL reduces sensory overload by defaulting new terminal windows to be full-screen.
The borders are also disabled to allow maximum viewing area for newcomers.
Borders can still be toggled by `Ctrl`+`b` and `WinMax;` like in standard TempleOS.

TOSL hides away AutoComplete by default, having the default window to not show any text or common keyboard tips.
It will still auto-complete text for the user and functions the same.
It can still be toggled with `Alt`+`a` and `Alt`+`Shift`+`a`.

TOSL is based on the last release of TempleOS, the TempleOS Lite ISO.
Therefore it is not intended to be a huge system full of demos and other useful code snippets.
Instead, demos and all other non-system files will be provided as ISOs to load.

---

### New Keyboard Shortcuts

New key combos are created for faster navigation and common commands:
- `Alt`+`d`: Perform `Dir;` and list the contents in the current directory (works in DocEdit mode)
- `Alt`+`/`: Change to the root "`/`" directory
- `Alt`+`.`: Change to the home "`~`" directory, or change to `/Misc/` (will probably move to a more common folder like `/Downloads/` in the future)
- `F8`: Run the `NewGodSong;` utility for a more diverse way to auto-generate GodSong files that auto-saves for future listening
