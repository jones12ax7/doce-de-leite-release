# Doce de Leite

**English** · [Português](README.pt.md)

A Bluetooth MIDI foot controller for the **M-Vave BlackBox** guitar pedal (factory firmware or the
alternative **UltraRig** firmware), built on an ESP32, ESP32-C3 or ESP32-S3 board. Named after M-Vave's
*Chocolate* controller.

This page has the ready-to-install files: the firmware for the controller and the Android app.

**[Install the firmware](https://jones12ax7.github.io/doce-de-leite-release/)** ·
**[Download the Android app](https://github.com/jones12ax7/doce-de-leite-release/releases/latest/download/doce-de-leite.apk)** ·
[All files](https://github.com/jones12ax7/doce-de-leite-release/releases/latest)

Contents: [Features](#features) · [Install](#install) · [Update](#update) · [Hardware](#hardware) ·
[Using it](#using-it) · [Configuration file](#configuration-file) · [Problems](#problems) ·
[MIDI reference](#midi-reference) · [API](#api) · [License](#license)

## Features

**Buttons**

- **1 to 10 buttons with several gestures:** click, double click and hold on each button, plus click and hold on two neighbouring buttons pressed together (1+2, 2+3, ...).
- **Each gesture runs an action:** up to 8 messages (CC, preset, next/previous preset, wait and others). An action can also alternate between two lists, e.g. tuner on / tuner off.
- **Button groups (up to 8):** each group gives the buttons another set of actions. A gesture can have its own setting or be the same as in an earlier group, and a whole group can be copied from another. Two-button actions are the same in every group.
- **PC Auto:** a single action that picks the preset from the group and the button: group 1, button 1 = preset 1A; group 2, button 4 = preset 2D.
- **An LED per button (optional):** for each gesture the LED can turn on, stay on while the button is held, blink or follow an on/off action. The brightness is set per LED. With UltraRig, the LEDs of buttons 1 to 4 can follow the scene.

**Expression pedal (optional)**

- Sends a CC as it moves, with calibration in the app.
- Up to 8 profiles (e.g. Volume, Whammy, Wah), each with its CC and range, chosen automatically by preset.

**Display (optional)**

- Shows the preset, the scene or the button group. Presets can appear as `1A`…`8D` or as numbers.
- With UltraRig it also shows the current scene (1–4) and follows the changes made on the pedal itself.
- Battery icon, when the battery measurement is wired.

**Configuration**

- **Android app over Bluetooth:** configure and control at any time, with the controller still connected to the pedal.
- **Any phone, nothing to install:** the controller can create its own Wi-Fi network with the same configuration page.
- **Pins chosen on the screen:** number of buttons, GPIOs, LEDs, display, expression pedal and battery. Profiles fill in the pins of common boards.
- **Export and import** everything as a plain text file.
- In English and Portuguese.

## Install

**1. Firmware**

1. Open the [web installer](https://jones12ax7.github.io/doce-de-leite-release/) in **Chrome** or **Edge** on a computer.
2. Plug the board in with a USB **data** cable.
3. Click *Install* and choose the board's port. ESP32, ESP32-C3 and ESP32-S3 are detected automatically.

If the board had other firmware, accept erasing it.

**2. Android app** (optional, Android 8 or later): download
[`doce-de-leite.apk`](https://github.com/jones12ax7/doce-de-leite-release/releases/latest/download/doce-de-leite.apk)
on the phone and open it. Android will ask you to allow installing apps from that source.

**3. Pins:** in the *Hardware* tab, choose your board's profile or set the pins you used.

| File                        | For             |
|-----------------------------|-----------------|
| `doce-de-leite-esp32c3.bin` | ESP32-C3        |
| `doce-de-leite-esp32.bin`   | ESP32 (classic) |
| `doce-de-leite-esp32s3.bin` | ESP32-S3        |
| `doce-de-leite.apk`         | Android phone   |
| `SHA256SUMS.txt`            | File checksums  |

Each `.bin` can also be flashed at offset `0x0` with any ESP32 flasher, such as
[esptool-js](https://espressif.github.io/esptool-js/).

## Update

**The firmware and the app must be the same version.** When they differ, the app only shows how to update.

- **Firmware:** use the web installer again and leave the erase option **unticked**, so your configuration is kept.
- **App:** download the new APK and open it.

Exporting the configuration to a file before updating is a good precaution.

## Hardware

| Part                                                         | Wiring                                                                           |
|--------------------------------------------------------------|----------------------------------------------------------------------------------|
| ESP32, ESP32-C3 or ESP32-S3 board with 4 MB of flash or more |                                                                                  |
| 1 to 10 momentary foot switches                              | Between the GPIO and GND; the internal pull-ups are used                         |
| LEDs (optional, one per button)                              | GPIO → 220–470 Ω resistor → LED → GND                                            |
| I2C OLED (optional)                                          | 0.42" 72×40, 0.91" 128×32 or 0.96" 128×64 (SSD1306), or 1.3" 128×64 (SH1106)     |
| Expression pedal (optional)                                  | Wiper on an analog GPIO; one end on GND, the other on 3.3 V through about 3.3 kΩ |
| Battery measurement (optional)                               | Battery + → R1 → analog GPIO → R2 → GND, and 100 nF from the GPIO to GND         |

- **Pins:** the *Hardware* tab only offers GPIOs the chip can use and marks the delicate ones. Saving restarts the controller; the button actions are kept.
- **Buttons that put 3.3 V on the GPIO** are also accepted: tick *Active high*.
- **Pins without an internal pull-up** (GPIO 34–39 on the classic ESP32) need a 10 kΩ resistor to 3.3 V.
- **7-pin displays:** D0 is SCL and D1 is SDA; connect DC and CS to GND, and RST to 3.3 V or to the GPIO chosen in the tab.
- **Battery:** never connect it straight to a GPIO. 100 kΩ + 100 kΩ (divider 2.00) suits a 1-cell LiPo, and the divider can be calibrated with a multimeter.

### Board profiles

| Profile                         | Buttons (GPIO)             | LEDs (GPIO)                  | Display                          |
|---------------------------------|----------------------------|------------------------------|----------------------------------|
| ESP32-C3 + 0.42" OLED           | 0, 1, 2, 4, 7              | none                         | 72×40 (built in), SDA 5, SCL 6   |
| ESP32-C3 Super Mini + 1.3" OLED | 20, 9, 2, 8                | 0, 1, 4, 7                   | 1.3" 128×64 SH1106, SDA 5, SCL 6 |
| ESP32 DevKitC (38 pins)         | 32, 33, 25, 26, 27, 14     | 23, 19, 18, 17, 16, 4        | 128×64, SDA 21, SCL 22           |
| ESP32-S3 DevKitC-1              | 4, 5, 6, 7, 15, 16, 17, 18 | 1, 2, 42, 41, 40, 39, 47, 21 | 128×64, SDA 8, SCL 9             |

GPIOs are listed in button order. Changing any pin turns the profile into *Custom*.

Some GPIOs are read at power-up (e.g. 2, 8 and 9 on the ESP32-C3): don't hold a button on them while
powering on, and don't use one for the configuration mode button.

## Using it

1. Power on the controller. The display shows a Bluetooth symbol while it looks for the pedal.
2. It connects by itself to the BlackBox, or to a pedal with the standard Bluetooth MIDI service.
3. Once connected, the display shows the preset.

### Pairing with UltraRig

UltraRig only keeps paired controllers, at most two. The first time, hold **B+C** on the pedal, or use
*Settings › Connections › MIDI › Pair a controller* in the UltraRig editor. In the same MIDI settings,
turn on *Send preset and scene changes* so that the display follows the pedal.

### Configuring

- **With the Android app:** open it with Bluetooth on and allow *Nearby devices*. It finds the controller by itself. One phone at a time.
- **Over Wi-Fi:** hold **button 1** while powering on (another button can be chosen in *Hardware*). Connect the phone to the network **DoceDeLeite**, password **docedeleite**. The page opens by itself, or go to <http://192.168.4.1>. *Exit and restart* turns Wi-Fi off.

Both show the same tabs:

| Tab           | What it does                                                                                  |
|---------------|-----------------------------------------------------------------------------------------------|
| **Control**   | Changes presets and runs the button actions from the screen                                   |
| **Configure** | Action of each gesture, groups, expression profiles, display, MIDI channel, export and import |
| **Hardware**  | Board, buttons, LEDs, display, expression pedal and battery                                   |

*▶ Test* sends an action to the pedal without saving. *Save* applies the configuration right away.

### Factory configuration

| Button | Click          | Double click      | Hold                  |
|--------|----------------|-------------------|-----------------------|
| 1      | Tuner on/off   | Tap tempo         | Preset 0              |
| 2      | Previous preset|                   | Left footswitch, held |
| 3      | Next preset    |                   | Right footswitch, held|
| 4      | Delay on/off   | Reverb on/off     | Modulation on/off     |
| 5      | Left footswitch| Right footswitch  |                       |

Buttons 1+2: HOME key. Buttons 3+4: preset 10. These actions are meant for the BlackBox factory firmware;
with UltraRig, what each CC does depends on the pedal's MIDI map.

## Configuration file

*Configure › Export / import* saves everything to a text file that you can edit in any text editor:

```ini
[button 1 click]
name = Tuner
send = CC 28 127
send2 = CC 28 0
led = toggle

[combo 1+2]
name = Next group
send = GROUP+
```

- `send`: up to 8 messages separated by commas; `send2`: second list of an on/off action.
- `led`: `none`, `on`, `held`, `blink` or `toggle`.
- Common messages: `CC number value`, `PC number`, `PC+`, `PC-`, `PC AUTO`, `WAIT milliseconds`, `GROUP+`, `GROUP-`, `GROUP n`. The exported file lists the others.
- A button or combo of group 1 without a section does nothing.

Importing only fills in the page: review it and press *Save*. If the pins changed, also press *Save and
restart* in *Hardware*. An error in the file shows its line number.

## Problems

- **The installer shows no port:** use a USB data cable and close other programs using the port. Then hold the board's **BOOT** button while plugging in the cable and try again.
- **The app says an update is needed:** the firmware and the app are different versions; see [Update](#update).
- **The new app does not install over the old one:** if it was not installed from this page, uninstall it first. The configuration stays in the controller.
- **It connects to UltraRig and drops after a few seconds:** the controller is not paired; see [Pairing with UltraRig](#pairing-with-ultrarig).
- **It does not find the pedal:** turn off other Bluetooth controllers. The factory firmware accepts only one at a time and UltraRig accepts two.
- **The image on a 1.3" display is shifted:** choose the SH1106 type in *Hardware*.

## MIDI reference

BlackBox with the factory firmware:

| Message              | Function                                                                    |
|----------------------|-----------------------------------------------------------------------------|
| CC 0–5 (value 0)     | Toggle NS, AMP, MOD, DLY, REV, CAB                                          |
| CC 20 / 21 / 22 / 23 | HOME key / encoder key / left / right footswitch (127 = press, 0 = release) |
| CC 28                | Tuner (127 = on, 0 = off)                                                   |
| CC 40 / 41 / 42      | Tap tempo MOD / DLY / both                                                  |
| CC 48–53             | Effect type of each module (value = index)                                  |
| CC 54–89             | Effect parameters 0–35                                                      |
| PC 0–80              | Select preset                                                               |

With UltraRig, what each CC does depends on the MIDI map set in its editor. PC 0–31 select presets 1A–8D
and, by default, CC 69 with values 0–3 selects scenes 1–4.

## API

For those who want to control Doce de Leite from another program. In Wi-Fi mode the routes are at
`http://192.168.4.1`:

| Route                           | Description                                                                                    |
|---------------------------------|------------------------------------------------------------------------------------------------|
| `GET /status`                   | Version, pedal connection, preset, scene and group                                             |
| `GET /config`, `POST /config`   | Read; validate, apply and save the configuration (JSON)                                        |
| `POST /defaults`                | Restore the factory configuration                                                              |
| `POST /test`                    | Send a list of messages now, without saving (`{"list":[...]}`)                                 |
| `POST /trigger`                 | Run an action: `{"button":n,"gesture":"click"}` (`click`, `double` or `hold`) or `{"combo":n,"gesture":"click"}` (`click` or `hold`) |
| `POST /group`                   | Change the button group (`{"group":n}`)                                                        |
| `GET /hardware`, `POST /hardware` | Read the pins and options; save them and restart                                             |
| `POST /restart`                 | Restart in normal mode                                                                         |

The app uses the same routes over Bluetooth, in the service `d0ce0001-de1e-4c0d-b1e5-d0cede1e1700`: it
writes to `d0ce0002-…` and receives notifications from `d0ce0003-…`. The request is the text
`<id> <GET|POST> <route>\n<body>` and the reply is `<id> <HTTP code>\n<body>`, in packets of at most 512
bytes. Each packet starts with a control byte (`0x80` = last packet).

## License

Copyright (C) 2026 The Doce de Leite authors. All rights reserved.

From version 1.5 on, Doce de Leite is **free to use, closed source and without any warranty**: see
[`LICENSE`](LICENSE). In short, you may use it, share unmodified copies and sell controllers with it
installed, but not sell the software itself or distribute modified versions.

Versions up to 1.4 remain under the [GPL-3.0-or-later](LICENSE-1.4-and-earlier.txt). Third-party components keep
their own licenses: see [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt). The `relink-<chip>.zip` files of
each release are only for those who want to replace the LGPL libraries in the firmware.

Parts of this project were written with the help of AI (Claude, by Anthropic).
