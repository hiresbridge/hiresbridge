# HiResBridge OS: step-by-step guide

Two Raspberry Pis play your music together. The **Host** reads your library and runs the player.
The **Target** sits next to your DAC and passes the music on to it. You control everything in a browser.

## What you need

- Two Raspberry Pis: 5 or 500, 4 or 400, in any combination.
- Two power supplies. For a Raspberry Pi 5 with a USB drive, use the official 27 W supply.
  A weaker one limits the power for USB, and the drive may not start.
- One microSD card, 2 GB or larger. Everything on it will be erased.
- One network cable between the two Raspberry Pis.
- One USB network adapter for the Host, and a cable from it to your router.
  Tested: Realtek RTL8153 (1 Gbit/s). Drivers are also included for Realtek RTL8152 and RTL8156,
  ASIX AX88179 and AX88772, and standard USB network adapters (CDC), but we have not tested them.
  Plug the adapter in before you switch on the Host.
- A DAC with USB.
  **Which DACs work:** the DAC must accept 32-bit samples (S32_LE).
  DACs and USB headphones that accept only 16-bit or 24-bit samples do not play yet.
  Version 0.9 works only with Chord Mojo DACs: please use 0.9.1 or later.
- Your music on an NVMe drive (Raspberry Pi 5), a USB drive or a NAS with NFS.
- A computer with a card reader and [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

HiResBridge does not use Wi-Fi.

## Step 1: Prepare the Target (once)

The Target has no card of its own. It needs one setting so that it starts over the network.

1. Put the microSD card in the card reader of your computer and open Raspberry Pi Imager.
2. Choose the model of your **Target**.
3. As the operating system, choose **Misc utility images**, then **Bootloader**, then **Network Boot**.
4. Choose the card and write it.
5. Put the card in the Target and connect the power. After a few seconds the green LED flashes
   quickly and steadily. If a screen is connected, it turns green.
6. Disconnect the power and take the card out.

**If Raspberry Pi Imager does not work on your computer**, install its latest version or use
[balenaEtcher](https://etcher.balena.io/). Etcher writes the same Network Boot card from these official files:
[Raspberry Pi 5 / 500](https://github.com/raspberrypi/rpi-eeprom/releases/download/v2026.12.02.1-2712/rpi-boot-eeprom-recovery-2026-12-02-2712-network.zip),
[Raspberry Pi 4 / 400](https://github.com/raspberrypi/rpi-eeprom/releases/download/v2026.11.17-2711-0138c0/rpi-boot-eeprom-recovery-2026-11-17-2711-vl805-000138c0-network.zip).
You do not need to unpack them.

The setting stays in the Raspberry Pi. You do not need to repeat this step for later versions.
With a card in it, the Target still starts from that card as before.

## Step 2: Write the HiResBridge card

You can use the same microSD card again.

1. Download HiResBridge OS, a file ending in `.img.xz`. You do not need to unpack it.
2. In Raspberry Pi Imager, choose the model of your **Host**.
3. As the operating system, choose **Use custom** and select the downloaded file.
4. Choose the card and write it. If Imager asks about customising the settings (user name, Wi-Fi), choose **No**.
   HiResBridge does not use them.

On Windows you can also write the file with another program, for example [balenaEtcher](https://etcher.balena.io/).

**Only if your computer runs Windows:** after writing, or when you put the card in the reader again later,
Windows may show the message "You need to format the disk before you can use it". This message comes from Windows,
not from Imager. Choose **Cancel**. The card is fine: it has a second part for your settings, which Windows
cannot read. Formatting it would delete your settings.

## Step 3: Connect everything

```
router --- USB network adapter --- HOST ===== network cable ===== TARGET --- USB --- DAC
```

1. Put the HiResBridge card in the **Host**. The Target stays without a card.
2. Connect the built-in network sockets of the two Raspberry Pis with the cable.
3. Plug the USB network adapter into the Host and connect it to your router.
4. Connect the drive with your music to the Host, if you use one.
5. Connect the DAC to the Target and switch the DAC on.

**Never connect the built-in network socket of the Host to your router.** That socket is only for the Target.

## Step 4: Switch on

1. Turn the volume of your amplifier or headphones **down**. Not every DAC can be turned down over USB, so it may start at full volume.
2. Switch on the Host, then the Target. After about a minute both are ready.
3. Find the address of the Host in your router's list of devices. Its name is `hiresbridge`.
4. On a phone or computer in the same network, open that address with `:8080` at the end,
   for example `http://192.168.1.50:8080`.

## Step 5: Add your music

Open the settings with the gear icon, fill in **Music library** and click **Apply**.
In the desktop app this field is on the **General** tab.

| Where your music is | What to enter |
|---|---|
| USB or NVMe drive | `/media/usb/NAME/FOLDER` |
| NAS with NFS | `ADDRESS:/PATH`, for example `192.168.1.20:/volume1/music` |

**How to find the name and the folder**

- **On a Windows computer:** connect the drive. Windows shows it as, for example, `Music (E:)`: the name is `Music`.
  If your albums are in `E:\Library`, enter `/media/usb/Music/Library`, with `/`, not `\`.
  If Windows shows only `USB Drive (E:)` or `Local Disk (E:)`, the drive has no name.
  Right-click it, choose **Rename** and type one, for example `Music`.
- **With the drive in the Host** (for example an NVMe drive): log in with SSH, see below. `ls /media/usb` shows the names
  of the drives, `ls /media/usb/Music` shows the folders on the drive `Music`.

Good to know:

- NVMe drives are also found under `/media/usb`, although they are not USB drives.
- `NAME` is the name (label) of the drive. A drive called `Music` with a folder `Library` becomes
  `/media/usb/Music/Library`. Spaces and special characters in the drive name become `_`.
  Folder names stay exactly as they are. Upper and lower case matter.
- A drive without a name gets one like `disk-1A2B3C4D`. The easiest fix is to give it a name on your computer.
- Drives can be ext4, exFAT, NTFS or FAT32. Mac formats (APFS, HFS+) do not work.
  FAT32 cannot hold files larger than 4 GB.
- An NTFS drive can become read-only if it was not closed properly: unplugged from Windows without **Eject**, or the Host lost
  power without `powerstop`. The music still plays. To fix it, connect the drive to Windows, run the error check
  (**Properties**, **Tools**, **Check**) and eject it. exFAT does not have this problem.
- Keep each album in its own folder.
- HiResBridge plays FLAC, WAV and DSD (`.dsf`). It does not play MP3 or AAC.

Playlists and favourites are saved with your music, so the drive or the NAS share should be writable.
If it is not, they are saved on the card.

If the albums do not appear in your browser, reload the page.

Now choose an album and press play.

## Direct USB (experimental)

Normally the Target plays through ALSA, the standard Linux sound system. With Direct USB, it talks to your DAC over USB
with our own code. The music data is the same either way. Direct USB is new and experimental, so it is off until you choose it.

1. Stop the music and turn the volume of your amplifier or headphones **down**.
2. In the settings, set **DAC output** to **Direct USB**.
3. After a few seconds the settings show what is in use, for example "working now: Direct USB · 8 ms".
4. Press play and raise the volume slowly.

Good to know:

- If you change the output while music is playing, the change works after the music stops.
- Your DAC needs USB Audio 2.0 at high speed and an asynchronous 32-bit stereo mode with feedback. If something is missing,
  the settings say so and the music keeps playing through ALSA.
- DSD goes to the DAC as DoP.
- `dac-volume` does not work while Direct USB is in use. Switch to ALSA, set the volume, then switch back.
- Leave **USB block** (8 ms) and **USB reserve** (32 ms) as they are. If the music drops out, try a USB reserve of 64 ms.
- If something does not work, switch back to ALSA. **Copy DAC report** copies what your DAC says about itself, without its
  serial number. Please send it to developer@hiresbridge.com.
- In the desktop app you need version 1.0 for these settings. In a browser they are always there.

## The demo limits

- After 30 minutes of playing, the music pauses at the end of a track. Open the settings, click
  **Continue playing** at the bottom (in the desktop app: at the bottom of the **General** tab) and press play.
- You can save up to 5 playlists of your own, plus your favourites.
  If there are more, only the 5 saved last are shown. The others stay on your drive and come back with a licence key.

A licence key removes both limits. At the bottom of the settings (in the desktop app: on the **About** tab), copy both Raspberry Pi
numbers and send them to developer@hiresbridge.com. Paste the key you receive in the same place. The key works only with
these two Raspberry Pis. It is also saved with your music.

## Password and commands (SSH)

You do not need SSH to play music, but please log in once and set your own password.
Until you do, anyone in your home network can do it instead of you.

1. In a terminal (on Windows: PowerShell), type `ssh root@ADDRESS`, with the address of your Host.
2. The first time, answer `yes` to the question about the key.
3. The start password is `hiresbridge`.
4. Choose your own password, at least 8 characters. Nothing is shown while you type.

Useful commands:

| Command | What it does |
|---|---|
| `powerstop` | switches off both Raspberry Pis |
| `update` | installs another version from a ZIP file, see below |
| `target-restart` | restarts the Target, which is back in about 40 seconds |
| `target-htop` | shows live how busy the Target is, press `q` to close it |
| `dac-volume` | shows the USB volume setting of the DAC, if it has one |
| `dac-volume 80` | sets it to 80 % and remembers it |
| `ls /media/usb` | shows the names of the connected drives |

Not every DAC follows the USB volume setting. Some accept the value and ignore it. If you hear no difference
between `dac-volume 80` and `dac-volume 90`, use the volume control of your DAC or amplifier. Do not start with 100.

**Forgotten password:** switch the Host off and put the card in the card reader of your computer. On the drive called
HIRESBRIDGE, create an empty file named `reset-password.txt`. Start the Host with the card.
The start password works again.

## Switching off

Use `powerstop`. It stops the music and switches off the Target, then the Host.
When the lights show that both are off, you can disconnect the power.
To start again, reconnect the power, the Host first.

## Updating to another version

Each version comes as a full image and as a ZIP file. The ZIP keeps your password and settings,
and you can use it to go back to an older version as well.

**With the card left in the Host:**

1. Download the ZIP file and copy it to your USB or NVMe drive. Do not unpack it. You can also send it over the network,
   from the folder with the file: `scp -O HiResBridge-OS-VERSION-rpi-update.zip root@ADDRESS:/tmp/`
2. Log in with SSH and type `update`.
3. Answer `y`. The Host checks the file, writes the new version, compares it with the ZIP and restarts both devices.
   Do not disconnect the power during this time.

**With the card in a card reader**, for example if the Host no longer starts:

1. Switch off with `powerstop` and put the card in the card reader of your computer.
2. Open the drive called **HIRESBRIDGE**.
3. Unpack the ZIP straight onto it and replace all files. The file `config.txt` must be on the drive itself,
   not inside a new folder.
4. Eject the card properly, put it back in the Host and switch on.

If something goes wrong on the way, unpack the ZIP again or write the full image.

Writing the full image erases the card. You then set the password, the music folder and the DAC volume again.
The music, playlists and licence key on your drive or NAS stay where they are.

## If something does not work

| Problem | What to check |
|---|---|
| The player does not open | Is the USB network adapter connected to your router? Did you add `:8080`? Are your phone or computer and the Host in the same network? |
| The light next to the gear icon says "no Target" | Check the network cable between the built-in sockets, the power of the Target and that there is no card in it. If it never started before, repeat step 1. |
| The light says "no DAC" | Switch the DAC on and check the USB cable. |
| The music is very quiet | A DAC that follows the USB volume setting starts at about -18 dB, to be safe. Log in with SSH, type `dac-volume` to see the setting and raise it in small steps, for example `dac-volume 90`. |
| No albums | Reload the page in the browser. Then check the folder in the settings, letter by letter. `ls /media/usb` shows the names of the drives. |
| The USB drive does not appear | Use a stronger power supply for the Host. Try the drive on your computer. |
| The music paused by itself | After 30 minutes this is the demo limit. See above. |
| SSH warns that the key has changed | Normal after writing the full image. Type `ssh-keygen -R ADDRESS` and log in again. |

Questions: developer@hiresbridge.com
