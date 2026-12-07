# BosetHub User Guide

BosetHub brings back the preset buttons on SoundTouch speakers and lets you
control them from your iPhone, iPad or web browser.

Before you start, the **BosetHub server** must be installed on a device in your
home. See [Installing the BosetHub server](server-setup.md).

- [First launch](#first-launch)
- [Connect your speakers (once)](#connect-your-speakers-once)
- [The Speaker screen](#the-speaker-screen)
- [Setting presets](#setting-presets)
- [Group: play on several speakers](#group-play-on-several-speakers)
- [Settings](#settings)
- [Music services](#music-services)
- [Using a web browser instead of the app](#using-a-web-browser-instead-of-the-app)
- [Questions and problems](#questions-and-problems)

---

## First launch

1. Make sure your iPhone or iPad is on your **home Wi-Fi**.
2. Open BosetHub. Enter the **IP address of the device running the BosetHub
   server**, for example `192.168.1.50`. The port (8181) is added for you; type
   it only if you changed it, for example `192.168.1.50:8282`.
3. Leave **Access token** empty unless you set one on the server.
4. Tap **Connect**. If iOS asks whether BosetHub may find devices on your local
   network, tap **Allow**.

The app finds the SoundTouch speakers on your network by itself.

---

## Connect your speakers (once)

Each speaker has to be pointed at your BosetHub server one time. Until then its
preset buttons can't play radio, and the Speaker screen shows a yellow warning.

1. On the Speaker screen, scroll down and tap **Settings** (⚙).
2. Under **1. Connect speakers to BosetHub**, tap **Connect** next to a
   speaker, then **Connect and restart speaker**.
3. BosetHub first saves the speaker's current presets, then points it at your
   server and restarts it. The speaker is unavailable for **about a minute**.
4. When it's back, it shows **Connected** in green.

Do one speaker first and check that its preset buttons work, then connect the
rest. You don't need a USB stick, cables or a computer.

---

## The Speaker screen

From top to bottom:

- **Speaker name.** Tap it to switch to another speaker, or choose **Search
  for speakers** if one is missing.
- **Power button** (right of the name). Turns the speaker on or off. It's
  filled in color when the speaker is on.
- **Now playing.** The source (TuneIn, Pandora, Bluetooth…), station or song,
  and artwork, with **previous**, **play/pause** and **next** buttons.
  - On **Pandora**, 👍 likes a song and 👎 dislikes it (and skips it).
  - On services that support it, ♡ adds the station to your favorites.
- **Volume slider.** While the app is open, your iPhone's **volume buttons**
  also control the selected speaker.
- **Preset buttons 1–6.** The same six presets as the buttons on top of the
  speaker.
  - **Tap** a preset to play it.
  - **Touch and hold** a preset to **Change** it or **Empty** it.
  - Tap an **empty** preset to choose something for it.
- **Save what's playing to a preset.** Saves whatever is playing now (for
  example a Pandora station you started) to a button you pick.

Pull down on the screen to refresh.

---

## Setting presets

Touch and hold a preset and choose **Change preset**. Choose where the music
comes from with **Source**:

| Source | What it is |
|--------|-----------|
| **Stations** | Your own station library (see [Settings](#settings)). Starts with the Saints Channel stations. |
| **TuneIn** | Search by station name, call letters or city. |
| **iHeart** | Search for a live iHeartRadio station, for example "KSL". Needs an iHeartRadio sign-in. |
| **Pandora** | Your Pandora stations, or search for an artist to make a new one. Needs a Pandora sign-in. |
| **Web radio** | Search a free worldwide directory of internet radio streams. |

- Tap **Play** on a result to listen to it first, without saving.
- Tap the **result itself** to save it to the preset.
- **Set on all speakers** (shown when you have more than one speaker) puts the
  same station on that button on every speaker. Turn it off to change only the
  speaker you're on.
- **Empty this button** clears the preset.

The physical buttons on the speakers play the new presets right away.

---

## Group: play on several speakers

The **Group** tab plays the same music on several speakers at once, in sync,
using the speakers' own multi-room feature.

1. Start music on one speaker (a preset, Bluetooth, anything).
2. On the Group tab, that speaker is shaded green and marked **Source**.
3. **Tap the name** of another speaker to add it. It turns green and plays
   the same music within a few seconds.
4. Tap a green speaker's name again to take it out of the group.

Volume:

- Each speaker has **its own slider**.
- The **All** slider at the top moves every speaker in the group up or down
  by the same amount, keeping their balance.

If you tap the **source** speaker while others are playing, BosetHub asks
whether to **change the source speaker**: another speaker takes over the music
and the one you tapped turns off.

Speakers that are unplugged or offline show **Not reachable**.

---

## Settings

Tap **Settings** (⚙) at the bottom of the Speaker screen.

**1. Connect speakers to BosetHub.** See
[Connect your speakers](#connect-your-speakers-once).

**2. Sign in to music services.** Sign the selected speaker in to Pandora or
iHeartRadio. See [Music services](#music-services).

**Station library.** Your own list of internet radio streams, which you can
put on any preset under **Stations**. To add one, enter a **name** and the
**stream address** (a link starting with `http://` or `https://` that plays
audio directly; a station's website address won't work). Swipe left on a
station to delete it.

**Add a speaker by IP address.** If a speaker isn't found automatically, type
its IP address and tap **Add speaker**. You can find the address in your
router's list of devices.

**BosetHub server.** Shows the server address and version. **Change server**
lets you enter a different address.

Tap **Done** to close Settings.

---

## Music services

| Service | Works? | Notes |
|---------|--------|-------|
| TuneIn radio | ✅ | No account needed |
| Internet radio streams | ✅ | Add them to the station library, or use **Web radio** |
| Saints Channel | ✅ | Already in the station library |
| Bluetooth and AUX | ✅ | Use the speaker as usual |
| Pandora | ⚠️ | Sign in once per speaker (below) |
| iHeartRadio | ⚠️ | Sign in once per speaker (below) |
| Amazon Music | ❌ | Amazon no longer allows it on SoundTouch |
| Apple Music, Spotify | Via Bluetooth | Play from your phone over Bluetooth |

**Signing in to Pandora or iHeartRadio**

1. Connect the speaker to BosetHub first.
2. Choose the speaker on the Speaker screen, then open **Settings**.
3. Under **2. Sign in to music services**, pick the service, enter your email
   and password, and tap **Sign in on (speaker name)**.
4. Repeat for each speaker you want to use the service on.

Your password goes to the speaker, which signs in with the service itself.

---

## Using a web browser instead of the app

The BosetHub server also has a web version of the app. On any phone, tablet or
computer on your home network, open:

```
http://192.168.1.50:8181
```

(with your server's address). It has the same **Speaker** and **Group**
screens, and **⚙ Settings** at the bottom.

- On a computer, **right-click** a preset to change it.
- On iPhone or iPad, tap **Share → Add to Home Screen** to use it like an app.
- On Android, choose **Add to Home screen** from the browser menu.

In the web version, preset changes go to all speakers.

---

## Questions and problems

**"No speakers found"**
Make sure the speakers are on and on the same Wi-Fi network as the BosetHub
server, then tap **Search again**. Speakers on a guest network can't be found.
You can also add a speaker by IP address in Settings.

**The yellow "still uses Bose's shut-down servers" warning**
That speaker hasn't been connected yet. Open Settings and tap **Connect**.

**A preset button on the speaker doesn't play**
Check that the BosetHub server is running (open
`http://<server address>:8181/health` in a browser; it should say `ok`).
If the server's IP address has changed, tap **Connect** in Settings for each
speaker again, and reserve the address in your router so it doesn't change
again. See [Troubleshooting](server-setup.md#troubleshooting) in the server
guide.

**Pandora or iHeartRadio won't play or search**
Sign in again on that speaker in Settings.

**The app can't connect to the server**
Make sure your phone is on home Wi-Fi (not mobile data), and the server
address is right. In Settings, tap **Change server** to fix it.

**Still stuck?**
[Open an issue](https://github.com/gaplolly/BoseHub-Support/issues) with
your speaker model, what you tried, and what happened.
