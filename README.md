[README.md](https://github.com/user-attachments/files/36903993/README.md)# SHIT — Steam Helper Input Translator

Windows x64 fork of [SISR](https://github.com/Alia5/SISR), based on revision
`cc0a7fef472bae7826548fb7aacd62fbc337fc17`.

Version 0.2.0 is a compiled, **untested** foreground-routing build. No application, controller,
game, driver installer, or automated test suite was run during development.
Compilation does not establish runtime compatibility or correct haptic feel.

## Install and use

1. Extract the complete `SHIT-Windows-x64.zip` archive.
2. Double-click `Install-SHIT.cmd`. It copies the package to `%LOCALAPPDATA%\SHIT`,
   runs the included USBIP-Win2 driver installer with Windows elevation, and
   creates Desktop and Start Menu shortcuts. It does not launch SHIT or games.
3. Restart Steam. Restart Windows if the driver installer requests it.
4. Connect the Steam Controller, keep Steam running, and launch SHIT.
5. Follow the first-run Steam setup. The **SHIT Marker** shortcut holds your
   Steam Input layout. Configure trackpads, gyro, buttons, and trackpad feedback there.
6. Launch your game from Epic, Ubisoft, EA, or its normal launcher.

Keep all files together. `SHIT.exe` alone is not the complete package.
Windows WebView2 Runtime is required for the inherited controller settings
window; it is normally present on Windows 11. Steam is installed separately.

Included: SHIT.exe, SDL3.dll (with the Triton driver), VIIPER v0.9.0,
the original USBIP-Win2 v0.9.8.1 installer, setup scripts, component checksums,
and license notices. Installation uses the included device components.
There is no need to install VIIPER as a separate autostart service.
Stop a separately running SISR instance before using SHIT to avoid input conflicts.

## Automatic desktop, Steam, and game switching

Leave SHIT in **Automatic desktop / Steam / game switching**. It observes the
foreground app, rather than treating any running Steam game as the active game.

- Windows desktop, browsers, and known store launcher windows use Steam's Desktop
  Layout. The controller's right trackpad can move the pointer, so a physical
  mouse is not needed for ordinary desktop/store navigation.
- Steam and Big Picture use Steam controls. Steam game folders use the game's
  own Steam Input handling when `yieldSteamGames` is enabled.
- Recognized non-Steam game folders enable SHIT translation automatically. It
  discovers Epic manifests, Ubisoft/EA registry installation paths, and common
  game directories. Other fullscreen apps can activate the game fallback.
- Returning to the desktop, a launcher, or Steam releases translation again.
  A game left running in the background does not keep SHIT in that game's mode.
- SHIT's own settings window keeps its worker alive while you configure it.

Steam remains required. If it is installed but not running, SHIT attempts to
start it quietly. This does not sign you in or bypass Steam's first-run prompts.
New installations still need SHIT's one-time Steam setup. The installer and SHIT
were not launched during development.

The tray includes **Open Steam Big Picture** and **Configure desktop controller
layout**. Desktop bindings remain yours: choose a Desktop Layout with pointer,
left/right click, scrolling, and Show Keyboard if those actions are missing from
your configuration. Steam's controller configurator supports assigning these
commands. Windows sign-in and secure UAC screens are outside this app's normal
controller-navigation scope.

Routing polls every 200 ms and waits for a stable focus change (350 ms by
 default). Worker startup and shutdown add transition time; instantaneous
handoff is not guaranteed. The forced layout is released before CEF cleanup
so that desktop controls can return sooner.

A recognized install directory or fullscreen window is a detection heuristic,
not proof that a game needs translation. Fullscreen browsers/media players,
known launchers, and several common desktop apps are excluded. Unrecognized
windowed games may need one rule. If detection gets a particular game wrong,
right-click the tray and choose **Edit automatic routing rules**. The file is
`%APPDATA%\SHIT\routing.json` and reloads automatically. Example:

```json
{
  "mode": "auto",
  "yieldSteamGames": true,
  "nativeProcesses": ["C:\\Games\\AlreadyWorks\\Game.exe"],
  "translateProcesses": ["C:\\Games\\NeedsHelp\\Game.exe"],
  "gameDirectories": ["D:\\My Games"],
  "autoDetectFullscreen": true,
  "startSteam": true,
  "focusSwitchDelayMs": 350,
  "resumeDelayMs": 2500
}
```

Existing version 0.1 configuration files automatically receive the new defaults
when loaded. `resumeDelayMs` is retained for config compatibility; foreground
switch timing uses `focusSwitchDelayMs` now. Set `autoDetectFullscreen` to false
to use only recognized game directories and explicit rules.

Rules match the foreground process or its parent processes. Native rules win;
translation rules can opt a troublesome Steam game into SHIT. Use an actual
game executable rather than a shared launcher. A full path matches exactly,
ignoring case; a bare filename matches wherever it runs.

**Always translate** and **Use Steam / desktop controls** are temporary overrides.
The latter replaces the old, ambiguous **Native input only** label: it releases
SHIT's translation and does not disable Steam. Choose the automatic menu entry
to resume foreground switching. `mode` in the file persists a preferred mode
across launches. Invalid JSON or failed detection leaves translation inactive.

**Show controller settings** can now open settings from desktop mode too.
**Quit SHIT** exits the worker and supervisor. No new controller tests were run;
focus detection and transitions remain unverified on your hardware.
## Feedback implementation

Trackpad clicks, friction, and layout feedback stay under Steam Input's control.
Game rumble is handled separately:

- Two Xbox motor amplitudes are scaled from 8-bit to 16-bit.
- The Steam virtual controller is tried first, with physical SDL fallback when
  that route rejects feedback. The two routes are not driven simultaneously.
- DualShock 4 output-valid flags are honored: light-only updates do not reset
  rumble. Standard two-channel DualSense rumble is also forwarded.
- Effects have a finite 1.5-second duration and refresh every 500 ms while their
  feedback stream is alive. Stops, disconnects, handoffs, and shutdown clear them.
- Stale device streams cannot drive a replacement pairing. Rejected feedback is logged.

Launch with `SHIT.exe --haptics.target=physical` or `--haptics.target=steam` to
select a route explicitly. The default is `--haptics.target=auto`.
`--haptics.gain=0.5` scales game rumble; gain is clamped to 0–2. Trackpad intensity
is controlled separately in the Steam layout. Add arguments to the Desktop
shortcut to retain them for future launches.

This build does not implement DualSense audio haptics, adaptive triggers, or
Switch HD rumble waveform conversion. Start with the default Xbox360 output for
game rumble. It cannot add native Steam Input actions to games or fix games that
reject simultaneous mouse/controller input. Actual controller feedback remains
unverified, as requested.

## Logs

- Supervisor: `%APPDATA%\SHIT\data\SHIT.log`
- Worker: `%APPDATA%\SHIT\data\translator.log`
- Bundled VIIPER: `viiper.log` in the install directory.

Steam CEF remote debugging is an inherited SISR requirement. Setup enables its
marker file when possible; restart Steam afterward. Nothing has been installed
or changed in Steam or the system drivers on the development machine.

## Build from source

The source package includes this fork, vendored Go dependencies, pinned native
component source archives, JavaScript lockfiles, and build scripts. The original
Go import namespace remains `github.com/Alia5/SISR` for compatibility.

In PowerShell, from the extracted SHIT source directory:

```powershell
.\scripts\Get-BuildTools.ps1
.\scripts\Build-SHIT.ps1
```

The first script downloads portable Go 1.27.5, Node 24.23.0, LLVM-MinGW, and
CMake into a sibling `.build-tools` directory. It does not install them globally.
The second compiles SDL, builds frontends, compiles SHIT, stages components, and
writes Windows/source ZIPs to a sibling `release` directory. It never invokes
product tests or launches SHIT. CMake/compiler build configuration probes still
occur as part of compilation. Internet access is needed for tools and npm dependencies.

## License and provenance

GPL-3.0. SISR's full license and original README are preserved as `LICENSE.txt`
and `README.upstream.md`. See `THIRD-PARTY-NOTICES.txt` and the binary package's
`THIRD-PARTY-LICENSES.txt`. Native component source archives are in `vendor-sources`.
This is independent of Valve and SISR's upstream maintainer.
Distribute `SHIT-Source.zip` alongside the Windows archive.

# steam-helper-input-translator
