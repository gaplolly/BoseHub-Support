# Installing the BosetHub server

The BosetHub app (iPhone, iPad and web) is a remote control. The part that
makes the speakers' preset buttons work is the **BosetHub server**: a small
program (about 8 MB, nothing else to install) that runs on a device in your
home. When you press a preset button, the speaker asks the server what to play,
so **the server has to be running all the time**.

This guide covers the common choices. Pick one section, follow it, then go to
[After installing](#after-installing).

- [Before you start](#before-you-start)
- [Which file do I download?](#which-file-do-i-download)
- [Raspberry Pi](#raspberry-pi)
- [Synology NAS](#synology-nas)
- [QNAP NAS](#qnap-nas)
- [Unraid](#unraid)
- [TrueNAS SCALE](#truenas-scale)
- [Asustor, TerraMaster and other NAS with Docker](#asustor-terramaster-and-other-nas-with-docker)
- [WD My Cloud](#wd-my-cloud)
- [Windows PC](#windows-pc)
- [Mac](#mac)
- [Any other Linux computer](#any-other-linux-computer)
- [After installing](#after-installing)
- [Settings](#settings)
- [Troubleshooting](#troubleshooting)

---

## Before you start

**Choose a device that is always on.** Good choices, best first:

| Device | Why |
|--------|-----|
| A NAS (Synology, QNAP, Unraid, TrueNAS, Asustor, WD…) | Already on 24/7 and uses little power |
| A Raspberry Pi (Pi 3, 4, 5 or Zero 2 W) | Cheap, silent, about 3 W |
| An always-on Windows PC, Mac or Linux computer | Works fine, but only if it never sleeps or shuts down |

**It must be on the same home network as the speakers.** Not on a guest
network, and not separated from them by a VLAN. A wired (Ethernet) connection is
best, but Wi-Fi works.

**Give it a fixed IP address.** The speakers store the server's address, and
stop working if it changes. In your router's admin page, find the device and
choose **Address Reservation** / **DHCP Reservation** / **Static Lease** (the
name varies). Where it is on common routers:

| Router | Where |
|--------|-------|
| TP-Link Deco | Deco app → More → Advanced → Address Reservation |
| Google / Nest Wifi | Google Home app → Wi-Fi → Settings → Advanced networking → DHCP IP reservations |
| eero | eero app → Settings → Network settings → Reservations & port forwarding |
| Netgear / Orbi | Admin page → Advanced → Setup → LAN Setup → Address Reservation |
| ASUS | Admin page → LAN → DHCP Server → Manually Assigned IP |
| Linksys / Velop | Admin page → Connectivity → Local Network → DHCP Reservations |
| UniFi | Network app → Client Devices → (device) → Settings → Fixed IP Address |
| Xfinity / Comcast | Admin page → Connected Devices → (device) → Edit → Reserved IP |

Restart the device afterwards so it picks up the reserved address. This guide
uses `192.168.1.50` as an example; use your device's real address.

**Port.** The server uses port **8181**. If something else on the device already
uses 8181 (Tautulli, for example), use another port such as 8282. See
[Settings](#settings).

---

## Which file do I download?

Download from the **[latest release](https://github.com/gaplolly/BoseHub-Support/releases/latest)**
(under **Assets**). There is one program for each kind of device; you need
only one:

| File | For |
|------|-----|
| `bosehub-linux-amd64` | Intel/AMD NAS and PCs running Linux: most Synology "+" models, QNAP TS-x53/x64/x73, Unraid, TrueNAS SCALE, Asustor AS5/AS6, TerraMaster Intel models |
| `bosehub-linux-arm64` | 64-bit ARM: Raspberry Pi 3/4/5/Zero 2 W running 64-bit Raspberry Pi OS, Synology j/value models with Realtek CPUs (e.g. DS220j, DS223j, DS423), QNAP TS-x33, Asustor AS11/AS33 |
| `bosehub-linux-armv7` | 32-bit ARM: 32-bit Raspberry Pi OS, older NAS such as WD My Cloud EX2 Ultra, Synology DS216j/DS218j |
| `bosehub-windows-amd64.exe` | Windows 10 and 11 |
| `bosehub-macos-arm64` | Macs with Apple silicon (M1 and later) |
| `bosehub-macos-amd64` | Intel Macs |
| `install.sh` | Installer for WD My Cloud and other small Linux devices (see [WD My Cloud](#wd-my-cloud)) |

**Not sure which CPU your NAS has?** Look up your model on the maker's spec
sheet (Synology publishes a "What kind of CPU does my NAS have?" list), or, if
you can open a command line on it, run `uname -m`:

| `uname -m` says | Use |
|-----------------|-----|
| `x86_64` | `bosehub-linux-amd64` |
| `aarch64` or `arm64` | `bosehub-linux-arm64` |
| `armv7l` | `bosehub-linux-armv7` |

Original Raspberry Pi 1 and Pi Zero / Zero W (ARMv6) are **not supported**.

---

## Raspberry Pi

Works with Raspberry Pi OS (Lite is enough) on a Pi 3, 4, 5 or Zero 2 W.

1. Set up the Pi with Raspberry Pi Imager, turning on SSH. Reserve its IP
   address in your router.
2. On the Pi (or over `ssh pi@192.168.1.50`), find out which file you need:

   ```sh
   dpkg --print-architecture
   ```

   `arm64` → `bosehub-linux-arm64`; `armhf` → `bosehub-linux-armv7`.
3. Copy that file to the Pi (for example with `scp`, or a USB stick), then:

   ```sh
   sudo mkdir -p /opt/bosehub
   sudo cp bosehub-linux-arm64 /opt/bosehub/bosehub   # or the armv7 file
   sudo chmod 755 /opt/bosehub/bosehub
   ```
4. Make it start automatically:

   ```sh
   sudo tee /etc/systemd/system/bosehub.service >/dev/null <<'EOF'
   [Unit]
   Description=BosetHub server for SoundTouch speakers
   Wants=network-online.target
   After=network-online.target

   [Service]
   ExecStart=/opt/bosehub/bosehub -data /var/lib/bosehub
   DynamicUser=yes
   StateDirectory=bosehub
   Restart=always
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   EOF
   sudo systemctl daemon-reload
   sudo systemctl enable --now bosehub
   ```
5. Check it: `systemctl status bosehub` should say **active (running)**.

Logs: `journalctl -u bosehub -n 50`. Saved data: `/var/lib/bosehub`.

---

## Synology NAS

There are two ways. **Method A works on every Synology model.** Method B uses
Container Manager, which only some models have.

### Method A: Task Scheduler (all models)

1. Find your NAS's CPU type and pick the file (see
   [Which file do I download?](#which-file-do-i-download)).
2. In **File Station**, create a folder named `bosehub`
   (for example `/volume1/bosehub`), and upload the file into it. Rename it
   to `bosehub` (no extension).
3. Open **Control Panel → Task Scheduler → Create → Triggered Task →
   User-defined script**.
   - **General:** Task name `BoseHub`, User **root**, Event **Boot-up**,
     Enabled ticked.
   - **Task Settings → Run command:**

     ```sh
     cd /volume1/bosehub
     chmod 755 bosehub
     mkdir -p data
     nohup ./bosehub -data /volume1/bosehub/data >> bosehub.log 2>&1 &
     ```

     If your folder is on another volume, change `/volume1` to match.
4. Click **OK**, then select the task and click **Run** so it starts now
   without a restart.
5. If the Synology firewall is on (**Control Panel → Security → Firewall**),
   add a rule allowing **TCP port 8181** from your local network.

To stop it later, restart the NAS with the task disabled, or run
`pkill bosehub` from a "Run command" task.

### Method B: Container Manager

Available on DSM 7.2 for most "+" (Intel/AMD) models and some others. Follow
[Docker (any NAS)](#docker-any-nas) below, using
**Container Manager → Project → Create**, with path
`/volume1/docker/bosehub`.

---

## QNAP NAS

Install **Container Station** from the App Center, then follow
[Docker (any NAS)](#docker-any-nas), using
**Container Station → Applications → Create** and a folder such as
`/share/Container/bosehub`.

---

## Unraid

1. Put the `bosehub-linux-amd64` file, renamed to `bosehub`, in
   `/mnt/user/appdata/bosehub` (for example through the `appdata` network
   share).
2. Install the **Docker Compose Manager** plugin from Community Applications.
3. **Docker → Compose → Add New Stack** named `bosehub`, and paste the
   compose file from [Docker (any NAS)](#docker-any-nas) with the folder
   changed to `/mnt/user/appdata/bosehub`. **Compose Up.**

Tautulli also uses port 8181. If you run it, set BosetHub to another port (see
[Settings](#settings)).

---

## TrueNAS SCALE

TrueNAS SCALE 24.10 (Electric Eel) or later:

1. Create a dataset such as `/mnt/tank/apps/bosehub` and copy
   `bosehub-linux-amd64` into it, renamed to `bosehub`.
2. **Apps → Discover Apps → ⋮ → Install via YAML**, name it `bosehub`, and
   paste the compose file from [Docker (any NAS)](#docker-any-nas) with the
   folder changed to your dataset path.

---

## Asustor, TerraMaster and other NAS with Docker

Install **Portainer** (Asustor App Central, TerraMaster TOS app center, or
your NAS's equivalent), then **Stacks → Add stack** and paste the compose file
below.

### Docker (any NAS)

This uses the small public `alpine` image to run the BosetHub program, so
there is nothing else to download.

1. Make a folder on the NAS for BosetHub. Copy the right file for your NAS's
   CPU into it and rename it to `bosehub`.
2. Create a project/stack/application with this compose file. Change the
   **two marked lines**:

   ```yaml
   services:
     bosehub:
       image: alpine:3.20
       container_name: bosehub
       network_mode: host          # required: the speakers must reach it directly
       restart: unless-stopped
       environment:
         # CHANGE: your NAS's fixed IP address
         - BOSEHUB_BASE_URL=http://192.168.1.50:8181
       volumes:
         # CHANGE: the folder you made in step 1
         - /volume1/docker/bosehub:/app
       command: ["sh", "-c", "chmod 755 /app/bosehub && exec /app/bosehub -data /app/data"]
   ```
3. Start it. The logs should show `BoseHub 1.0.0 listening on :8181`.

**Host networking is required.** With the usual "bridge" networking, BosetHub
cannot find the speakers, and it would tell the speakers the container's
internal address, which they can't reach.

---

## WD My Cloud

For the **My Cloud EX2 Ultra, EX4100, PR2100/PR4100 and DL2100/DL4100**
running My Cloud OS 5. (The single-drive **My Cloud Home** and **My Cloud Home
Duo** can't run add-on programs, so they can't host BosetHub.)

1. **Install Entware**, so BosetHub starts by itself whenever the NAS restarts.
   WD only runs add-ons packaged as WD apps; the community **Entware** app
   fills the gap. Download the Entware `.bin` for your model from the WD
   Community app repository (for the EX2 Ultra:
   [entware_21.04.07_EX2Ultra.bin](https://dl.cloudsmith.io/public/wd-community/EX2Ultra/raw/names/entware/versions/21.04.07/entware_21.04.07_EX2Ultra.bin)),
   then in the NAS dashboard choose **Apps → Install an app manually** and
   pick the file. The NAS must be online while it installs.
2. **Turn on SSH:** dashboard → **Settings → Network → SSH → On**, and set a
   password. The user name is `sshd`.
3. **Copy the files to the NAS.** Put `install.sh` and the program for your
   model in the NAS's **Public** share (from Finder or File Explorer):
   `bosehub-linux-armv7` for the EX2 Ultra and EX4100,
   `bosehub-linux-amd64` for the PR and DL models. (Copying all three Linux
   programs is fine; the installer picks the right one.)
4. **Run the installer.** On a Mac open Terminal, on Windows open PowerShell,
   and type (with your NAS's address):

   ```sh
   ssh sshd@192.168.1.50
   cd /shares/Public
   sh install.sh
   ```

   Enter the SSH password when asked. The installer puts BosetHub in
   `/shares/Volume_1/BoseHub`, starts it, sets up auto-start through Entware,
   and shows the address to open.

To manage it later, sign in with `ssh sshd@192.168.1.50` and use
`/shares/Volume_1/BoseHub/bosehub.sh status` (or `start`, `stop`,
`restart`). The log is `/shares/Volume_1/BoseHub/bosehub.log`, and settings
are in `/shares/Volume_1/BoseHub/bosehub.conf`. To update, copy the new files
to Public and run `sh install.sh` again; your presets and settings are kept.

---

## Windows PC

The PC must stay on: turn off sleep under **Settings → System → Power →
Screen and sleep** (set "When plugged in, put my device to sleep after" to
**Never**).

1. Make a folder `C:\BoseHub` and put `bosehub-windows-amd64.exe` in it.
2. Make sure your network is set to **Private**: **Settings → Network &
   internet → Wi-Fi or Ethernet → (your network) → Network profile type →
   Private**.
3. Open **PowerShell as administrator** (right-click Start → Terminal
   (Admin)) and run:

   ```powershell
   # Allow the speakers and phones to reach it
   New-NetFirewallRule -DisplayName "BoseHub" -Direction Inbound -Protocol TCP -LocalPort 8181 -Action Allow -Profile Private

   # Start it at every boot, even before anyone signs in
   $action  = New-ScheduledTaskAction -Execute "C:\BoseHub\bosehub-windows-amd64.exe" -Argument "-data C:\BoseHub\data" -WorkingDirectory "C:\BoseHub"
   $trigger = New-ScheduledTaskTrigger -AtStartup
   $settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
   Register-ScheduledTask -TaskName "BoseHub" -Action $action -Trigger $trigger -Settings $settings -User "SYSTEM" -RunLevel Highest

   # Start it now
   Start-ScheduledTask -TaskName "BoseHub"
   ```
4. If Windows SmartScreen blocked the file when you downloaded it, right-click
   the `.exe` → **Properties** → tick **Unblock** → OK, then run
   `Start-ScheduledTask -TaskName "BoseHub"` again.

To remove it: `Unregister-ScheduledTask -TaskName BoseHub` and
`Remove-NetFirewallRule -DisplayName BoseHub`.

---

## Mac

The Mac must stay on and awake: **System Settings → Energy** (or **Battery →
Options** on a laptop) → turn on **Prevent automatic sleeping when the display
is off**. A Mac laptop must stay plugged in with its lid open.

1. Pick `bosehub-macos-arm64` (Apple silicon) or `bosehub-macos-amd64`
   (Intel). Not sure? **Apple menu → About This Mac**: "Chip: Apple M…" means
   Apple silicon.
2. In Terminal (in the folder you downloaded it to):

   ```sh
   sudo mkdir -p /usr/local/bosehub/data
   sudo cp bosehub-macos-arm64 /usr/local/bosehub/bosehub   # or the amd64 file
   sudo chmod 755 /usr/local/bosehub/bosehub
   sudo xattr -d com.apple.quarantine /usr/local/bosehub/bosehub 2>/dev/null
   ```
3. Make it start at boot:

   ```sh
   sudo tee /Library/LaunchDaemons/com.seninestudio.bosehub.server.plist >/dev/null <<'EOF'
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
     <key>Label</key><string>com.seninestudio.bosehub.server</string>
     <key>ProgramArguments</key>
     <array>
       <string>/usr/local/bosehub/bosehub</string>
       <string>-data</string>
       <string>/usr/local/bosehub/data</string>
     </array>
     <key>RunAtLoad</key><true/>
     <key>KeepAlive</key><true/>
     <key>StandardErrorPath</key><string>/usr/local/bosehub/bosehub.log</string>
   </dict>
   </plist>
   EOF
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.seninestudio.bosehub.server.plist
   ```
4. If the macOS firewall is on and asks whether to allow incoming connections
   for `bosehub`, click **Allow**.

Logs: `/usr/local/bosehub/bosehub.log`. To remove it:
`sudo launchctl bootout system/com.seninestudio.bosehub.server`, then delete the plist
and `/usr/local/bosehub`.

---

## Any other Linux computer

On any Linux machine with systemd (Ubuntu, Debian, Fedora, Linux Mint, mini
PCs, old laptops), follow the [Raspberry Pi](#raspberry-pi) steps with the file
for your CPU (usually `bosehub-linux-amd64`).

If your firewall is on, open the port, for example `sudo ufw allow 8181/tcp`
on Ubuntu or
`sudo firewall-cmd --permanent --add-port=8181/tcp && sudo firewall-cmd --reload`
on Fedora.

For small devices without systemd, put `install.sh` and the Linux programs in
one folder on the device and run `sh install.sh` there. It installs BosetHub
with a start/stop script.

---

## After installing

1. **Check the server is running.** On a phone or computer on the same
   network, open `http://192.168.1.50:8181/health` (your address). It should
   show `ok`.
2. **Open the app.** In the iPhone/iPad app, enter the server's address
   (`192.168.1.50`) when asked. Or use the web app at
   `http://192.168.1.50:8181`.
3. Open **Settings** (⚙ at the bottom of the Speaker screen) and tap
   **Connect** next to each speaker. BosetHub saves the speaker's presets,
   points the speaker at your server and restarts it (about a minute). Try one
   speaker first.
4. Still in Settings, **sign in** to Pandora and iHeartRadio on each speaker,
   if you use them.
5. Set your presets on the **Speaker** tab. The buttons on the speakers now
   play them. The [User Guide](user-guide.md) explains every screen.

---

## Settings

Settings can be given on the command line or as environment variables:

| Command line | Environment variable | What it does |
|--------------|----------------------|--------------|
| `-listen :8282` | `BOSEHUB_LISTEN=:8282` | Use a port other than 8181 |
| `-data /path` | `BOSEHUB_DATA=/path` | Where presets and sign-ins are saved |
| `-base-url http://192.168.1.50:8181` | `BOSEHUB_BASE_URL=…` | The address speakers use to reach the server. Detected automatically; set it if the device has more than one network connection, or in Docker |
| `-token secret` | `BOSEHUB_TOKEN=secret` | Require a password-like token in the apps |

If you change the port, change it everywhere: in the firewall rule, the
base URL, and the address you enter in the app. Then tap **Connect** in Settings for
each speaker again so they use the new address.

**Back up** the data folder (`state.json` inside it). It holds your presets
and service sign-ins.

**Keep it private.** Don't forward port 8181 on your router to the internet.

---

## Troubleshooting

**The app says it can't reach the server.**
Check `http://<address>:8181/health` in a browser. If it doesn't load, the
server isn't running or a firewall is blocking port 8181. Make sure your phone
is on the home Wi-Fi, not mobile data or a guest network.

**No speakers are found.**
The server finds speakers by asking the local network, which doesn't cross
guest networks, VLANs or "AP/client isolation". Put the server and speakers on
the same network. In Docker, use `network_mode: host`. You can also add a
speaker by its IP address in Settings (find it in the SoundTouch
speaker's network settings or your router's device list).

**The preset buttons stopped working.**
The server is off, asleep, or its IP address changed. Make sure it is running
and its address is reserved. If the address changed, tap **Connect** in
Settings for each speaker again.

**After a power cut, nothing works until I restart the server by hand.**
Auto-start isn't set up. Follow the auto-start step for your device again.

**Port 8181 is already in use.**
Another program has it. Choose a different port (see [Settings](#settings)).
