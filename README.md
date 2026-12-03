# Doce de Leite

Ready-to-install files of **Doce de Leite**, a Bluetooth MIDI foot controller for the M-Vave BlackBox
pedal (factory firmware or UltraRig) built on an ESP32, ESP32-C3 or ESP32-S3 board.
Arquivos prontos para instalar do **Doce de Leite**, controlador MIDI Bluetooth de pé para a pedaleira
M-Vave BlackBox (firmware de fábrica ou UltraRig), feito com uma placa ESP32, ESP32-C3 ou ESP32-S3.

## Install / Instalar

**Firmware:** open the [web installer](https://jones12ax7.github.io/doce-de-leite-release/) in Chrome or
Edge on a computer, plug the board in by USB and click *Install*. / Abra o
[instalador](https://jones12ax7.github.io/doce-de-leite-release/) no Chrome ou Edge num computador, ligue
a placa no USB e clique em *Install*.

**Android app:** download / baixe
[`doce-de-leite.apk`](https://github.com/jones12ax7/doce-de-leite-release/releases/latest/download/doce-de-leite.apk)
on the phone and open it / no celular e abra.

All files: [Releases](https://github.com/jones12ax7/doce-de-leite-release/releases/latest).
Firmware and app must come from the same release / Firmware e app precisam ser da mesma versão.

| File | Board |
|------|-------|
| `doce-de-leite-esp32c3.bin` | ESP32-C3 |
| `doce-de-leite-esp32.bin` | ESP32 (classic) |
| `doce-de-leite-esp32s3.bin` | ESP32-S3 |
| `doce-de-leite.apk` | Android 8+ |

Each `.bin` can also be flashed at offset `0x0` with any ESP32 flasher (e.g.
[esptool-js](https://espressif.github.io/esptool-js/)). / Cada `.bin` também pode ser gravado no endereço
`0x0` com qualquer gravador de ESP32.

## Using it / Como usar

Hold button 1 while powering on to get the Wi-Fi **DoceDeLeite** (password **docedeleite**) with the
configuration page, or use the Android app at any time.
Segure o botão 1 ao ligar para abrir o Wi-Fi **DoceDeLeite** (senha **docedeleite**) com a página de
configuração, ou use o app Android a qualquer momento.

License: GPL-3.0-or-later.
