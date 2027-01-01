Inkwell 7.58 for the Fire tablet (Android)
==========================================

DOWNLOAD INKWELL
----------------
The newest Inkwell for each device is always at these links. On each repository's Releases page it is the release
marked the latest, named "Inkwell <version> for <device> (<date>)", with its install steps.
- Mac with Apple silicon (M1 and later): https://github.com/DevGroup2313/Inkwell-Mac-Mini/releases/download/inkwell-mac/Inkwell-Mac-AppleSilicon.zip
- Mac with an Intel processor: https://github.com/DevGroup2313/Inkwell-Mac-Mini/releases/download/inkwell-mac/Inkwell-Mac-Intel.zip
  The browser opens the zip; open Inkwell.app, or drag it into Applications first, replacing the old one. The first
  time, macOS may refuse it: System Settings, Privacy & Security, Open Anyway beside Inkwell.
- Windows: https://github.com/DevGroup2313/Inkwell-Windows/releases/download/inkwell-windows/Inkwell-Windows-Setup.exe
  Open it. If SmartScreen says it protected your PC, choose More info, then Run anyway.
- Fire tablet: https://github.com/DevGroup2313/Inkwell-Android-fire/releases/download/inkwell-fire-tablet/Inkwell-Fire-Tablet.apk
  Open it on the tablet and tap Install. GitHub signs it with Android's test key: it installs on a tablet with no
  Inkwell, or over an earlier Inkwell from these releases, and keeps your documents; Android refuses it over an
  Inkwell signed with Inkwell's own key (see THE SIGNING KEY in the Fire tablet's repository).
- iPhone and iPad: not on GitHub yet. Inkwell for iPhone and iPad is made from its kit on a Mac with Xcode, and no
  repository builds it on GitHub.

WHAT IS HERE
------------
- Releases: the ready-made 7.58 APK, built by GitHub from this kit: the release tagged inkwell-fire-tablet, named
  "Inkwell <version> for Fire tablet (<date>)" and marked the latest, always holds the newest
  (Inkwell-Fire-Tablet.apk), and each build keeps its own release too. Download it and
  follow "READ ME FIRST - FIRE TABLET.txt". See THE SIGNING KEY below for when it installs over the
  Inkwell already on the tablet.
- builds/: the ready-made 7.52 APK, made in October and signed with Inkwell's own key, so it installs
  over the Inkwell already on the tablet and keeps your documents. No later APK was made here.
- The build kit: the same files GitHub Actions builds from
  (.github/workflows/build-apk.yml). A push to main builds again
  and publishes the result as a release of this repository.
- WORKFLOW build-apk.yml (copy).txt: the workflow as a plain text file.
- INKWELL_HANDOFF_v7p*.txt: the notes from each version, newest last.
- LICENCE.txt: all rights reserved; no licence is granted.

Look for "v7.58" beside the date at the top of Inkwell to know this
version is running.

New in 7.58: Inkwell's icon is a little bigger on the Mac's dock and desktop, the Windows desktop and the Fire tablet's home screen, so it stands as large as the family's other apps; its seal and its colours are as they were.

New in 7.57: Tabula no longer flashes a pale band at the foot of the page while you type, by Day or by Night; its sheets follow a
change of theme at once, and the line above the page is easier to read by Day. The Guide's "This copy" says again that
the text is the author's (from 7.54 to 7.56 it said the text had been changed, because those pages were changed after
their fingerprint was written).

New in 7.56: Inkwell's own Author Studio, at the head of its Studio menu. The page (any part of the top bar or the desk:
rewrite, copy, cut, paste, delete, move, add your own words after it, or change its look in ink, gold, wax red or soft ink),
Changes (Take back, Undo) and Versions, with Day and Night looks of its own. Its changes are kept on the tablet as data; your
documents, words, outline, suggestions and fields are never changed. 7.55 brought the door of the third design. The page is
the very one of Inkwell 7.56 for the Mac and for Windows (7.54 and 7.55 otherwise changed only the computers' programs).

New in 7.53: the sticky notes gain four papers, Clavis's Hydrangea, Orchid, Lilac grey and Wisteria,
each with its own deep night; Gilt's night is now Clavis's champagne taupe. The other papers are
unchanged. Also the corrector's Stage G8 (commas and tense). See INKWELL_HANDOFF_v7p53.txt.

THE SIGNING KEY
---------------
This repository is PUBLIC, so the signing key is not in it (signing/ is
left out and ignored). The build on GitHub takes the key from two
repository secrets instead (Settings, Secrets and variables, Actions,
New repository secret):
- INKWELL_KEYSTORE_B64: the keystore file as one line of base64. On a
  Mac, in the folder holding signing/:  base64 -i signing/inkwell.jks | tr -d '\n' | pbcopy
- INKWELL_SIGNING_PROPERTIES: the three lines of signing/signing.properties
  (storePassword=..., keyPassword=..., keyAlias=...).
With the secrets set, every APK GitHub builds installs over the one on
the tablet and keeps the documents. Without them, the APK is signed with
the Android test key and named -TESTKEY: it installs on a tablet with no
Inkwell, but not over an Inkwell signed with the real key. The APK in
builds/ is signed with the real key.
