---
appid: io.mohsen.downloader
title: Downloader
home: https://github.com/mohsenm4
icon: https://raw.githubusercontent.com/mohsenm4/downloader/main/cmd/app/icon.png
layout: app

screenshots:
- url: https://raw.githubusercontent.com/mohsenm4/downloader/main/docs/screenshots/dark-jobs.png
- url: https://raw.githubusercontent.com/mohsenm4/downloader/main/docs/screenshots/light-empty.png

date:      2026-10-26 10:10:09
excerpt:   Save audio or video from a link, and turn speech into text offline with whisper.cpp.
category:  utility
developer: Mohsen Salehi

git: https://github.com/mohsenm4/downloader
package: github.com/mohsenm4/downloader/cmd/app
version: 1.0.0



other: https://github.com/mohsenm4/downloader/releases
---

Downloader is a small macOS app built with Fyne. Paste one or more links and choose Audio (mp3), Video, or Text. Text downloads the audio and turns the speech into a transcript with whisper.cpp, fully offline. You can also drop your own audio or video files on the window to get their text. Jobs run in a queue with live progress, and can be stopped or retried. Output is saved next to each file as .txt and .srt. Supports Auto, Persian and English, with optional English translation. Common download errors are shown in plain words. Light and dark theme.