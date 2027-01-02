# HiResBridge on AudioLinux

You already have [AudioLinux](https://www.audio-linux.com/) on two Raspberry Pis? This package adds HiResBridge to it. You do not need HiResBridge OS or another microSD card.

It does not replace anything. HiResBridge does not start by itself, and your Diretta setup stays as it is: start one and the other stops.

## What you need

- Two Raspberry Pis (4, 400, 5 or 500), both with AudioLinux, connected by a network cable, directly or through a switch. This package is not for AudioLinux on a PC.
- A DAC with USB that accepts 32-bit samples
- Your music as FLAC, WAV or DSD (`.dsf`), on a drive or network share mounted under `/media` or `/mnt`

The **Host** is the Raspberry Pi with your music, the **Target** is the one with your DAC.

## Installation

Turn the volume down first.

**On the Target:**

```
wget https://github.com/hiresbridge/hiresbridge/releases/download/v1.0/HiResBridge-AudioLinux-1.0-4c2cd8da-rpi.tar.gz
tar xzf HiResBridge-AudioLinux-1.0-4c2cd8da-rpi.tar.gz
cd HiResBridge-AudioLinux-1.0-4c2cd8da-rpi
sudo ./install.sh target
sudo systemctl start hiresbridge-target
```

**On the Host:**

```
wget https://github.com/hiresbridge/hiresbridge/releases/download/v1.0/HiResBridge-AudioLinux-1.0-4c2cd8da-rpi.tar.gz
tar xzf HiResBridge-AudioLinux-1.0-4c2cd8da-rpi.tar.gz
cd HiResBridge-AudioLinux-1.0-4c2cd8da-rpi
sudo ./install.sh host
sudo systemctl start hiresbridge-player
```

Then open `http://ADDRESS-OF-THE-HOST:8080` in a browser on your phone or computer. In the settings (the gear), under **General**, enter your music folder.

- If a Raspberry Pi has more than one network interface, the installer asks which one leads to the other Raspberry Pi.
- If your Target has no internet access, download the package on the Host and copy it to the Target with `scp`.
- If your AudioLinux works from RAM (RAMROOT), save the system after the installation: `menu`, SYSTEM menu, SAVE System (if in ram mode). Without this HiResBridge is gone after a restart.

## Back to Diretta

Start it as you always do, on both Raspberry Pis. HiResBridge stops by itself.

If you use another program that plays to the same DAC or uses port 8080, stop HiResBridge first:

- Host: `sudo systemctl stop hiresbridge-player hiresbridge-host`
- Target: `sudo systemctl stop hiresbridge-target`

## Start with the Raspberry Pi

Only if you want it:

- Host: `sudo systemctl enable hiresbridge-player`
- Target: `sudo systemctl enable hiresbridge-target`

## Update and remove

To update, unpack the new package and run `install.sh` again. Your options stay.

To remove HiResBridge, run `sudo ./install.sh --remove` on both. Your playlists, favourites and player settings stay.

## Direct USB (experimental)

Settings › Sound › **DAC output**. The Target then sends the music to your DAC over USB with our own code, without ALSA. It is off until you choose it. Turn the volume down first.

If it does not work with your DAC, press **Copy DAC report** in the same place and paste the report in the [forum topic](https://audiophilestyle.com/forums/topic/72543-hiresbridge-i-wanted-a-playlist-so-i-built-a-player-and-network-transport/) or send it to us.

## Isolated cores (optional)

HiResBridge plays without this. With isolated cores, the network, HiResBridge and USB do not have to share a processor core with the rest of the system. This is the layout we use ourselves on two Raspberry Pi 5:

| Core | Target | Host |
|---|---|---|
| 0 | system | system, network, player |
| 1 | network (from the Host) | system, network, player |
| 2 | HiResBridge | HiResBridge: loads the music into memory |
| 3 | USB (your DAC) | HiResBridge: sends the music to the Target |

AudioLinux sets this up for you. Install HiResBridge first, then do this once on each Raspberry Pi.

The menu starts from an empty configuration each time. If you already use isolated cores for other programs, write your present settings down first. The menu also keeps them in `/opt/configuration/isolated.conf.bak`.

**On the Target**

1. Find the name of your USB connection. Switch the DAC on, play some music and type `grep xhci /proc/interrupts`. Take the line with the biggest numbers. The name is at the end of the line, for example `xhci-hcd:usb3`. It depends on the USB socket, so leave the DAC in the same socket afterwards.
2. Type `menu`. Open SYSTEM menu, then 18 ISOLATED CPU CORES configuration, then 1) Configure and enable.
3. Create **3** groups and answer the questions:

    | Question | Group 1 | Group 2 | Group 3 |
    |---|---|---|---|
    | Cores | `2` | `1` | `3` |
    | Service | `diretta_alsa_target hiresbridge-target` | ENTER | ENTER |
    | IRQ | ENTER | `end0` | your name from step 1 |

4. Restart the Raspberry Pi and start HiResBridge.

`hiresbridge-target` is not on the list that the menu shows. Type it anyway, it works. If you do not use Diretta, type only `hiresbridge-target`.

On a Raspberry Pi 4 or 400, press ENTER for the IRQ of group 3 too. On these models the USB interrupt cannot be moved to another core.

**On the Host**

1. Open the same place in the menu.
2. Create **1** group and answer the questions:

    | Question | Group 1 |
    |---|---|
    | Cores | `2,3` |
    | Service | `diretta_memoryplay_host hiresbridge-host` |
    | IRQ | ENTER |

3. Restart the Raspberry Pi and start HiResBridge.

If you do not use Diretta Memory Player, type only `hiresbridge-host`. HiResBridge divides cores 2 and 3 between loading and sending by itself. The player stays on cores 0 and 1, do not add it.

**Check**

- Target: `taskset -cap $(pidof hiresbridge-target)` should show 2
- Host: `taskset -cap $(pidof hiresbridge-host)` should show only 2, 3 or 2,3

To undo it, choose 3) Enable/disable in the same place in the menu and restart.

## If something does not work

The green or red light in the top right corner of the player shows if the Target and the DAC are found.

- Is the Target running? `systemctl status hiresbridge-target`
- Is it the right network interface? It is in `/etc/default/hiresbridge-host` on the Host and in `/etc/default/hiresbridge-target` on the Target.
- Messages: `journalctl -u hiresbridge-host -n 50` on the Host, `journalctl -u hiresbridge-target -n 50` on the Target

Report a problem or ask a question in the [HiResBridge topic on Audiophile Style](https://audiophilestyle.com/forums/topic/72543-hiresbridge-i-wanted-a-playlist-so-i-built-a-player-and-network-transport/), or write to developer@hiresbridge.com. Please say which Raspberry Pis and which DAC you use, and add the messages from above.
