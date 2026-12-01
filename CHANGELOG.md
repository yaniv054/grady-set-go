# Changelog

## 0.1.1 (2026-12-01)

- Program: the date bar and the settings column on the right stay in view while the playlist scrolls, and the playlist is as tall as that column, so there is no empty gap under the shorter one. On narrow windows the columns still stack.
- Dashboard: the preview starts by itself, without sound. A speaker button turns the sound on or off, and the choice is remembered in the browser. If the browser does not allow it to start, the play button is there as before.
- Generate: "Only 16:9 clips" is now "Shape": 16:9 only, Skip vertical (leaves out clips taller than wide) or Any. Requests with the old option still work (on = 16:9 only, off = Any). Saved blocks and templates are not affected.
- Library: each table cell is one line, with the full text in a tooltip. Column widths can be dragged and are remembered in the browser; double-click a column line to reset them. The page no longer scrolls sideways at 1366 pixels.
- Live input: "Send to live input" always asks the same question, and while the input is being sent the button is "Stop live input". A listener that is switched off is enabled only with its own button.
- Live input, fixed: the panel could not list cameras and microphones ("panel error"), so capture devices did not work in 0.1.0.
- Needs attention: filter buttons with counts in Problem files (All, Serious, Warning and each type of problem in the list), and a "Next air date" column (saved playlists from today to 6 days ahead). The soonest date is first, then serious problems before warnings.
- The install files have new names, so the uninstaller can't be started by mistake: `1 - INSTALL.cmd`, `2 - UPDATE.cmd` and `maintenance\UNINSTALL.cmd`. An update from 0.1.0 moves the old three files into the backup folder.
- README: minimum and recommended CPU and RAM for 1080p25 playout with transcoding, based on a measurement.
- New texts in all languages (machine-translated).

## 0.1.0 (2026-11-11)


First public preparation of Grady Set Go - Playout App.

- Interface in English, Spanish, Arabic, Hebrew, Chinese, Russian and Japanese (right-to-left layout, local date formats). More languages can be added without changing the program.
- First-run setup screen: checks Node.js, ffplayout, FFmpeg/ffprobe, the media folder and write access, and explains what to install.
- Settings for the application name, the sidebar and sign-in logos, and the accent colour.
- Send feedback button (opens an e-mail with the system information you choose to include).
- One-click installer (00 START HERE.cmd + tools/install.js).
- The installer stops when this PC already has an install (running panel or autostart task in another folder) and points to the update. One-click update: `01 UPDATE.cmd` finds the install, asks to confirm, then runs the update tool.
- Uninstall: `99 UNINSTALL.cmd` stops what runs from the folder, can remove the autostart tasks, and can move the whole install to the Recycle Bin (asks first).
- The installer and the setup screen start the panel and ffplayout straight from Node and write their output to `logs\` (a PowerShell step that failed silently left no log at all).
- Setup screen: Browse button next to the media folder lists the folders of this PC (drives first on Windows) so the path need not be pasted.
- ffplayout 2.6 needs the FFmpeg program libraries (avcodec-63.dll ...) next to it; the winget FFmpeg is a static build without them, so ffplayout.exe exited silently. The installer downloads the BtbN shared build (about 86 MB) and copies its DLLs into app\bin; the setup screen shows a Download button when they are missing.
- Installer: the whole ffplayout package (bin and assets) goes into app, downloads show progress, the system tar is used to unzip (Git for Windows ships a tar that cannot read zip), and the installer waits for ffplayout to answer and prints its logs and exit code when it does not.
- Setup screen: the media folder button opens the Windows folder window ("Select Folder"; the in-page folder list is the fallback), the speech-to-text download runs in the panel with a progress bar and resumes after an interruption, "Check again" moves slowly down the list, automatic re-checking stops when nothing is missing, and the admin-account form shows a password mismatch while typing. The installer window closes by itself when the required items are green. The uninstaller asks again after a wrong choice.
- Update tool with backup and restore (tools/update.js).
- Panel split into modules; configuration through `config.json`.
- Song credits from MusicBrainz; as-run export as English CSV and JSON.
- Update notice: administrators see a badge in the menu when a newer GitHub release exists (checked at start and daily; `update_check: "off"` disables it; nothing about the installation is sent).
- Settings: changing the date order no longer resets unsaved fields (language, on-boot); the colour picker no longer reopens when clicking outside it.
- Feedback: with `feedback_endpoint` set, the panel sends the message itself (relay script in `tools/feedback-relay/feedback.php`); otherwise e-mail app or copy.
- Library: the scan button reads "First scan" while the library is empty.
- Appearance: logo size and colour guidelines, previews on both the dark and the light theme, and a warning when a chosen logo is too small or nearly black/white.
