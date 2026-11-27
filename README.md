# iPod nano 7th gen + AirPods Pro 2nd gen: Fedora Installation Guide

A beginner-friendly, real-world installation guide for enabling audio playback with modern Bluetooth earbuds on the 2012 iPod nano 7th generation.

**This guide documents a successful installation of [blueth4w](https://github.com/kilo2071/blueth4w) on Fedora Linux 44, using an iPod nano 7th gen (A1446) running firmware 1.0.4 and Apple AirPods Pro 2nd gen.**

The purpose of this repository is to make the original project's installation process more approachable for people who are comfortable following terminal instructions but may not be familiar with firmware modification, DFU mode, or Linux development tools.

> **This is an independent community guide, not an official blueth4w project or a firmware distribution.**
>
> All firmware modifications and their underlying technical implementation belong to the original developers and contributors credited below.

---

## Table of contents

1. [The problem and the solution](#1-the-problem-and-the-solution)
2. [Compatibility](#2-compatibility)
3. [What you need](#3-what-you-need)
4. [Prepare Fedora](#4-prepare-fedora)
5. [Download the original firmware](#5-download-the-original-firmware)
6. [Build the patched firmware](#6-build-the-patched-firmware)
7. [Back up your iPod](#7-back-up-your-ipod)
8. [Connect the iPod and check USB stability](#8-connect-the-ipod-and-check-usb-stability)
9. [Enter DFU mode](#9-enter-dfu-mode)
10. [Install the patched firmware](#10-install-the-patched-firmware)
11. [Restart and verify](#11-restart-and-verify)
12. [Pair AirPods Pro and test playback](#12-pair-airpods-pro-and-test-playback)
13. [Reverting to stock firmware](#13-reverting-to-stock-firmware)
14. [Troubleshooting](#14-troubleshooting)
15. [Credits and acknowledgements](#15-credits-and-acknowledgements)

---

## 1. The problem and the solution

The iPod nano 7th generation supports Bluetooth and can pair with modern AirPods. However, pairing successfully does not necessarily mean that audio will play.

On affected firmware, AirPods Pro 2 and Pro 3 may connect and respond to stem controls but produce no audio.

The original [blueth4w](https://github.com/kilo2071/blueth4w) project addresses this problem by modifying the iPod's Bluetooth A2DP audio stack.

In short, the firmware advances the audio stream's RTP timestamp in milliseconds instead of audio samples. Newer earbuds reject the resulting audio stream.

blueth4w applies a small firmware patch that corrects the timestamp behaviour. The modification is designed to apply itself at every boot, so no computer is needed for everyday listening.

For a more technical explanation, see the upstream project's [HOW_IT_WORKS.md](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/docs/HOW_IT_WORKS.md).

## 2. Compatibility

**This guide targets only the following configuration:**

| Component | Tested configuration |
|---|---|
| iPod | iPod nano 7th generation, 2012 |
| Model | A1446 |
| Firmware | 1.0.4 PC, build 37A40005 |
| Operating system | Fedora Linux 44, x86-64 |
| Computer | MacBook Air, mid-2013 |
| Earbuds | Apple AirPods Pro 2nd generation |
| iPod filesystem | HFS+ |
| Connection | USB-A to Lightning data cable |

The upstream developer also confirmed successful playback with AirPods Pro 3.

Do not assume compatibility with:

- The 2015 iPod nano refresh running firmware 1.1.2.
- Other iPod models.
- Other firmware versions.
- FAT32-formatted iPods, which were not tested by the upstream developer.

For the 2015 firmware 1.1.2, see [Merquice/NanoBtFix](https://github.com/Merquice/NanoBtFix).

## 3. What you need

Before starting, prepare:

- An eligible iPod nano 7th gen.
- Your own original Apple firmware IPSW file.
- A Linux computer with an x86-64 processor.
- A USB-A to Lightning data cable.
- Sufficient free disk space for the firmware files and a full device backup (approximately 16 GB).
- Your AirPods Pro 2nd gen.

**Important:** A stable USB connection is essential. A cable that only charges the iPod is insufficient. Avoid USB hubs and unreliable adapters.

## 4. Prepare Fedora

The original project provides its own dependency and build instructions:

[Upstream building instructions](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/docs/BUILDING.md).

Follow those instructions for the required compiler, Rust, Python, Perl, font-processing, and Go dependencies.

The Fedora 44 installation documented here used:

- Python 3.12.16
- Rust nightly, pinned to 2023-12-20
- ARM GNU toolchain
- FontForge
- Go
- Required Perl modules, including `Time::Piece`

Python 3.14 was initially present on the computer, but Python 3.12 was installed for the build environment.

Check your environment before proceeding:

```bash
python3.12 --version
rustc --version
cargo --version
go version
arm-none-eabi-gcc --version
fontforge --version
```

### Clone the upstream repository

Create a working directory:

```bash
mkdir -p ~/ipod-nano-btfix
cd ~/ipod-nano-btfix
```

Clone the project:

```bash
git clone https://github.com/kilo2071/blueth4w.git source
cd source
```

For reproducibility, this guide uses the following upstream commit:

```text
6cea8e1ff4e08ff93ccedfe2e851affee270d9cb
```

Check it out:

```bash
git checkout 6cea8e1ff4e08ff93ccedfe2e851affee270d9cb
```

This is the version used for the successful installation documented here.

## 5. Download the original firmware

Obtain your own copy of:

```text
iPod_1.0.4_37A40005.ipsw
```

Place it in:

```text
~/ipod-nano-btfix/
```

The expected SHA-1 checksum is:

```text
fc6d4346e8a0fafe700833ccd4e26b956d8fbfd5
```

Verify the file:

```bash
cd ~/ipod-nano-btfix

sha1sum iPod_1.0.4_37A40005.ipsw
```

Check the archive:

```bash
unzip -t iPod_1.0.4_37A40005.ipsw
```

Do not continue if the checksum or archive validation fails.

This repository does not distribute Apple firmware or copyrighted firmware images. Obtain and use the original firmware independently.

## 6. Build the patched firmware

Enter the upstream source directory:

```bash
cd ~/ipod-nano-btfix/source
```

Build the patched firmware:

```bash
bash release/build.sh \
  --ipsw ../iPod_1.0.4_37A40005.ipsw \
  --out ../Firmware-nano7-btfix.MSE
```

Wait for the build to complete successfully.

The resulting file should be:

```text
~/ipod-nano-btfix/Firmware-nano7-btfix.MSE
```

### Keep an original firmware image for rollback

The upstream project documents a stock-firmware build and a procedure for reverting the modification.

Follow the [upstream building and reverting instructions](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/docs/BUILDING.md) to produce the stock `.MSE` image.

Keep the original IPSW and both firmware images safely stored.

The patched image used in this installation was verified to differ from the original firmware payload. The stock image was verified to match the original payload exactly.

**Do not publish the IPSW or generated firmware images in this repository.**

## 7. Back up your iPod

A complete backup is strongly recommended before flashing.

The upstream installer supports a full device backup:

```bash
cd ~/ipod-nano-btfix/source

sudo release/install.sh --backup ../ipod-backup.img
```

The backup requires DFU mode and approximately 16 GB of free storage.

Wait for the operation to finish. A partial image is not a completed backup.

If the backup fails because the device disconnects, investigate the USB connection before deciding how to proceed.

In my own installation, the backup failed during the full storage read at approximately 281 MB because the device disconnected.

I retained the partial image but did not treat it as a usable backup. I decided to proceed after performing additional USB stability checks.

This was a personal risk decision, not a recommendation to skip backups.

## 8. Connect the iPod and check USB stability

Connect the iPod directly to the computer using a USB-A to Lightning data cable.

Check whether Fedora recognizes it:

```bash
lsusb | grep -i apple
```

In normal USB mode, the iPod should appear as:

```text
05ac:1267 Apple, Inc. iPod Nano 7.Gen
```

Check the storage:

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,LABEL,MOUNTPOINTS
```

Identify the iPod by its capacity and model. In my installation, it appeared as `/dev/sdc`, with an HFS+ partition labelled `iPod`.

**Do not assume your iPod will always be `/dev/sdc`.**

### Check USB stability

Leave the iPod connected without moving the cable.

Inspect recent kernel messages:

```bash
sudo dmesg | tail -40
```

Watch for recurring messages such as:

```text
error -71
device was disconnected
Cannot enable
```

Repeated disconnects are a warning sign. Resolve cable or port problems before attempting a firmware write.

A five-minute stable connection test is encouraging, but it cannot guarantee that the connection will remain stable during flashing.

## 9. Enter DFU mode

The installer requires DFU mode.

1. Connect the iPod to the computer.
2. Hold **Home** and **Sleep/Wake** together.
3. Continue until the screen becomes completely black.
4. Release both buttons together.
5. The screen should remain black.

Verify:

```bash
lsusb | grep -i apple
```

You should see:

```text
05ac:1234 Apple, Inc. USB DFU Device
```

If you see `05ac:1267`, the iPod is in normal USB mode, not DFU mode.

Do not continue until DFU mode is confirmed.

## 10. Install the patched firmware

Return to the upstream source directory:

```bash
cd ~/ipod-nano-btfix/source
```

Verify the patched image exists:

```bash
ls -lh ../Firmware-nano7-btfix.MSE
```

Start the installation:

```bash
sudo release/install.sh --mse ../Firmware-nano7-btfix.MSE
```

The installer uses a non-full restore. According to the upstream installer, this preserves the music/data partition rather than intentionally formatting it.

During installation:

- Do not disconnect the iPod.
- Do not move the Lightning cable.
- Do not close the terminal.
- Do not interrupt the process.
- Do not run another flashing or recovery operation simultaneously.

### Understanding USB warnings

During my successful installation, the terminal displayed messages including:

```text
libusb: interrupted [code -10]
```

and:

```text
libusb: pipe error [code -9]
```

The installer nevertheless continued, detected the device in disk mode, wrote the firmware, and reached:

```text
INFO Resetting...
>> done. The nano should restart.
```

These messages should not automatically be interpreted as proof of failure. Equally, they should not be ignored: inspect the complete output and verify the actual device state afterward.

## 11. Restart and verify

Allow the iPod time to restart.

It may initially show a Lightning cable symbol against a dark background. This can be its normal USB connection screen.

Check:

```bash
lsusb | grep -i apple
```

Normal USB mode should show:

```text
05ac:1267 Apple, Inc. iPod Nano 7.Gen
```

Check the storage:

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,LABEL,MOUNTPOINTS
```

Synchronize pending operations:

```bash
sync
```

If the iPod is detected as `/dev/sdc`, safely power it off:

```bash
udisksctl power-off -b /dev/sdc
```

Replace `/dev/sdc` if your device has another name.

Disconnect the cable and check whether the iPod reaches its Home Screen.

Do not format or restore the device simply because it initially displays the Lightning cable symbol.

## 12. Pair AirPods Pro and test playback

Once the iPod reaches the Home Screen:

1. Open Bluetooth settings on the iPod.
2. Put the AirPods Pro into pairing mode.
3. Select the AirPods on the iPod.
4. Wait for pairing to finish.
5. Open Music and play a downloaded song.

Test actual audio playback, not merely successful pairing.

If another Apple device automatically connects to your AirPods, temporarily disconnect it or disable Bluetooth on that device.

In my installation, AirPods Pro 2 successfully played music from the iPod nano after the firmware modification.

I also confirmed that all existing songs remained on the iPod.

The fix survives subsequent reboots because it is applied by the modified firmware at startup.

## 13. Reverting to stock firmware

If you want to remove the Bluetooth modification, use the stock firmware image and follow the upstream reverting instructions.

The general flashing procedure is:

1. Enter DFU mode.
2. Confirm `05ac:1234` appears in `lsusb`.
3. Run the stock firmware installation command documented by the upstream project.
4. Wait for the process to finish.
5. Verify that the iPod restarts.

The stock firmware image must be built from your own original IPSW.

A stock firmware reinstall is a recovery option, not a guarantee against every possible failure. If the iPod cannot enter DFU mode or communicate over USB, additional troubleshooting may be necessary.

## 14. Troubleshooting

| Symptom | What to check |
|---|---|
| iPod does not appear in `lsusb` | Cable, USB port, and device power |
| `05ac:1267` appears instead of `05ac:1234` | iPod is not in DFU mode |
| Repeated USB error `-71` | Cable or USB connection instability |
| Backup fails with device disconnected | Check cable and port; partial images are not complete backups |
| Installer displays USB errors but continues | Inspect the full output and wait for completion |
| Lightning cable screen remains visible | Check USB identification and safely disconnect after syncing |
| iPod reaches Home Screen but AirPods remain silent | Verify firmware installation and repeat pairing tests |

When troubleshooting, change one thing at a time and keep the complete terminal output.

Do not repeatedly flash firmware without understanding the previous failure.

## 15. Credits and acknowledgements

This guide would not exist without the work of the original developer and the wider iPod homebrew and reverse-engineering community.

### Primary project

**[kilo2071 — blueth4w](https://github.com/kilo2071/blueth4w)**

Author of the original Bluetooth firmware modification for the 2012 iPod nano 7th gen running firmware 1.0.4.

The project ports the A2DP timestamp correction to this firmware, makes the patch persistent across boots, and rebuilds the exploit carrier font from the device's own Helvetica.

The original developer also acknowledges the use of AI assistance (Claude) during development, alongside testing on their own hardware.

### Earlier research and technical foundations

- **[gabew100 — VitaBtFix](https://github.com/gabew100/VitaBtFix):** The PS Vita project that inspired investigation of the same A2DP RTP timestamp issue.
- **[CUB3D — ipod_sun](https://github.com/CUB3D/ipod_sun):** The iPod nano 7th gen CFF font exploit underlying the firmware modification.
- **[olievans123 — nano7-untethered](https://github.com/olievans123/nano7-untethered):** Firmware-repacking, payload, and carrier-font framework.
- **[freemyipod — wInd3x](https://github.com/freemyipod/wInd3x):** DFU exploit, decryptor, and flashing tools.
- **[Merquice — NanoBtFix](https://github.com/Merquice/NanoBtFix):** Independent, earlier publication of the same underlying issue for the 2015 nano firmware 1.1.2.

These projects and their respective authors retain credit for their original contributions. This guide does not claim authorship of their code, exploits, or firmware modifications.

### This guide's contribution

This repository contributes:

- A beginner-friendly Fedora 44 installation walkthrough.
- Documentation of a successful real-world installation.
- Testing on an iPod nano 7th gen A1446 running firmware 1.0.4.
- Confirmed audio playback using AirPods Pro 2nd gen.
- Practical observations about DFU mode, USB stability, backup failures, and installer output.
- Documentation intended to make the original project's work more accessible.

### Further reading

- [Original blueth4w repository](https://github.com/kilo2071/blueth4w)
- [Upstream README](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/README.md)
- [Upstream build instructions](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/docs/BUILDING.md)
- [How the Bluetooth patch works](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/docs/HOW_IT_WORKS.md)
- [Upstream build script](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/release/build.sh)
- [Upstream installation script](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/release/install.sh)

---

## Disclaimer and licensing

This is an independent documentation project. It is not affiliated with Apple or the original blueth4w developer.

Firmware modification is experimental and carries a risk of permanently damaging or rendering the iPod unusable. No guarantee of successful installation or recovery is provided.

No Apple firmware, patched firmware images, device backups, or third-party binaries are distributed here.

The upstream project's original code is licensed under MIT, with the documented third-party licensing exceptions. See its [LICENSE](https://github.com/kilo2071/blueth4w/blob/6cea8e1ff4e08ff93ccedfe2e851affee270d9cb/LICENSE).

This repository contains independent documentation. Its documentation license should be interpreted separately from the upstream software licenses.

**Happy listening, and long live the iPod nano!**
