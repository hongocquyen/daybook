# Daybook

**Small days, kept well.** Daybook is a private journal for your Mac or Windows PC. It keeps your money, your training and your to-dos on one calendar, so opening a day shows everything that happened in it.

![The Daybook calendar with one day open: an overdue item, the day's money, a finished workout and the lists due.](calendar.png)

## Download

| Platform | Download | Needs |
| --- | --- | --- |
| Mac, Apple Silicon | **[Daybook-arm64.dmg](https://github.com/hongocquyen/daybook/releases/latest/download/Daybook-arm64.dmg)** | macOS 13 Ventura or later |
| Mac, Intel | **[Daybook-x64.dmg](https://github.com/hongocquyen/daybook/releases/latest/download/Daybook-x64.dmg)** | macOS 13 Ventura or later |
| Windows | **[Daybook-Setup-x64.exe](https://github.com/hongocquyen/daybook/releases/latest/download/Daybook-Setup-x64.exe)** | Windows 10 or later, 64-bit |

Daybook is free and needs no account. Every version is listed on the [releases page](https://github.com/hongocquyen/daybook/releases).

Not sure which Mac you have? Open the Apple menu and choose About This Mac: a chip named Apple M1 or later is Apple Silicon.

## Open it the first time

### On a Mac

1. Open the downloaded `.dmg` and drag Daybook to Applications.
2. Open Daybook. When macOS says it cannot verify the developer, go to System Settings › Privacy & Security and choose **Open Anyway**.
3. Open Daybook again and confirm.

macOS asks once because Daybook is not notarized by Apple. If you prefer Terminal, this does the same thing:

```sh
xattr -dr com.apple.quarantine /Applications/Daybook.app
```

### On Windows

1. Open the downloaded `Daybook-Setup-x64.exe`.
2. When Windows says it protected your PC, choose **More info**, then **Run anyway**.
3. Let the installer finish, then open Daybook from the Start menu.

Windows asks once because the installer is not code-signed. It installs for your user only and needs no administrator rights.

## What is inside

- **Calendar.** Open a day and see only what happened that day. Things that are due come first.
- **Money.** Income, expenses, transfers and savings, with spending by category for a day, a month or a year. Amounts are in VND.
- **Training.** A weekly routine, logged sessions, streaks, rest days and your bests.
- **Lists.** Checklists in checkbox, numbered or bullet style that you tick off and drag to reorder.
- **Quick add.** Type an amount and a few words from anywhere with a global shortcut.

The app is in English and Vietnamese, with a dark and a light theme.

## Yours, on your computer

- Your data is one file on your computer, backed up every day.
- Daybook works offline, with no account and no sign-in.
- Nothing leaves your computer unless you choose to connect an assistant.

## Problems and questions

Found a bug or stuck on the install? [Open an issue](https://github.com/hongocquyen/daybook/issues).

## About this repository

This repository holds Daybook's releases. Screenshots show sample data.

Made by [hongocquyen](https://github.com/hongocquyen). Lettering is Excalifont and Shantell Sans, both under the SIL Open Font License 1.1; the licence text is in [`FONT-LICENSES.txt`](FONT-LICENSES.txt).
