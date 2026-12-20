# EasyFSK / TinyFSK (OK2ZAW mods)

Arduino/PlatformIO firmware based on TinyFSK by Andrew T. Flowers, K0SM, with
OK2ZAW's PTT sequencer modifications. See [src/TinyFSK_ZAW_01.cpp](src/TinyFSK_ZAW_01.cpp).

<p align="center">
  <img src="doc/easyfsk_00.jpg" alt="EasyFSK interface with included accessories" width="500"><br>
  <img src="doc/easyfsk_all.jpg" alt="EasyFSK connector panels (front, TRX/PA, USB/sound card)" width="800">
</p>

## Where to buy

EasyFSK boards/kits: [hamparts.shop](https://hamparts.shop/search?controller=search&s=easyFSK)

## Manual

Full user manual: [hamparts.shop/blog/easyfsk-manual.html](https://hamparts.shop/blog/easyfsk-manual.html)

## IonoTTY: modern RTTY decoder with EasyFSK support

**[IonoTTY](https://github.com/ok2zaw/IonoTTY/tree/main)** is a new, modern
RTTY decoder for Windows with built-in support for the EasyFSK TNC. It
replaces `MMTTY.EXE` in N1MM Logger+ and DXLog: it runs three decoders at
once (DeepRTTY neural network, ML and ATC + Bayes) and transmits FSK directly
through EasyFSK, EasyFSK PLUS or TinyFSK, or AFSK over TCI.

<p align="center">
  <a href="https://github.com/ok2zaw/IonoTTY/tree/main">
    <img src="https://raw.githubusercontent.com/ok2zaw/IonoTTY/main/docs/okno-siroke.png" alt="IonoTTY RTTY decoder window" width="800">
  </a>
</p>

## Firmware update (web flasher)

The easiest way to install the latest firmware release:
**[ok2zaw.github.io/EasyFSK-TinyFSK](https://ok2zaw.github.io/EasyFSK-TinyFSK/)**

Open it in Chrome or Edge on a desktop computer, connect EasyFSK via USB,
close your logging software and click *Connect & flash*. Your settings stored
in EEPROM are kept. Firmware files are also attached to each
[release](https://github.com/ok2zaw/EasyFSK-TinyFSK/releases).

## PTT/PA Timing Configuration

While in the `~` configuration menu:

- `L` — PTT lead time, ms (before first bit)
- `T` — PTT tail time, ms (after last bit)
- `l` — PA lead time, ms (before PTT)
- `t` — PA tail time, ms (after PTT)
- `P` — show the current PTT/PA timing values

These commands are not listed in the `~` menu and `?` does not print the
timing values: both outputs are kept identical to v2.1.0 so that 2Tone keeps
detecting the interface (see v2.2.2 below).

Type the letter, then digits, then Enter to set a new value (saved to EEPROM
immediately). Press Enter alone to view the current value without changing
it. `~` cancels mid-entry. Defaults (150/25/80/80 ms) are restored if EEPROM
is blank or holds an out-of-range value.

### Examples

Connect a serial terminal at 9600 baud, 8-N-1. Each example is what you
type/send, including the leading `~`; your terminal must send a CR or LF for
"Enter" (most terminal apps do this automatically).

- Set PTT lead to 200 ms: `~L200` then Enter
- Set PTT tail to 30 ms: `~T30` then Enter
- Set PA lead to 100 ms: `~l100` then Enter
- Set PA tail to 50 ms: `~t50` then Enter
- Check the current PTT tail without changing it: `~T` then Enter
- Start typing a value but cancel instead of committing it: `~L` then `~`

Each set/get prints the PTT/PA timing afterward so you can confirm the
change. `~P` shows the timing without changing anything.

## Changelog

### v2.2.3

- Fixed text loss in long messages: the TX buffer counter could hold only
  255 characters, so after 255 queued characters it wrapped to 0 and the
  buffered text was dropped. The full 500-character buffer now works.
- Bytes 127 and above (DEL, 8-bit/accented characters) are now ignored.
  Before, they read past the end of the ASCII-to-Baudot table and sent random
  symbols.

### v2.2.2

- 2Tone compatibility fix: the `~` menu and the `?` configuration output are
  back to the short v2.1.0 format. 2Tone sends `~?` and reads only about
  500 ms of the reply (~480 bytes at 9600 baud). The longer v2.2.x output
  pushed the baud rate past that limit, so 2Tone did not detect EasyFSK.
- PTT/PA timing is now shown by the new `~P` command and after each
  `L`/`T`/`l`/`t` set or get. All other v2.2.1 features are unchanged,
  including the robust USOS / WAE QTC fix.

### v2.2.1

- Robust USOS fix: a FIGS shift is now re-sent before a figure that follows
  CR or LF, not only after a space. Previously, when a line ended in FIGS
  (e.g. a WAE QTC ending with a serial number), a time at the start of the
  next line could be sent without FIGS and decoded as letters by receivers
  that unshift on CR/LF. The `$BLANK` workaround is no longer needed.
  Many thanks to Uwe, DK4WW, for the detailed report and testing with DXLog.

### v2.2.0

- Serial set/get commands (`L`, `T`, `l`, `t`) for PTT/PA lead and tail
  timing, persisted to EEPROM.
