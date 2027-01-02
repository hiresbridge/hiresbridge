# HiResBridge

**Network audio transport protocol. Built for the love of music.**

HiResBridge carries your music from your library to your DAC, using two Raspberry Pi computers. The **Host** reads your library and loads the music into memory.
The **Target** takes it over a network cable and passes it to your DAC over USB. Both run entirely from RAM.
You control it all with **HiResBridge Player**, in a browser on your phone or computer.

![HiResBridge Player: the library](images/library.webp)

- **Every track in its native format.** No resampling, no conversion, even in a mixed playlist of DSD and PCM.
- **Bit-perfect, and checked.** What the Target hands to your DAC is identical to what the Host sent.
- **One card.** The Target needs none: it starts from the Host over the network.
- **DSD64 to DSD256, FLAC and WAV up to 768 kHz**, as far as your DAC goes.

More about how it works: **[hiresbridge.com](https://hiresbridge.com)**

## Download

> **New in 1.0: Direct USB (experimental), a shorter way to your DAC.** Our own code sends the music to your DAC over USB, without going through ALSA, the standard Linux sound system. USB interrupts the Target eight times less often, and its processor has half the work (measured on a Raspberry Pi 5 with DSD256). The music data is the same either way. It is off until you choose it: [how to use it](GUIDE.md#direct-usb-experimental).

Everything is on the **[Releases](../../releases/latest)** page.

| File | What it is |
|---|---|
| `HiResBridge-OS-…-rpi.img.xz` | Complete system for Host and Target, on one microSD card |
| `HiResBridge-AudioLinux-…-rpi.tar.gz` | Host, Target and player for AudioLinux on two Raspberry Pis, instead of HiResBridge OS: [how to install it](AUDIOLINUX.md) |
| `HiResBridge-Player-…-linux-arm64.tar.gz` | Desktop app, Linux ARM64: for a Raspberry Pi that you use as a computer. Not for the Host or the Target |
| `HiResBridge-Player-…-linux-x64.tar.gz` | Desktop app, Linux x86-64: for a PC |
| `HiResBridge-Player-…-windows-x64.zip` | Desktop app, Windows x86-64: for a PC |
| `HiResBridge-OS-…-rpi-update.zip` | Only if you already use HiResBridge OS: installs a newer version without writing the card again |
| `HiResBridge-OS-…-rpi-sources.tar` | Source code of the open-source software in HiResBridge OS. Not needed to play music |
| `LICENSES.txt` | Licences of the open-source software in HiResBridge OS |

You need HiResBridge OS. If you already use AudioLinux on two Raspberry Pis, take the [AudioLinux package](AUDIOLINUX.md) instead. The desktop app is optional: the player also opens in any browser, at the address of your Host
with `:8080` at the end, for example `http://192.168.1.50:8080`.

## What you need

- Two Raspberry Pis (5, 500, 4 or 400), and one microSD card
- A network cable between them
- A USB network adapter that connects the Host to your router. Most common ones should work: drivers for Realtek, ASIX
  and standard USB adapters are included. We tested the Realtek RTL8153.
- A DAC with USB that accepts 32-bit samples. DACs and USB headphones that accept only 16-bit or 24-bit samples do not play yet.
- Your music on a USB drive, an NVMe drive (Raspberry Pi 5) or a NAS with NFS: FLAC, WAV or DSD (`.dsf`)

## Getting started

1. **Prepare the Target**, once: with [Raspberry Pi Imager](https://www.raspberrypi.com/software/), set it to start over the network.
2. **Write HiResBridge OS** to a microSD card with Raspberry Pi Imager and put the card in the Host.
3. **Connect** the two Raspberry Pis with a network cable, the Host to your router with the USB network adapter, and the DAC to the Target.
4. **Turn the volume down** and switch on the Host, then the Target.
5. **Open the player** in a browser and choose your music folder in the settings.

Please follow the **[step-by-step guide](GUIDE.md)**. It explains every step and what to do if something does not work.

## Desktop app

**Linux ARM64**, for a Raspberry Pi that you use as a computer. You need the 64-bit Raspberry Pi OS 12 (Bookworm) or newer, with a desktop.
Download the file ending in `linux-arm64.tar.gz`, open a terminal and type:

```
cd ~/Downloads
tar xf HiResBridge-Player-*-linux-arm64.tar.gz
cd HiResBridge-Player-*-linux-arm64
./install.sh
```

You then find **HiResBridge Player** in the menu, under Sound & Video. No sudo needed. `./install.sh --remove` removes it again.

**Linux x86-64**, for a PC. The same steps, with the file ending in `linux-x64.tar.gz`. You need Ubuntu 22.04, Mint 21, Debian 12, Fedora 36 or newer.

**Windows x86-64**, for a PC. Unzip and start `HiResBridge Player.exe`. The app is new and not digitally signed, so Windows will warn
you the first time: click **More info**, then **Run anyway**.

You can first compare the SHA-256 of your file with the one on the Releases page. In PowerShell:
`Get-FileHash FILE.zip`

When the app starts, enter the address of your Host, for example `192.168.1.50`.

## The demo

The demo has every feature and the same bit-perfect playback. After 30 minutes the music pauses, always at the end
of a track. One click in Settings and it plays on. You can save up to 5 playlists of your own, plus your favourites.
A licence key removes both limits for good.

## Questions

[developer@hiresbridge.com](mailto:developer@hiresbridge.com)

---

© 2026 HiResBridge. This page is for downloads; the source code of HiResBridge itself is not published here.
The sources and licences of the open-source software in HiResBridge OS are on the Releases page;
the licences of the desktop app and of the AudioLinux package are inside them.
[Software and licences](https://hiresbridge.com/software.html)

Raspberry Pi is a trademark of Raspberry Pi Ltd.
