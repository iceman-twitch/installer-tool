# Installer Builder Tool

A desktop GUI tool (Python, Tkinter) that generates a single, self-contained
Windows installer `.exe` for any application you package as a ZIP archive.
No external installer framework, no build server — the tool itself produces
a ready-to-ship setup file with PyInstaller.

The generated installer targets Windows XP through Windows 11, on both x86
and x64, and includes its own uninstaller, invoked with a `--uninstall`
command line switch.

## Contents

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Running the builder](#running-the-builder)
- [Builder options](#builder-options)
- [What the generated installer does](#what-the-generated-installer-does)
- [Uninstalling](#uninstalling)
- [Compatibility notes](#compatibility-notes)
- [Project layout](#project-layout)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)

## What it does

You point the builder at a ZIP file containing the application you want to
distribute, fill in a few project details, pick a visual style, and click
Build. The tool:

1. Base64-encodes your ZIP payload (and, optionally, a background music
   track and a set of slideshow images) directly into a generated Python
   source file.
2. Fills that source template with your project settings — app name,
   version, publisher, install path, UI style, language, and so on.
3. Runs PyInstaller against the generated source to produce a single
   `.exe` with everything embedded, and copies it to `output/<AppName>_setup.exe`.

The result is one file you can hand to end users. It needs nothing besides
itself to run — the payload, artwork, and audio all live inside the binary.

## Requirements

To run the **builder** itself:

```
pip install pillow pyinstaller
```

To ensure the **generated installer** can register shortcuts and play music,
have these installed in the same Python environment before you build (PyInstaller
bundles whatever it finds at build time):

```
pip install pywin32 pygame
```

If `pygame` or `pywin32` are not present, the generated installer still works —
it falls back to `winsound` for `.wav` playback and silently skips shortcut/
taskbar-pin creation where the COM automation is unavailable.

Building the final `.exe` is a Windows-only operation (it depends on `winreg`,
`ctypes.windll`, and Windows shell APIs), so run the builder on Windows.

## Running the builder

```
python installer_builder.py
```

This opens a four-tab window: **Project**, **Multimedia**, **Installer UI**,
and **Build & Log**.

## Builder options

### Project tab

- **Application name, version, publisher** — used throughout the generated
  installer's UI, registry entries, and window titles.
- **Architecture** — choosing 64-bit or 32-bit sets the default install
  path to `C:\Program Files\<AppName>` or `C:\Program Files (x86)\<AppName>`.
  You can override the path manually; use the "Default" button to recompute it.
- **Main EXE file name** (optional) — the executable inside your ZIP that
  Start Menu / Desktop / Taskbar shortcuts should launch. If left blank,
  the installer looks for the first `.exe` it finds in the installed folder
  at install time.
- **Input ZIP** — the archive containing everything to be installed. Its
  internal folder structure is preserved on extraction.
- **Installer icon** (optional `.ico`) — used as the icon for the generated
  `.exe` itself (and, by extension, the shortcuts, unless a main EXE with
  its own icon is specified).
- **Installer language** — English or Hungarian. This only affects the text
  shown by the generated installer (window titles, wizard pages, uninstall
  prompts); it does not affect the builder tool's own interface.

### Multimedia tab

- **Background music** (MP3/WAV) and **when it plays** — not at all, as
  soon as the installer starts, or when file copying begins.
- **Slideshow images** (PNG/JPG) — used by the Fullscreen Borderless UI
  style as a rotating background (one image every 5 seconds).

### Installer UI tab

- **Basic (windowed)** — a traditional, centered wizard window with a
  colored title banner, a step indicator, and Back/Next/Install/Close
  buttons across five pages: Welcome, Install location, Shortcuts,
  Progress, Finish.
- **Fullscreen Borderless** — a borderless, fullscreen window
  (`overrideredirect` + `-fullscreen`) that plays the image slideshow across
  the entire screen, with the same wizard pages rendered as a floating,
  drop-shadowed dark card kept on top of the slideshow at all times.
- **Create uninstaller** — when checked, the installer registers itself
  under Programs and Features (`Uninstall` registry key) so it can be
  removed from Windows' standard uninstall list, in addition to running
  `<installer>.exe --uninstall` directly.

### Build & Log tab

Shows the live PyInstaller build output. Any failure (missing ZIP, PyInstaller
error, etc.) is reported here and as a message box.

## What the generated installer does

- **Elevation** — if the target directory is under Program Files and the
  process is not already elevated, it relaunches itself with `runas`.
- **Registry** — writes install metadata under
  `HKLM\SOFTWARE\<Publisher>\<AppName>` (falling back to `HKCU` if it lacks
  permission), and, if enabled, an uninstall entry under
  `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\<GUID>`. Every
  registry write is attempted with the 64-bit view, then the 32-bit view,
  then a plain `KEY_WRITE`, so it degrades gracefully on older systems that
  don't understand the WOW64 flags.
- **Extraction** — unpacks the embedded ZIP into the chosen folder, updating
  a progress bar as it goes.
- **Shortcuts** — optionally creates a Start Menu shortcut, a Desktop
  shortcut, and a Taskbar pin (the pin is attempted via the Shell
  `InvokeVerb("Pin to taskbar")` COM call and fails silently on systems or
  Windows builds where that verb isn't available).
- **Music** — plays a looping background track via `pygame.mixer` if
  available, otherwise via `winsound` for `.wav` files.
- **Language** — all installer text (wizard pages, buttons, status
  messages, uninstall prompts) is drawn from a small translation table baked
  in at build time, defaulting to English.

## Uninstalling

Run the installed application's own `.exe` with `--uninstall` (this is
exactly what the "Uninstall" entry in Programs and Features points to). It
asks for confirmation, then removes the install directory, its shortcuts,
and its registry entries, and reports success.

## Compatibility notes

- Special folders (Desktop, Start Menu, AppData) are resolved with
  `SHGetKnownFolderPath` on Vista and later, and fall back to the older
  `SHGetFolderPathW` on XP.
- Registry access always tries the WOW64-aware flags first and falls back
  to plain access if the flag itself isn't recognized, which is the failure
  mode seen on very old systems.
- The uninstall routine refuses to delete the install directory if it
  resolves to a protected system path (Windows directory, system drive
  root, Program Files root, etc.) as a safety net against a misconfigured
  install path.

## Project layout

```
installer-tool/
  installer_builder.py   The entire tool: builder GUI + installer template
  README.md
```

Everything lives in one file by design: `installer_builder.py` contains the
builder application, and, as a large embedded string, the full source of the
installer that gets generated, templated, and compiled per build. Each build
writes its generated source and PyInstaller work files to a temporary
directory and leaves only the final `.exe` behind in `output/`.

## Known limitations

- The entire ZIP payload (and any music/images) is embedded as Base64 text
  inside the generated Python source before compilation. This is simple and
  keeps everything in one file, but it means very large payloads will produce
  a correspondingly large generated source file and a slower PyInstaller build.
- Taskbar pinning uses a legacy Shell verb that Windows has restricted for
  most applications since Windows 10 version 1809; where it doesn't work,
  the Start Menu and Desktop shortcuts are unaffected.
- The builder does not sign the generated executable; unsigned installers
  will typically trigger a SmartScreen warning on first run.

## Troubleshooting

- **"PyInstaller exited with an error"** — check the Build & Log tab; the
  full PyInstaller output is streamed there. Common causes are a missing
  `pyinstaller` package or an antivirus quarantining the freshly built `.exe`.
- **Shortcuts are not created** — install `pywin32` before building; shortcut
  creation depends on `win32com.client` being bundled into the installer.
- **No music during install** — install `pygame` before building for MP3
  support; without it, only `.wav` files can play, via `winsound`.
