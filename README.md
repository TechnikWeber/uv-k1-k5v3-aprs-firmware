## This fork: APRS messenger in your pocket

<p>
  <img src="https://img.shields.io/badge/status-beta-yellow" alt="status: beta">
  <a href="https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/releases"><img alt="Download" src="https://img.shields.io/github/v/release/TechnikWeber/uv-k1-k5v3-aprs-firmware?include_prereleases&label=download&color=2ea44f"></a>
  <a href="https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/TechnikWeber/uv-k1-k5v3-aprs-firmware/total?color=blue"></a>
  <a href="https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/TechnikWeber/uv-k1-k5v3-aprs-firmware?style=flat&color=yellow"></a>
  <img src="https://img.shields.io/badge/platform-UV--K1%20%7C%20UV--K5%20V3-blue" alt="platform: UV-K1 | UV-K5 V3">
  <a href="https://github.com/aprsorg/aprs-deviceid/issues/402"><img src="https://img.shields.io/badge/APRS%20tocall-APDLPW-green" alt="APRS tocall: APDLPW"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-green" alt="license: Apache-2.0"></a>
  <a href="https://discord.gg/M7bQbTjmQw"><img alt="Join TechnikWeber on Discord" src="https://img.shields.io/badge/Discord-TechnikWeber-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

<p>
  <a href="https://technikweber.github.io/uv-k1-k5v3-aprs-firmware/"><b>Flash from the browser</b></a> &nbsp;·&nbsp;
  <a href="App/messenger/QUICKSTART.md"><b>Quick start</b></a> &nbsp;·&nbsp;
  <a href="App/messenger/README.md"><b>User guide</b></a> &nbsp;·&nbsp;
  <a href="App/messenger/HOW_IT_WORKS.md"><b>How it works</b></a> &nbsp;·&nbsp;
  <a href="#going-back-to-f4hwn-fusion"><b>Back to Fusion</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/releases"><b>Releases</b></a>
</p>

Send and receive APRS text messages without a phone or a computer. The radio
listens for APRS in the background while it works as usual, acknowledges
messages for your callsign, beeps and keeps them in a mailbox. You read and
answer them later, typing on the number keys.

**Beta, tested live:** on 2026-11-07 two UV-K1 exchanged messages and acks on
the air, with dual watch and the default *APRS hold* of 100 ms; the one bug
found there (receiver noise kept the channel busy) is fixed. The v7 build
(v0.4.0-beta.1) has run on the radio for three days of daily use without a
problem. Please report what you find in the [issues](https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/issues).

### New: F4HWN Fusion v7 with its apps, plus APRS

Since v0.4.0-beta.1 this fork is built on **F4HWN Fusion v7** and keeps its
**overlay apps**: KISS TNC, APRS RX/TX/DIGI, SSTV, radiosondes, CW tools,
games and more. You give up almost nothing for the messenger: only the
spectrum analyser (the Spectrum3D app shows the band instead), the RF Log,
the QR codes and the logo screen saver are left out to make room. What you
gain is APRS messaging built into the firmware itself: unlike an app, it
keeps receiving in the background while you use the radio as usual, next to
your voice channel.

Using the apps:

