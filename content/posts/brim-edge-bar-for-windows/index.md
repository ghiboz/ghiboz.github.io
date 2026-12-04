---
title: "Brim: a slim bar at the edge of your Windows screen"
date: 2026-12-04T09:00:00+01:00
draft: false
summary: "Calendar, clipboard history, daily journal, a meeting recorder with local transcripts and summaries, and more, all one mouse movement away. Brim is a free Windows utility, now in preview."
categories: ["code"]
tags: ["brim", "windows", "tools", "dotnet"]
comments: true
# Cover image: replace cover.jpg (same folder) with a screenshot of Brim or a photo, then fix alt and caption.
# A screenshot works well: it is also the image of the card when the post is shared on X.
cover:
  image: "cover.jpg"
  alt: "The Brim bar at the edge of a Windows screen, with the calendar panel open"
  caption: "Brim, the slim bar at the edge of the screen"
  relative: true
---

I have built a small program for Windows, and I would like you to try it. It is called **[Brim](https://brim.ghiboz.com/)**, it is free, and it is still a preview.

## The idea

Brim is a slim bar that appears when you move the mouse to the edge of the screen. It puts the small tools you reach for all day within reach, without opening windows that cover the ones you are working in. Each tool opens in a panel next to the bar, and you choose which tools appear and in what order.

The problem it addresses is the constant switching between apps and windows just to check the calendar, find something you copied, jot down a note or record a call.

## What is in the bar

| Tool | What it does |
|---|---|
| **Calendar** | Google, iCloud, iCal feeds and Todoist in one timeline, with the next event, a join button, tasks, travel time and when to leave |
| **Weather** | Forecast for a chosen city or your current location, 24 hours or 7 days, with the temperature on the bar |
| **Clipboard** | History of copied text and images, with favorites and search; one click pastes into the app you were using |
| **Journal** | One Markdown page per day, with images and files, search across pages |
| **Recorder** | Records the microphone and the system audio together, including apps like Discord, with one shortcut to start and stop |
| **Transcripts and summaries** | Turns recordings into text with speaker attribution, and produces a summary with decisions and action items |
| **Countdown** | Labeled timers that show next to the bar, sound when they end and ring again if you miss them |
| **Audio devices** | Switch input and output in one click, and save combinations such as "headset for calls" |
| **File tray** | A temporary place to drop files while moving them between windows |
| **Now playing** | Shows what is playing in any app, with pause and skip |

## Meetings and calls, without sending anything away

The part I care about most is the recorder. One shortcut starts a recording of your microphone and of the sound coming from the PC, which includes people talking to you on Discord or in a meeting. Afterwards Brim can turn it into a transcript with speaker names and a summary with decisions and action items.

All of it runs **on your computer**, using local models. The first time you use it, Brim downloads them: Whisper large-v3-turbo (550 MB, or a smaller one of 190 MB) for the text, a small model (35 MB) to tell the speakers apart, and a language model for the summary (6.2 GB, or a lighter one of 2.8 GB). A graphics card makes it faster; without one it runs on the CPU, more slowly.

## What stays on your PC

According to the [privacy page](https://brim.ghiboz.com/privacy/), settings, clipboard, journal, recordings, transcripts and summaries live in a folder of your Windows user profile, which you can copy, back up or delete. There is no server, no account and no statistics. Some features need the internet, and only when you use them:

```mermaid
flowchart LR
    subgraph PC["On your PC, always"]
        A[Recorder] --> B[Transcript<br/>with speakers] --> C[Summary]
        D[Clipboard history]
        E[Journal]
    end
    subgraph NET["Online, only if you use the feature"]
        F[Calendars and tasks<br/>Google, iCloud, Todoist]
        G[Travel time<br/>TomTom]
        H[Weather<br/>Open-Meteo]
        I[Models, once<br/>Hugging Face, GitHub]
    end
```

## Getting it

- **Requirements:** Windows 10 (version 2004 or later) or Windows 11, 64-bit.
- **Install:** there is nothing to install. Download the single `Brim.exe` from the [download page](https://brim.ghiboz.com/download/) (it comes from the GitHub releases), put it anywhere, for example in `Documents\Brim`, and open it. .NET is already inside.
- **Using it:** move the mouse to the right edge of the screen and hold it there. From the tray icon you can make it start with Windows, connect your calendars or move the bar to the left edge.
- **Guide:** step by step instructions are in the [guide](https://github.com/ghiboz/BrimApp/wiki).
- **Italian:** the site also exists [in Italian](https://brim.ghiboz.com/it/).

It is free, with no ads, accounts or tracking, and you can leave a donation on the site if you like it.

## It is a preview

Brim is labeled as a preview, and it changes often. Expect rough edges, and please tell me about them.

I've decided to use GitHub for bug tracking, the wiki, and release announcements; at the moment, the code isn't public yet.

This is normal for new programs from independent developers: Brim doesn't (yet) have a paid signing certificate, and Windows displays a warning for any executable it isn't familiar with. To launch it: More info → Run anyway. It only asks this the first time.

Download it only from the official releases page on [GitHub](https://github.com/ghiboz/BrimApp/releases) or from [brim.ghiboz.com](https://brim.ghiboz.com). If you want an extra layer of verification, the Brim.exe file in the release has its SHA-256 hash provided by GitHub, and you can run it through VirusTotal.

Updates are automatic unless you turn off the option.

I look forward to your feedback on new features or any issues you've encountered

## Links

- [Brim home page](https://brim.ghiboz.com/)
- [Download](https://brim.ghiboz.com/download/) (GitHub releases)
- [Guide](https://github.com/ghiboz/BrimApp/wiki)
- [Privacy](https://brim.ghiboz.com/privacy/)
- [Issues](https://github.com/ghiboz/BrimApp/issues)
