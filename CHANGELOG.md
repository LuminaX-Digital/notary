# Changelog

## 1.1.2

- Fixed Command-W and the Close Window menu item: they now close the window (Notary keeps running, and the Dock icon opens the window again). Command-M, Zoom and Command-H use the same fix, so they work from the keyboard as well as from the menu.

## 1.1.1

- Fixed the first-run setup: text and buttons no longer overlap. The buttons now sit in a fixed bar at the bottom, and each step starts at the same height, so nothing jumps between steps.

## 1.1.0

- A real Mac menu bar: Notary, File, Edit, View, Window and Help menus with keyboard shortcuts. Command-comma opens Settings, Command-Q quits (a running recording is saved first), Command-R starts or stops recording, Command-O imports audio, Command-F finds in a transcript, Command-1 and Command-2 switch views, Command-W and Command-M close and minimise the window.
- Closing the window keeps Notary running with its menu bar item; clicking the Dock icon opens the window again.
- A cleaner sidebar: drawn icons of one size with a label under each.
- A new first-run setup: a welcome, the speech model, and then one screen each for Screen Recording, Microphone, Accessibility and Calendar, with a button to allow each and a link to System Settings. Every permission can be skipped.

## 1.0.0

- Playback: play a meeting's audio from the start or from any line by clicking its time.
- Pause and resume a recording; nothing is kept while paused.
- Import an audio or video file and Notary transcribes it into a new meeting.
- Find a word in a transcript.
- Regenerate a summary with your own instruction, for example what to focus on.
- A menu bar item to open Notary and start or stop recording from anywhere.
- MCP server for AI apps such as Claude or Cursor. Read only, off by default, turned on in Settings. Add the command shown there to your AI app.
- First-run setup shows the permissions Notary uses before you start.

## 0.3.0

- Speaker names: while you record a Zoom, Teams or Google Meet call, Notary reads who is speaking from the call window (needs the Accessibility permission) and puts the name on each line. The meeting shows who was in the call. Windows can change between app versions; if no name is found a line stays "Call audio".
- Notary notices when a call app starts using your microphone and offers to record it. When a call you started from that offer ends and it has been quiet, the recording stops; a recording you started by hand only asks.
- Audio is kept next to each transcript as small AAC files (your side and the call side). You can switch it off in Settings.
- Settings: your name, spoken language, summary language, custom words, recording options and the permissions Notary uses.
- Calendar: your next meetings are listed, and a recording takes the title and attendees of the meeting it belongs to (needs the Calendar permission).
- Trash: deleted meetings stay for 30 days and can be restored. Back up everything to a ZIP from Settings.

## 0.2.0

- Text fields now have a cursor: arrow keys, Option for words, Command for line start and end, Shift to select, Command-A, C, X and V.
- Ask finds passages by meaning as well as by words, in English and German, so a question about permissions also finds a talk about "Berechtigungen". It uses a small optional model (131 MB) that you download from the setup screen. Without it, Ask works as before.
- A "Check for updates" button in the setup screen. Notary contacts github.com only when you press it.
- Search results show the matching line, cut around the search word so it fits the list.

## 0.1.0

First public build: live English and German transcript from your Mac's audio and your microphone, meetings saved on your Mac, summaries with next steps, search, and questions across meetings.