1. **Install** them with [UV Studio](https://armel.github.io/uvstudio/): the
   radio switched on as usual (not in DFU mode) and connected by USB, then
   *Apps*: connect and pick the apps you want.
2. **Start** them on the radio: **F**, then **7** opens the app menu. The
   arrow keys (or the app's number) select, **MENU** starts, **EXIT** closes
   the menu. Most apps quit with EXIT.
3. While an app runs, **the messenger pauses** (no reception, no sending).
   It goes on by itself when you leave the app; a message sent to you
   meanwhile arrives with the sender's next retry.

**FM broadcast radio is an app now.** Up to v6.3 it was built into the
firmware; since v7 (on Fusion as here) it is the **Broadcast FM** app. Without
it, a side key set to FM does nothing (at most a double beep). Install
*Broadcast FM* in UV Studio under *Apps*, and the key starts the radio again;
**F**, **7** finds it in the app menu too. While it plays, the messenger
pauses, as with any app.

Room for **64 apps**, as on Fusion: they live in the external flash, not in
the MCU, and the messenger's own data takes none of their slots
([details](App/messenger/README.md#where-the-apps-live)).

**IP over the radio:** [AXLink TNC](https://github.com/TechnikWeber/AXLink-TNC), our KISS TNC app
with ACKMODE, is one of these apps. With [AXLink](https://github.com/TechnikWeber/AXLink) on
the PC it turns the radio into a network adapter: ping, browser, SSH, and a
chat that talks to this messenger. One radio now carries all three, in turns.
Step by step:
[IP over the radio with AXLink](App/messenger/README.md#ip-over-the-radio-with-axlink).

<p align="center">
  <img src="App/messenger/img/live_test.jpg" width="420"
       alt="Two UV-K1 side by side: the left one shows the chat with DL4PW-8, the right one the mailbox with a new message from DL4PW-7">
  <br><em>The live test on 2026-11-07: chat on one radio, new mail on the other.</em>
</p>

![The messages screens](App/messenger/screens.png)

- **Background reception:** the APRS decoder runs in the resident firmware
  (timer-triggered ADC with DMA), not as an overlay app; bursts stay silent and
  do not interrupt the FM radio.
- **Mailbox** in the external flash, kept across power-off; envelope icon and a
  short beep for new mail.
- **Standard APRS messaging:** automatic acks, retries until acknowledged,
  reply-acks, messages from the Internet through iGates.
- **Channels like Meshtastic:** broadcasts to everyone in your group (APRS
  group bulletins), optional public bulletins, a chat view per station or channel.
- **Lobby:** messages to `CQ`, `QST` and `ALL` (the group codes of Yaesu and
  Kenwood radios), and APRS-IS groups through ANSRVR (e.g. #APRSThursday).
- **Station list** of who was heard, to pick a recipient without typing.
- **Multi-tap text entry** on the number keys; asks for your callsign on first use.
- **Optional encryption** (ChaCha20 + SipHash) for bands where it is allowed;
  off by default, refused on amateur bands.
- **Position beacon** from a Maidenhead locator or a fixed position (or a status
  beacon), so maps show you and iGates know where to route your messages.
- **Voice and APRS together:** dual watch shares the receiver between your
  voice channel and APRS (*APRS hold* 100 ms by default, up to APRS only); a
  side key can switch the messenger on and off.

**Flash from the browser:** [technikweber.github.io/uv-k1-k5v3-aprs-firmware](https://technikweber.github.io/uv-k1-k5v3-aprs-firmware/)
(opens UV Studio with the latest build). Numbered builds with notes, the
checksum and the CHIRP driver: [releases](https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/releases).
Or build it yourself with `cmake --preset Messenger && cmake --build --preset Messenger`.
Quick start: [App/messenger/QUICKSTART.md](App/messenger/QUICKSTART.md).
How messages travel, with diagrams: [App/messenger/HOW_IT_WORKS.md](App/messenger/HOW_IT_WORKS.md).
User guide and keys: [App/messenger/README.md](App/messenger/README.md).
Design: [App/messenger/DESIGN.md](App/messenger/DESIGN.md). Open points:
[App/messenger/TODO.md](App/messenger/TODO.md).

**Keep the cable connected** after flashing until UV Studio has written the
firmware assets: on v7 the texts of the menus and of the messenger live in
the external flash, and until they are written the screen stays blank. The
restarted radio is a new USB device for the browser (the firmware's serial
port, USB name *PUYA CDC DEMO*): the first time in a browser, click *Select
the radio* under the steps and pick that port. If the asset step fails, click
*Install firmware assets* in the same UV Studio tab, with the radio on
normally; in a new tab, flash again. On Linux the user needs the `dialout`
group (`uucp` on Arch), or *Connect* in the port chooser does nothing.

CHIRP needs the driver of this fork ([chirp/](chirp/)) for the side-key
actions MESSAGES and APRS ON/OFF. All differences:
[Differences to F4HWN Fusion](App/messenger/README.md#differences-to-f4hwn-fusion).

### Your configuration with CHIRP

With the driver of this fork,
[`chirp/f4hwn.messenger.chirp.py`](chirp/f4hwn.messenger.chirp.py)
(*File → Load Module*):

- **Back up:** *Radio → Download From Radio*, then save the `.img`. It holds
  the channels, VFOs, scan lists and radio settings of the active
  configuration bank (`CFG M` unless `SetCfg` chose another), and a copy of
  the calibration.
- **Restore:** open the `.img`, then *Radio → Upload To Radio*. The driver
  writes the channels and settings only, never the calibration.
- **Another radio** (also on the Messenger edition): upload the same image
  there; that radio keeps its own calibration. Settings that belong to one
  radio come along, though: battery type, S-meter correction, the power-on
  message and the DTMF ID; check them afterwards. To copy only the channels,
  export them as CSV (*File → Export*) and import that into the other
  radio's image (*File → Import*); scan lists then need setting again.
- **Not in the image:** the messenger's setup (call and SSID, channel, path,
  beacon, key) and the mailbox, which live in the messenger's own flash
  region, and the installed apps. Set up the messenger on each radio; two
  radios with one callsign need different SSIDs anyway.

### Going back to F4HWN Fusion

1. Back up the configuration with CHIRP, as above. Flashing keeps it; the
   backup is for safety.
2. In UV Studio, *Flash Firmware*: put the radio into DFU mode, pick
   **F4HWN Fusion** from the catalog and flash it like this edition, with the
   cable connected until the assets are written.
3. Channels, settings and the installed apps stay, and so does the
   calibration: Fusion v7.0.0 has the same memory layout. Side keys set to
   MESSAGES or APRS ON/OFF fall back to the key's default (F1 short MONITOR,
   F2 short SCAN, the others NONE), as Fusion does not know these actions. A
   Fusion newer than v7.0.0 also makes the usual changes of an F4HWN update
   at its first start (key and menu lock off, for example).
4. In CHIRP use the F4HWN driver of that Fusion release again. It opens
   images saved with this fork's driver; MESSAGES and APRS ON/OFF show as
   NONE.

The messenger's setup and mailbox stay in their flash region, which Fusion
v7 does not use: flash the Messenger edition again later and they are back.
Multiboot can also keep Fusion in a user slot next to this edition; such a
slot starts with its own configuration bank (`CFG 1` to `CFG 4`, see
[Multiboot and Multiconfig](#multiboot-and-multiconfig) below). Back to the
stock Quansheng firmware: restore the calibration first, see
[Calibration and going back](App/messenger/README.md#calibration-and-going-back).

Everything has host tests (`App/messenger/test/run.sh`, run by the CI); the
short check on the radio is in [BENCH.md](App/messenger/BENCH.md). Transmitting APRS needs an amateur radio licence.
The messenger sends the APRS device identifier (tocall) `APDLPW`,
[assigned](https://github.com/aprsorg/aprs-deviceid/issues/402) to this
firmware (UV-K1/K5 V3 APRS Messenger), so APRS sites such as aprs.fi show
the device. It marks only the messenger's own frames: the F4HWN APRS TX app
sends `APZK5`, with the KISS TNC app the client (e.g. APRSdroid) sets its
own, and APRS DIGI passes frames on unchanged.
Branch `messenger` holds this work; `main` follows the upstream
[F4HWN Fusion firmware](https://github.com/armel/uv-k1-k5v3-firmware-custom).

Everything below is the upstream README.

---

# Stats

![Alt](https://repobeats.axiom.co/api/embed/ecdd86aa536b716f088339a0c5ee734558f78c28.svg "Repobeats analytics image")

# F4HWN firmware port for the UV-K1 and UV-K5 V3 using the PY32F071 MCU

This repository is a fork of the [F4HWN custom firmware](https://github.com/armel/uv-k5-firmware-custom), who was a fork of [Egzumer custom firmware](https://github.com/egzumer/uv-k5-firmware-custom). It extends the work done for the UV-K5 V1, based on the DP32G030 MCU, and adapts it to the newer UV-K1 and UV-K5 V3 built around the PY32F071 MCU. It is the result of the joint work of [@muzkr](https://github.com/muzkr) and [@armel](https://github.com/armel).

A big thanks to DualTachyon, who paved the way by releasing the very first open-source [firmware](https://github.com/DualTachyon/uv-k5-firmware) for the UV-K5 V1. None of this would have been possible without that initial work !

# A note for developers who intend to fork this project

This firmware is distributed under the Apache 2.0 License, carrying forward the original copyright of DualTachyon, whose work laid the foundation for the UV-K5 open-source ecosystem.
If you create a fork or a derived version, **we strongly encourage you to keep your work open source**.

Keeping your fork open:

- aligns with the intent and spirit of the Apache 2.0 License
- supports the amateur-radio and embedded-development community
- avoids unnecessary fragmentation
- allows others to study, audit and improve the firmware

It is also very much in line with the **ham spirit**: sharing knowledge, experimenting together and helping each other, rather than closing things off or claiming them as your own.

Maintaining an open-source fork is the best way to help build a healthy and sustainable ecosystem for everyone.

> [!WARNING]
> EN - THIS FIRMWARE HAS NO REAL BRAIN. PLEASE USE YOUR OWN. Use this firmware at your own risk (entirely). There is absolutely no guarantee that it will work in any way shape or form on your radio(s), it may even brick your radio(s), in which case, you'd need to buy another radio.
Anyway, have fun.
>
> _FR - CE FIRMWARE N'A PAS DE VÉRITABLE CERVEAU. VEUILLEZ UTILISER LE VÔTRE. Utilisez ce firmware à vos risques et périls. Il n'y a absolument aucune garantie qu'il fonctionnera d'une manière ou d'une autre sur votre (vos) radio(s), il peut même bousiller votre (vos) radio(s), dans ce cas, vous devrez acheter une autre radio. Quoi qu'il en soit, amusez-vous bien._

> [!NOTE]
> EN - About CHIRP, as with many other firmwares, you need to use a dedicated driver. The matching CHIRP driver is now bundled with each release of this repository, so you can download the firmware and its driver together from the [Releases page](https://github.com/armel/uv-k1-k5v3-firmware-custom/releases).
>
> _FR - A propos de CHIRP, comme pour beaucoup d'autres firmwares, vous devez utiliser un pilote dédié. Le driver CHIRP correspondant est désormais fourni avec chaque release de ce dépôt, ce qui permet de récupérer ensemble le firmware et son pilote depuis la page des [Releases](https://github.com/armel/uv-k1-k5v3-firmware-custom/releases)._

> [!CAUTION]
> EN - I recommend backing up your calibration data with [UV Studio](https://armel.github.io/uvstudio/#dump-calib) immediately after flashing this firmware. It is a good habit to adopt.
>
> _FR - Je recommande de sauvegarder vos données de calibration avec [UV Studio](https://armel.github.io/uvstudio/#dump-calib) juste après avoir flashé ce firmware. C'est un bon réflexe à adopter._

# Donations

Special thanks to Jean-Cyrille F6IWW (3 times), Fabrice 14RC123, Olivier 14RC206, Frédéric F4ESO, Stéphane F5LGW (2 times), Jorge Ornelas (4 times), Laurent F4AXK, Christophe Morel, Clayton W0LED, Pierre Antoine F6FWB, Jean-Claude 14FRS3306, Thierry F4GVO, Eric F1NOU, PricelessToolkit, Ady M6NYJ, Tom McGovern (4 times), Joseph Roth, Pierre-Yves Colin, Frank DJ7FG, Marcel Testaz, Brian Frobisher, Paolo Bussola, Dirk DL8DF, Levente Szőke (2 times), Bernard-Michel Herrera, Jérôme Saintespes, Paul Davies, RS (3 times), Johan F4WAT, Robert Wörle, Rafael Sundorf, Paul Harker, Peter Fintl, Pascal F4ICR (2 times), Mike DL2MF (3 times), Eric KI1C / F4WFS (3 times), Phil G0ELM, Jérôme Lambert, Eliot Vedel, Alfonso EA7KDF, Jean-François F1EVM, Robert DC1RDB (2 times), Ian KE2CHJ, Daryl VK3AWA, Roberto Brunelli, Robert Boardman, Stephen Oliver, Nicolas F4INE, William Bruno, Daniel OK2VLK, Tayler Chew, Peter DL7RFP, Philippe Kopp, Rune LA6YMA, Jeremy Luna, Steef Wagenaar (2 times), Zhuo BG7SGA, Jamie M0JLB, Antoine LIBERT, Vince K0DKR, Julia DF7JA, Ken 2E0UMK, Victor TI2SYS, Tobi DG9LAY, Deaglan K4DFQ, Catherine PALMER, Brian WA6JFK, Stéphane Hintzy, Roger F1HCN, Marcin Kusaj, Flavio Cottarelli, Bob N1MLZ, Carlos EA1IJ, Brian M7YLF, Giuseppe IT9LLH, 邓 月, Jon M1JRH, Antonios Chouchoumis, Cédric Thomas, Justin White, Gordon Campbell, Per Georg Fostad, Edward Phillips, Peter Kintscher, Jerome Lambert, Andy G0FTD (2 times), Yannig F4IUJ, Alessandro IW6OTU and Frederick Volk for their [donations](https://www.paypal.com/paypalme/F4HWN). That’s so kind of them. Thanks so much 🙏🏻

## Table of Contents

* [Main features and improvements from F4HWN](#main-features-and-improvements-from-f4hwn)
* [Main Features from Egzumer](#main-features-from-egzumer)
* [Manual](#manual)
* [Compiling and Building from Docker](#compiling-and-Building-from-docker)
* [Flashing the Firmware with UV Studio](#flashing-the-firmware-with-uv-studio)
* [Credits](#credits)
* [Other sources of information](#other-sources-of-information)
* [License](#license)

## Main features and improvements from F4HWN

### Fusion edition

Fusion is the generic reference edition for the UV-K1 and UV-K5 V3. It is intended
for everyday use and is the base inherited by the specialized editions. It includes:

- Fagci's spectrum analyzer,
- broadcast FM radio and VOX,
- [UV Studio](https://armel.github.io/uvstudio/) with integrated K5Viewer screen mirroring, screenshots and remote keyboard control,
- advanced RX audio profiles and Audio Scope,
- automatic RX/TX activity logging with RF Log,
- Full Watch across VFO A, VFO B and up to two priority channels,
- Multiboot with one protected Main backup and four user firmware slots,
- independent Multiconfig banks, switchable at runtime through `SetCfg`.

Fusion also includes the overlay-apps platform: applications are loaded from
external Flash and run in a 4 KiB RAM overlay. The additional presets are:

- **Service**, which adds AirCopy, BEAM and external-Flash service operations.
- **Custom**, a manually configured build based directly on the hidden technical default.

### Multiboot and Multiconfig

Multiboot uses the radio's external Flash to keep one automatically maintained
**Main** firmware backup and four additional firmware slots. Each image is
validated before it is restored to internal Flash, and the selector displays
the edition and version stored in every valid slot.

To open the Multiboot selector, power off the radio, hold `MENU`, power it on,
then release the key when the selector appears. Use `UP` and `DOWN` to choose a
slot, `MENU` to restore it and `EXIT` to leave without making changes.

> [!CAUTION]
> Never power off the radio while a firmware slot is being restored.

Multiconfig provides one independent configuration bank for Main and for each
of the four user slots. A bank contains the memory channels and names, VFO
settings, scan lists, radio settings and edition-specific settings. By default,
each firmware slot uses the bank with the same number.

The `SetCfg` menu can select and apply another bank immediately, without
restarting the radio or changing firmware. The status bar shows the active bank
as `CFG M` or `CFG 1` to `CFG 4`, so several operating configurations can be
used with the same firmware and compatible configurations can be shared across
editions.

A `SetCfg` override survives normal power cycles. It does not permanently
redefine the default configuration bank of a firmware slot: selecting a
firmware through Multiboot always restores the natural association between the
selected slot and its bank (`Main` to `CFG M`, or slot `N` to `CFG N`). Select
another bank with `SetCfg` again after switching firmware if required.

### Full Watch

Full Watch extends the normal dual-watch cycle to monitor:

- VFO A,
- VFO B,
- priority channel 1,
- priority channel 2.

The priority channels come from the existing scan-list priority settings.
Duplicates, invalid entries and channels already loaded in VFO A or B are
ignored automatically.

The `RxMode` menu provides two Full Watch modes:

- `FULL RX / RESPOND` replies on the channel that opened the squelch,
- `MAIN TX / FULL RX` always transmits on the selected main VFO.

Animated chevrons show the background watch cycle while the normal VFO display
remains available for navigation and operation.

### Overlay applications and APRS

In the Apps menu, use `UP` / `DOWN` or type the displayed slot number to select
an installed app, then press `MENU` to run it. A digit selects its slot
immediately. A second digit entered in less than one second first tries the
two-digit slot (for example, `1` then `2` selects `12`); if it is not installed,
the second digit is tried on its own. Uninstalled slots leave the selection
unchanged. Even if slot `01` is empty, `1` then `2` can still select `12`.
A successful pair completes the number; a non-digit key or a one-second pause
starts a new number. `*` toggles app size / version, and `EXIT` closes the menu.

If the radio is switched off while an app is running, it starts again in that
app at the next power-on, with the settings the app had saved, as if launched
from the Apps menu: `EXIT` then comes back to the menu. A setting reaches the
flash at most 2 seconds after its key, so one changed just before switching
off can be lost. Each run of an app has room for at least 25 of these saves
(4 in APRS Edit and CW Mem Edit, which write the large settings of another
app); past that, the run's later changes are kept only when
leaving with `EXIT`, and switching off resumes on the last one saved. To start on the
main screen instead, hold `EXIT` while switching the radio on. A newly flashed
firmware always starts on the main screen, so that UV Studio can write its
assets.

Fusion can store up to 64 applications from the current collection of 44 in
external Flash. Each app is loaded into a dedicated 4 KiB RAM overlay only
while it is running, while larger read-only assets such as text, fonts, bitmaps
and lookup tables remain in external Flash.

The current app collection includes:

- radio tools: Broadcast FM, Fox Hunt, Beacon, Beam, Signal Finder, Spectrum3D
  and ToneCall,
- digital and signal apps: ACARS RX, AIS RX, ATIS RX, ATIS DSC RX, APRS RX,
  APRS TX, APRS Edit, APRS DIGI, KISS TNC, CW Decode, CW Keyer, CW Mem,
  CW Mem Edit, CW Trainer, CW USB, SSTV, POCSAG RX, Sonde M10, Sonde M20, Sonde RS41, GeoNav, EPIRB 406 and Scan 406,
- tools and diagnostics: ChannelBook, AF Scope, AF Spectro, QR Map, Resistor,
  System Info and Flash Map,
- games and demos: Breakout, Cube3D, Hell Maze, Minesweeper, Plasma, Rapid Roll,
  Snake, Sokoban, Space Impact and Tetris.

APRS RX receives AX.25 UI frames using Bell 202 AFSK at 1200 baud, displays
common position formats and Mic-E data, and keeps a five-frame history. APRS TX
uses an editable callsign (with boot-message fallback) and transmits a position beacon; its companion
APRS Edit app edits the callsign, SSID, digipeater path, position, symbol and
89-character comment.
GeoNav reuses that APRS position as the home QTH and shows the bearing and
distance to a position handed off by the RS41, M10 or M20 radiosonde app.
APRS DIGI is a deliberately limited `WIDE1-1` fill-in digipeater with
path-independent duplicate suppression and channel-busy protection.
KISS TNC makes the radio the TNC of APRSdroid (or any KISS client) over the
USB-C cable: the phone runs the APRS application, the radio demodulates and
transmits.

ChannelBook is a visual browser for the active Multiconfig memory bank. It groups
channels by scan list, alphanumeric directory (`0-9`, `ABC` ... `WXYZ`, plus
`NO NAME`) or 100-memory number ranges, provides direct memory-number access,
and applies the selected channel to the current VFO with `MENU`. It resumes at
the same directory, group and index/content level on the next launch.

ACARS RX receives the 2400 bit/s AM-MSK aircraft data link, checks odd parity
and CRC, and keeps a three-message history with aircraft address, flight ID,
label and printable message text.
AIS RX samples the raw discriminator at 38.4 kHz, validates HDLC frames and
shows Class A/B position and static reports from AIS1 or AIS2, one channel at a
time. Its Flipper Zero bench vectors stay on 433.650 MHz.

AF Scope and AF Spectro are one instrument for the demodulated RX audio, split
in two apps that hand off to each other with `MENU`: AF Scope is an
oscilloscope (frequency counter, peak detect, persistence) and a tuner (the
frequency of a steady tone against the nearest known tone); AF Spectro shows
the spectrum and a sonogram, the two main peaks and the level difference
between two tones (DTMF, FSK, Bell 202...). Both work in FM, AM and USB.

> [!IMPORTANT]
> Overlay apps, including APRS RX, APRS TX and APRS DIGI, are experimental parts of
> Fusion. Use the app files supplied with the same firmware release so their ABI
> and required capabilities match the installed firmware.

To write your own app and share it through UV Studio's Community tab, see
[Writing an overlay app](https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Writing-an-overlay-app) in the Wiki.

> [!CAUTION]
> Transmitting apps must only be used on frequencies, power levels and modes
> permitted by your licence and local regulations.

### Radio and signal handling

- Reworked output-power levels:
  - `Low 1`: below approximately 20 mW,
  - `Low 2`: approximately 125 mW,
  - `Low 3`: approximately 250 mW,
  - `Low 4`: approximately 500 mW,
  - `Low 5`: approximately 1 W,
  - `Mid`: approximately 2 W,
  - `High`: approximately 5 W,
  - `User`: configurable through `SetPwr`.
- S-meter calibrated according to the [IARU Region 1 recommendation for VHF/UHF](https://hamwaves.com/decibel/en/):
  - fixed S0 to S9+ values replace the former EEPROM S-meter thresholds,
  - Classic and Tiny display styles are available.
- Configurable 12.5 kHz or 6.25 kHz narrow-FM bandwidth.
- Per-channel TX lock.
- Adjustable RX audio volume.
- Advanced RX audio profiles for FM and AM reception.
- Regional frequency-lock profiles for amateur bands, PMR446, FRS, GMRS and MURS.
- Support for 1600, 2200 and 3500 mAh battery profiles.

### Spectrum analyzer

- Channel names displayed in the spectrum view.
- Persistent spectrum settings.
- Faster and smoother spectrum rendering.
- Improved behavior when freezing the spectrum or disconnecting USB-C.
- Spectrum analyzer state can be restored automatically at startup.

### Scanning

- Support for up to 24 named scan lists + 1 mixed list.
- Each memory channel can be assigned to:
  - `OFF`,
  - one scan list from `01` to `24`,
  - `ALL`.
- The `ALL` list scans every channel except those assigned to `OFF`.
- The `MIX` list combines any selected subset of the 24 named lists into one
  scan set.
- Automatic selection of the next valid list when the requested list is empty.
- Direct scan-list selection while scanning:
  - `00` selects `ALL`,
  - `01` to `24` select the corresponding list,
  - `25` selects `MIX`.
- Long press on `MENU` while scanning to exclude the current memory channel.
- Up to 64 frequency exclusions.
- Very fast scanning mode, reaching approximately 150 frequencies per second.
- Scan progress, RSSI and detected CTCSS/DCS information.
- Configurable scan resume behavior.
- Scan state can be restored automatically at startup.

### User interface

- Improved VFO screen with:
  - Classic and Tiny S-meter styles,
  - Classic and Tiny frequency-information layouts,
  - `MAIN ONLY`, `DUAL`, `FULL` and `CROSS` display modes,
  - RX activity indication on the active VFO,
  - optional RX LED blinking,
  - squelch, monitor, step and CTCSS/DCS information,
  - last-RX indication,
  - RX and TX timers.
- Improved status bar with updated fonts and icons.
- Menu index remains visible while editing an entry.
- Improved frequency and memory-channel input.
- Improved audio-level display.
- AirCopy progress percentage and gauge.
- Smooth backlight fading.
- Manual backlight controls for quickly switching between minimum and maximum brightness.
- Configurable contrast and inverted-display mode.
- Configurable navigation layout for the different radio models.
- Improved power-on message and optional startup logo.
- System-information pages for:
  - firmware version and build information,
  - battery information,
  - Flash and SRAM usage,
  - project and documentation QR codes.

### Audio and transmission controls

- Classic and OnePush PTT modes.
- Configurable timeout-timer alerts:
  - disabled,
  - sound,
  - visual,
  - sound and visual.
- Configurable end-of-transmission alerts using the same modes.
- Audio Scope during RX and TX.
- Improved Audio Scope behavior with OnePush PTT, DTMF and the 1750 Hz tone.
- Configurable automatic deep-sleep timeout.
- Quick actions for:
  - RX mode,
  - main-VFO-only display,
  - PTT,
  - wide/narrow bandwidth,
  - 1750 Hz tone,
  - mute,
  - RX audio profile,
  - maximum power,
  - offset removal.

### Fox Hunt and Beacon

- Dedicated Fox Hunt receiver with:
  - calibrated S-meter display,
  - scrolling signal-history graph,
  - peak, minimum and trend indicators,
  - selectable RF attenuation,
  - silent, Geiger-style and received-audio modes,
  - long-press `F` keypad lock (attenuation stays adjustable with the arrow keys).
- Independent Morse Beacon transmitter with:
  - `MOE`, `MOI`, `MOS`, `MOH`, `MO5` and `MO` identifiers,
  - optional callsign identification,
  - configurable TX and idle periods,
  - live TX and idle countdowns,
  - a safe `READY` screen where only `MENU` starts the cycle; `PTT` is ignored
    to reject spurious events caused by dual-jack cable or UART activity,
  - persisted Beacon settings,
  - interactive control during transmission,
  - shared long-press `F` keypad lock,
  - TX-lock, modulation and battery-safety checks.
- Fox Hunt and Beacon screens are mirrored to UV Studio's integrated K5Viewer.

### RF Log

- Automatic logging of RX and TX activity when RF Log is enabled.
- Logs stored in the radio's external Flash memory.
- Recorded information includes:
  - RX or TX direction,
  - frequency and channel,
  - channel name,
  - activity duration,
  - S-meter level,
  - battery voltage.
- On-radio history with RX/TX filtering and detailed views.
- Live RF Log dashboard and history access through UV Studio.

### Connectivity and data transfer

- Live screen streaming to [UV Studio](https://armel.github.io/uvstudio/) over a USB serial connection.
- Screenshot capture and download.
- Remote keyboard control through the integrated K5Viewer.
- Automatic reconnection after a USB disconnect.
- RF Log monitoring, analytics and CSV export.
- Firmware flashing, calibration backup and restore, and boot-logo management from the same interface.
- BEAM transfer of complete channel settings between compatible radios.

#### AirCopy (Service edition)

AirCopy can transfer one 128-channel bank, the radio settings, or all memory
banks and settings in one operation. Version 6.1 adds a stop-and-wait protocol
with acknowledgements in both directions:

- the receiver acknowledges CRC32 comparison frames and every stored data frame,
- a missing acknowledgement automatically triggers a retry, up to three times,
- invalid, out-of-sequence or mismatched selections are rejected instead of
  being applied silently,
- the progress screen reports retries or receive errors and distinguishes
  blocks that were already identical from blocks that were copied.

Before sending data, the two radios compare CRC32 values in groups of up to 24
blocks. The receiver returns a difference bitmap, so only blocks whose contents
differ are transmitted. Each radio data frame can carry up to three consecutive
64-byte blocks, approximately doubling over-the-air throughput compared with
the previous one-block framing.

Transfer also supports direct radio-to-radio cable cloning over UART at 460800
baud. Press `*` in AirCopy to switch between `AIR COPY` and `CABLE COPY`; use
`UP` and `DOWN` to select a memory bank, `Settings` or `All (Mem+Set)`, then
`MENU` on the sender and `EXIT` on the receiver.

Cable mode additionally provides `Flash 2M`, which clones the complete 2 MiB
external Flash. Sectors are compared by CRC32 and only different sectors are
written. The device-specific calibration sector is never copied or erased, and
the receiving radio must be restarted after a successful Flash clone.

> [!IMPORTANT]
> The new AirCopy wire format is not compatible with earlier versions. Both
> radios must run the same firmware version.

### Settings and controls

- New or extended menu entries:
  - `SetPwr`: configurable User output power,
  - `SetPTT`: Classic or OnePush PTT,
  - `SetTOT`: timeout-timer alert,
  - `SetEOT`: end-of-transmission alert,
  - `SetCtr`: display contrast,
  - `SetInv`: inverted display,
  - `SetLck`: keypad or keypad-and-PTT lock,
  - `SetMet`: S-meter style,
  - `SetGUI`: VFO information style,
  - `SetRxA`: RX audio profile,
  - `SetRxG`: RX audio noise gate (ON mutes the hiss between words, OFF keeps very weak modulation audible; always ON while the RX compander is active),
  - `SetTmr`: RX and TX timers,
  - `SetOff`: automatic deep-sleep delay,
  - `SetNFM`: narrow-FM bandwidth,
  - `SetVol`: RX audio volume,
  - `SetScn`: scan mode,
  - `SetNav`: radio-specific navigation layout,
  - `SetCfg`: apply another Multiconfig bank without restarting.
- Improved `PonMsg`, `BackLt`, `TxTOut`, `ScnRev` and `KeyLck` menus.
- Full VFO state restoration with a long press on `EXIT`.
- Squelch changes made with `F + UP` or `F + DOWN` are persisted.

### Keyboard shortcuts and assignable actions

- `F + UP` or `F + DOWN`: adjust the squelch level.
- `F + F1` or `F + F2`: adjust the frequency step.
- `F + 8`: temporarily switch the backlight between minimum and maximum brightness.
- `F + 9`: return to the configured backlight strategy.
- Configurable short- and long-press actions include:
  - RX mode,
  - main-VFO-only display,
  - virtual PTT,
  - wide/narrow bandwidth,
  - 1750 Hz tone,
  - mute,
  - RX audio profile,
  - maximum power,
  - offset removal,
  - BEAM,
  - RF Log,
  - Fox Hunt,
  - Beacon,
  - ToneCall (launches the ToneCall overlay app).

### Reliability and optimization

- Improved squelch and S-meter behavior.
- Fixed DTMF overlay issues.
- Fixed scan-range limits.
- Cleaner startup display.
- Removed PWM-related audio noise.
- Improved serial and K5Viewer key handling.
- Improved VFO persistence and restoration.
- Extensive code refactoring and memory optimization.
- DTMF calling and the scrambler remain disabled in Fusion.
- Legacy AM Fix support has been removed.

## Main features from Egzumer:
* many of OneOfEleven mods:
   * long press buttons functions replicating F+ action
   * fast scanning
   * channel name editing in the menu
   * channel name + frequency display option
   * shortcut for scan-list assignment (long press `5 NOAA`)
   * scan-list toggle (long press `* Scan` while scanning)
   * configurable button function selectable from menu
   * battery percentage/voltage on status bar, selectable from menu
   * longer backlight times
   * mic bar
   * RSSI s-meter
   * more frequency steps
   * squelch more sensitive
* fagci spectrum analyzer (**F+5** to turn on)
* some other mods introduced by me:
   * SSB demodulation (adopted from fagci)
   * backlight dimming
   * battery voltage calibration from menu
   * better battery percentage calculation, selectable for 1600mAh or 2200mAh
   * more configurable button functions
   * long press MENU as another configurable button
   * better DCS/CTCSS scanning in the menu (`* SCAN` while in RX DCS/CTCSS menu item)
   * Piotr022 style s-meter
   * restore initial freq/channel when scanning stopped with EXIT, remember last found transmission with MENU button
   * reordered and renamed menu entries
   * LCD interference crash fix
   * many others...

 ## Manual

Up to date manual is available in the [Wiki section](https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki)

## Radio performance

Please note that the Quansheng UV-Kx radios are not professional quality transceivers, their
performance is strictly limited. The RX front end has no track-tuned band pass filtering
at all, and so are wide band/wide open to any and all signals over a large frequency range.

Using the radio in high intensity RF environments will most likely make reception difficult,
especially in AM mode. The receiver simply does not have a great dynamic range, so stronger
signals can easily cause distortion, desensitization and poor AM audio.
This is fundamentally a hardware limitation: firmware can improve behavior at the margins, but
it cannot overcome the front-end design of the radio.
In practice, AM reception will degrade first and most severely, while FM reception is generally
more tolerant and should remain more usable.

But, they are nice toys for the price, fun to play with.

## Compiling and Building from Docker

This project provides a Docker-based build system for the UV-K1 and UV-K5 V3.
Everything is handled through the `compile-firmware.sh` helper script. Fusion is
the default generic preset, while specialized builds are generated in their own
`build/<Preset>` directories.

### Prerequisites

- Docker installed on your system
- Bash environment (Linux, macOS, WSL, Git Bash on Windows)

### Build Script Overview

The script `compile-firmware.sh`:

1. Builds the Docker image (`uvk1-uvk5v3`) if it does not already exist.
2. Configures the selected preset with `cmake --fresh`.
3. Builds the firmware and outputs matching `.elf`, `.bin` and `.hex` files.
4. Displays Flash and RAM usage; `All` keeps the individual build logs quiet.

### Usage

```bash
./compile-firmware.sh [Preset] [extra CMake options]
```

The default preset is **Fusion**. Available presets are:

- **Custom**
- **Fusion**
- **Service**
- **All** (Fusion and Service)

Examples:

```bash
./compile-firmware.sh
./compile-firmware.sh Fusion
./compile-firmware.sh Service
./compile-firmware.sh All
```

### Passing Additional CMake Options

You can pass extra configuration options after the preset name.  
These are forwarded directly to `cmake --preset` inside the container.

Examples:

```bash
./compile-firmware.sh Service -DENABLE_VOX=OFF
./compile-firmware.sh Fusion -DENABLE_FEAT_F4HWN_GAME=ON
./compile-firmware.sh Fusion -DSQL_TONE=600
```

To prepare the rolling development firmware:

```bash
./compile-firmware.sh Fusion -DDEV=ON
```

This keeps the regular build output in `build/Fusion` and also updates
`archive/f4hwn.fusion.development.bin`. The development build is identified as
`DEV` in the firmware information screen. Publishing the updated archive file
remains an explicit Git operation.

### Notes

- The first run may take a few minutes while Docker builds the base image.
- Each build runs inside Docker, so your host environment remains clean.

## Flashing the Firmware with UV Studio

You can flash the UV-K5 V3 and UV-K1 directly from your web browser using the Web Serial-based [UV Studio](https://armel.github.io/uvstudio/).

UV Studio combines firmware flashing, calibration maintenance, boot-logo management, K5Viewer and RF Log in a single interface. It requires no application installation, server or account. Use a desktop browser with Web Serial support, such as Chrome, Brave, Edge, Opera or Firefox 151+.

## Steps to flash the firmware

- Open the [Flash Firmware](https://armel.github.io/uvstudio/#flash) view in UV Studio.
- Connect your radio to your computer using a compatible USB programming cable (USB-C or Baofeng/Kenwood like double jack USB cable).
- Make sure your radio is in **DFU mode (flash mode)**.
- Select an official F4HWN Fusion release from the catalog or load a local `.bin` firmware file.
- Click on `Flash Firmware`, then select the serial port associated with your radio.
- The progress bar will guide you through the flashing steps.

Once finished, your radio restarts with the new firmware.

## Steps to dump or restore calibration data

[UV Studio](https://armel.github.io/uvstudio/) can also dump and restore calibration data, which is highly recommended. It is best to create a dump immediately after installing the F4HWN firmware, and to restore it before installing another firmware or returning to the stock firmware.

### Dump

- Open the [Dump Calibration](https://armel.github.io/uvstudio/#dump-calib) view in UV Studio.
- Power on your radio in **normal mode**.
- Click `Dump Calibration Data`.

When the process is complete, click `Download calibration.dat` to save the file to your computer.

> [!NOTE]
> A good practice is to rename your calibration file using the serial number of your radio, which you can find on the label on the back of the device once you remove the battery. This helps avoid mixing up calibration files when you own multiple units.

### Restore

- Open the [Restore Calibration](https://armel.github.io/uvstudio/#restore-calib) view in UV Studio.
- Power on your radio in **normal mode**.
- Select your `calibration.dat` file on your computer.

Click `Restore Calibration Data` and wait until the process fully completes.

## Other sources of information

- [k1-teardown](https://github.com/armel/k1-teardown) 

## Credits

Many thanks to various people:

* [Muzkr](https://github.com/muzkr)
* [Mrkusypl](https://github.com/mrkusypl)
* [Andrej](https://github.com/Tunas1337)
* [Egzumer](https://github.com/egzumer)
* [OneOfEleven](https://github.com/OneOfEleven)
* [DualTachyon](https://github.com/DualTachyon)
* [Mikhail](https://github.com/fagci)
* [Manuel](https://github.com/manujedi)
* @wagner
* @Lohtse Shar
* [@Matoz](https://github.com/spm81)
* @Davide
* @Ismo OH2FTG
* [OneOfEleven](https://github.com/OneOfEleven)
* @d1ced95
* and others I forget

## License

Copyright 2023 Dual Tachyon
https://github.com/DualTachyon

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

The M5Stack companion apps in `tools/m5stack/` (Tab5 and Cardputer K1Viewer)
are not covered by this license: they are distributed under the GNU General
Public License version 3 or later. See the `LICENSE` file in each of their
folders.
