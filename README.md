# BosetHub

**Bring back the preset buttons on your SoundTouch speakers.**

The SoundTouch cloud service shut down on 6 May 2026. Since then, the preset
buttons on SoundTouch speakers can't play radio. BosetHub takes over that job
from your own home network, so the buttons work again, and gives you an
iPhone, iPad and web app to set the six presets, control playback and group
speakers.

## What you need

1. **The BosetHub app** for iPhone and iPad, from the
   [App Store](https://apps.apple.com/us/app/bosethub/id6842801973). On your Home
   Screen, the app and the server's web page still show the name BoseHub.
   (A web version is also included with the server.)
2. **The BosetHub server**, a free, small program that runs on a device in your
   home that is always on: a NAS (Synology, QNAP, WD My Cloud, Unraid,
   TrueNAS…), a Raspberry Pi, or a Windows PC or Mac that stays on.
3. SoundTouch speakers on the same home network.

**The app needs the server.** The speakers ask the server what to play every
time you press a preset button, so it has to be running all the time.

## Get started

1. **[Download the server](https://github.com/gaplolly/BoseHub-Support/releases/latest)**
   (under **Assets**).
2. **[Install the server](docs/server-setup.md)**: step-by-step instructions
   for Raspberry Pi, Synology, QNAP, Unraid, TrueNAS, other NAS with Docker,
   WD My Cloud, Windows, Mac and Linux.
3. **[Set up the app](docs/user-guide.md)**: connect your speakers once, then
   set your presets.

## What plays

| | |
|---|---|
| ✅ TuneIn radio | ✅ Internet radio streams |
| ✅ Saints Channel | ✅ Bluetooth and AUX |
| ⚠️ Pandora (sign in once per speaker) | ⚠️ iHeartRadio (sign in once per speaker) |
| ❌ Amazon Music (blocked by Amazon) | Apple Music and Spotify via Bluetooth |

Multi-room: play the same music on several speakers in sync, with per-speaker
and whole-group volume.

## Manuals

- [Installing the BosetHub server](docs/server-setup.md)
- [BosetHub User Guide](docs/user-guide.md)

## Help

Check the troubleshooting sections in the
[server guide](docs/server-setup.md#troubleshooting) and the
[user guide](docs/user-guide.md#questions-and-problems). Still stuck?
[Open an issue](https://github.com/gaplolly/BoseHub-Support/issues) with your
speaker model, the device running the server, what you tried and what
happened.

## Privacy

The BosetHub server runs on your own network and stores your presets and
music-service sign-ins only on that device. It contacts radio services
(such as TuneIn and the radio-browser.info directory) only to find and play
stations. Nothing is sent to the developer.

---

BosetHub is an independent product by Senine Studio. It is not made, endorsed
or supported by Bose Corporation. Bose and SoundTouch are trademarks of Bose
Corporation.
