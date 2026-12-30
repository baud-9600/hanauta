<img src="screenshots/icon-512.png" width="96" alt="">

# Hum

Hum or sing a tune into the phone and it is written down as notes you can fix and send to a computer. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![A take on the piano roll](screenshots/1-piano-roll.png) | ![Record](screenshots/2-record.png) | ![Send](screenshots/3-send.png) | ![Settings](screenshots/4-settings.png) |

## Features

- **Record:** press, hum or sing, press stop, for up to ten minutes.
- **Click:** an optional count-in and beat, so notes land where you sang them.
- **Sound files:** turn a recording already on the phone, such as a voice memo, into notes.
- **Piano roll:** move, lengthen, split, join or delete notes, with undo.
- **Key and grid:** set them, and the notes are placed again from your voice.
- **Play:** hear the notes, with the recording underneath if you like.
- **Send:** a MIDI file, sheet music as MusicXML, or the recording as WAV.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- It reads one line of melody. Chords are not read.

## Install

Download [hanauta.apk](https://github.com/wanderwildwood/hanauta/releases/latest/download/hanauta.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

The app has no internet permission. A recording or file leaves the phone only when you send it or save it somewhere yourself. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

Pitch detection is from [Tuner](https://codeberg.org/thetwom/Tuner) by Michael Moessner (GPL-3.0-or-later), by way of [its Kompakt version](https://github.com/wanderwildwood/onsa). Interface with Mudita's [MMD](https://github.com/mudita/MMD), icons from Material Symbols (Apache 2.0).

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
