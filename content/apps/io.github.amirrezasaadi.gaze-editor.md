---
appid: io.github.amirrezasaadi.gaze-editor
title: Gaze
home: https://github.com/AmirrezaSaadi
icon: https://github.com/AmirrezaSaadi/gaze-editor/blob/main/Icon.png?raw=true
layout: app

screenshots:
- url: https://github.com/AmirrezaSaadi/gaze-editor/blob/main/screenshots/dark.png?raw=true
- url: https://github.com/AmirrezaSaadi/gaze-editor/blob/main/screenshots/light.png?raw=true

date:      2026-10-19 19:55:55
excerpt:   A tiny, fast, keyboard-first text editor for the desktop, built with Go and Fyne.
category:  utility
developer: Amirreza Saadi

git: https://github.com/AmirrezaSaadi/gaze-editor/
package: github.com/AmirrezaSaadi/gaze-editor/
version: 1.2.1



---

Gaze is a small, keyboard-first text editor for the desktop, built with Go and Fyne. It keeps a
 monospaced editing surface and the day-to-day features you actually reach for, without plugins or
 bloat.

   Features:
   - New, Open, Save and Save As with native dialogs and an unsaved-changes guard
   - Atomic saves that write a synced temp file and rename it over the target, so a crash cannot
 truncate your file
   - Autosave snapshots plus session restore: reopen the last file and caret position after a crash
   - Recent files list, and drag &amp; drop a file onto the window to open it
   - Find &amp; replace with wrap-around, match case, regex and $1 capture groups, plus a persisted
 search history
   - Go to line, or open file:line:col straight from the command line
   - Line operations: indent/outdent, move line up/down, duplicate line
   - Line-ending aware: CRLF/CR files are normalised for editing and restored on save
   - Undo/redo, word wrap, font zoom, optional trim-trailing-whitespace on save
   - Light and Dark themes, with window size, theme and preferences persisted between runs
   - Live status bar showing line:col, words, chars, EOL, indent and zoom

   Gaze runs on Linux, Windows and macOS. Download the latest build or build it yourself for your platform from the
 releases page, then run!