# Changelog

## Unreleased

- The first row of every list is its meta now (it was called header). It is hidden until you press `m`, and `m` hides it again, also from inside it. A list with nothing in it yet shows `i`, where you type the first line.
- Each list's file on disk is `.meta` now. A `.header` from before is not read, so rename those files before you update, or set the visibility of your notes again.

## 0.4.6

- On Windows the plugin needs no Visual C++ Redistributable any more: the C runtime is built into it.
- The description says what notes is, a hierarchy you write in, where it said a tree of lists.
- Dependencies updated.

## 0.4.5

- A note reads as you typed it, whatever it looks like.
- Needs sicompass 0.2.4.
- Intel macs are not built any more.

## 0.4.4

- Installs as an update again. 0.4.3's release was packed by an older release tool that left the cloud sync switch out of its release description, so the Store refused it.

## 0.4.3

- The "enable cloud sync" checkbox shows only once you have Sicompass Cloud. Paying for it turns cloud sync on for your notes, and you can still turn it off here.

## 0.4.2

- The header row reads header, kop, en-tête or Kopfzeile, without a colon.

## 0.4.1

- The first row of every list is called header now (it was list meta). In Dutch it is kop, in French en-tête and in German Kopfzeile.
- Each list's file on disk is `.header` now. A `.listmeta` from before is still read, and replaced on the next save or sync.

## 0.4.0

Cloud backup is cloud sync now. Your notes stay the same on every computer you turn it on for.

- A few seconds after you stop typing, once a minute, and when you choose sync with the cloud now, your changes go to Sicompass Cloud and the changes you made on your other computers come in. On a new computer, turning sync on brings your notes in, so the restore command is gone.
- When the same line was changed on two computers, the latest change is kept, and a note deleted on one computer and edited on another is kept.
- The list meta of every list says whether it changed since the last sync, next to its hash.
- The switch in Settings is worded enable cloud sync, and stays on if you had cloud backup on.
- The hashes are the same as before, so nothing is rewritten.

## 0.3.0

Notes is a program of its own now, instead of a sandboxed WebAssembly component.
Sicompass starts it and talks to it, one per tab, and it runs with your rights, so
its entry in the Store says what it does before you install it, and installing it is
your approval.

- Your notes stay in the same folder. Backup to Sicompass Cloud works as before, and your notes are shown and saved whatever your subscription says.
- One build for each of Linux (x86_64 and arm64, static), macOS (Apple Silicon and
  Intel) and Windows.
- Needs a Sicompass that runs plugin programs. An older Sicompass keeps the 0.2
  version it has.
