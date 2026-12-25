# Milo

**Small days, kept well.** Milo, short for My Intelligent Life Organiser, is a private planner and journal for your Mac or Windows PC. Plan the day, write it down, and keep your money, training and lists beside it.

![Today in Milo: the day's tasks and workouts by time, the top 3, the journal, and cards for training, water and money.](today.png)

Milo was called Daybook up to version 0.9.0. Install Milo and your data is there. On a Mac, delete the old Daybook app afterwards.

## Download

| Platform | Download | Needs |
| --- | --- | --- |
| Mac, Apple Silicon | **[Milo-arm64.dmg](https://github.com/hongocquyen/daybook/releases/latest/download/Milo-arm64.dmg)** | macOS 13 Ventura or later |
| Mac, Intel | **[Milo-x64.dmg](https://github.com/hongocquyen/daybook/releases/latest/download/Milo-x64.dmg)** | macOS 13 Ventura or later |
| Windows | **[Milo-Setup-x64.exe](https://github.com/hongocquyen/daybook/releases/latest/download/Milo-Setup-x64.exe)** | Windows 10 or later, 64-bit |

Milo is free and needs no account. Every version is listed on the [releases page](https://github.com/hongocquyen/daybook/releases).

Not sure which Mac you have? Open the Apple menu and choose About This Mac: a chip named Apple M1 or later is Apple Silicon.

## Open it the first time

### On a Mac

1. Open the downloaded `.dmg` and drag Milo to Applications.
2. Open Milo. When macOS says it cannot verify the developer, go to System Settings › Privacy & Security and choose **Open Anyway**.
3. Open Milo again and confirm.

macOS asks once because Milo is not notarized by Apple. If you prefer Terminal, this does the same thing:

```sh
xattr -dr com.apple.quarantine /Applications/Milo.app
```

### On Windows

1. Open the downloaded `Milo-Setup-x64.exe`.
2. When Windows says it protected your PC, choose **More info**, then **Run anyway**.
3. Let the installer finish, then open Milo from the Start menu.

Windows asks once because the installer is not code-signed. It installs for your user only and needs no administrator rights.

## What is inside

- **My day.** Tasks, workouts and reminders in the order they happen, with your top 3 beside them.
- **Journal.** A page a day that saves itself, with a mood and what the day held.
- **Money.** Income, expenses, transfers and savings, with spending by category for a day, a month or a year. Amounts are in VND.
- **Training.** A weekly routine, logged sessions, streaks, rest days, your bests, and a 3D body that shows what you trained this week.
- **Lists.** Checklists in checkbox, numbered or bullet style that you tick off and drag to reorder.
- **Quick add.** Type an amount and a few words from anywhere with a global shortcut.
- **Talk to Milo.** Hold Space on any page and speak English: Milo enters it for you, or answers. Optional; it needs your own Anthropic API key and a speech model you download once (302 MB).

The app is in English and Vietnamese, with a dark and a light theme.

## Yours, on your computer

- Your data is one file on your computer, backed up every day.
- Milo works offline, with no account and no sign-in.
- Nothing leaves your computer unless you choose to connect an assistant. What Claude reads to answer you is then sent to Anthropic.

## Problems and questions

Found a bug or stuck on the install? [Open an issue](https://github.com/hongocquyen/daybook/issues).

## About this repository

This repository holds Milo's releases. Screenshots show sample data.

Made by [hongocquyen](https://github.com/hongocquyen). Lettering is Excalifont and Shantell Sans, both under the SIL Open Font License 1.1; the licence text is in [`FONT-LICENSES.txt`](FONT-LICENSES.txt).
