# Manna Bible content

Files the Manna Bible app downloads when a person asks for them, over HTTPS from this site:

- `covers/v1/`: card cover pictures and the card photo designs' photos.
- `stories/v1/`: the Bible book (story) pictures, as WebP.
- `bible/<build>/`: the Bible translations other than the Tamil O.V. and the KJV (which are inside the app): IRV, TCV, BSB and WEB, each a gzip of a small SQLite file holding that translation's text.

The app checks each file against a size and checksum built into it. A published version never changes: a redrawn picture goes out under a new version, and a rebuilt Bible goes out under a new build folder.

**The pictures** are for the app. They are not for other use.

**The Bible texts** keep their own licences. The wording is unchanged; each file is the text arranged in a database for the app.

- IRV, Tamil Indian Revised Version: © 2017, 2019 Bridge Connectivity Solutions, CC BY-SA 4.0.
- TCV, Tamil Contemporary Version: © 2005, 2020, 2022 Biblica, Inc., CC BY-SA 4.0. Its wording must not be changed.
- BSB, Berean Standard Bible: dedicated to the public domain, 30 April 2023.
- WEB, World English Bible: public domain.

The full credits are in the app under Credits and licences.
