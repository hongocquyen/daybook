# Daybook

**Small days, kept well.** Daybook is a private journal for your Mac. It keeps your money, your training and your to-dos on one calendar, so opening a day shows everything that happened in it.

![The Daybook calendar with one day open: an overdue item, the day's money, a finished workout and the lists due.](calendar.png)

## Download

**[Download Daybook for Mac (Apple Silicon)](https://github.com/hongocquyen/daybook/releases/latest/download/Daybook-arm64.dmg)**

| Platform | Status |
| --- | --- |
| Mac, Apple Silicon | Available. Needs macOS 13 Ventura or later. |
| Mac, Intel | Upcoming |
| Windows | Upcoming |

Daybook is free and needs no account. Every version is listed on the [releases page](https://github.com/hongocquyen/daybook/releases).

## Open it the first time

1. Open the downloaded `.dmg` and drag Daybook to Applications.
2. Open Daybook. When macOS says it cannot verify the developer, go to System Settings › Privacy & Security and choose **Open Anyway**.
3. Open Daybook again and confirm.

macOS asks once because Daybook is not notarized by Apple. If you prefer Terminal, this does the same thing:

```sh
xattr -dr com.apple.quarantine /Applications/Daybook.app
```

## What is inside

- **Calendar.** Open a day and see only what happened that day. Things that are due come first.
- **Money.** Income, expenses, transfers and savings, with spending by category for a day, a month or a year. Amounts are in VND.
- **Training.** A weekly routine, logged sessions, streaks, rest days and your bests.
- **Lists.** Checklists in checkbox, numbered or bullet style that you tick off and drag to reorder.
- **Quick add.** Type an amount and a few words from anywhere with a global shortcut.

The app is in English and Vietnamese, with a dark and a light theme.

## Yours, on your Mac

- Your data is one file on your Mac, backed up every day.
- Daybook works offline, with no account and no sign-in.
- Nothing leaves your Mac unless you choose to connect an assistant.

## Problems and questions

Found a bug or stuck on the install? [Open an issue](https://github.com/hongocquyen/daybook/issues).

## About this repository

This repository holds Daybook's releases. Screenshots show sample data.

Made by [hongocquyen](https://github.com/hongocquyen). Lettering is Excalifont and Shantell Sans, both under the SIL Open Font License 1.1; the licence text is in [`FONT-LICENSES.txt`](FONT-LICENSES.txt).
