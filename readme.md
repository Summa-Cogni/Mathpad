# Mathpad

**A keypad for typing math.** Mathpad types over 120 math symbols and Greek letters, as plain
Unicode, LaTeX, or Microsoft Office or LibreOffice equation code. This repository holds everything
needed to build, modify or repair it: the hardware design, the QMK firmware, the macOS helper app,
and the documentation.

**[Try it in your browser and get one at summacogni.com](https://www.summacogni.com)**

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <a href="https://mathpad.summacogni.com/#/">
          <img src=".github/images/documentation_banner.svg" alt="Documentation">
        </a><br>
        <p>Set up and use Mathpad with the
        <a href="https://mathpad.summacogni.com/#/">documentation</a></p>
      </td>
      <td align="center" width="33%">
        <a href="https://www.summacogni.com/forum/viewforum.php?f=3">
          <img src=".github/images/forum_banner.svg" alt="Forum">
        </a><br>
        <p>Chat with other users and ask your questions in the
        <a href="https://www.summacogni.com/forum/viewforum.php?f=3">forum</a></p>
      </td>
      <td align="center" width="33%">
        <a href="https://x.com/SummaCogni">
          <img src=".github/images/x_banner.svg" alt="Twitter/X">
        </a><br>
        <p>Get the latest updates about Mathpad on
        <a href="https://x.com/SummaCogni">Twitter/X</a></p>
      </td>
    </tr>
  </table>
</div>

<p align="center">
<img src=".github/images/mathpad.png" width="500" alt="Mathpad">
</p>

## What it types

Mathpad has 12 symbol keys, three colored modifier keys and a mode key. Each symbol key carries six
symbols: hold a modifier while pressing a key to type the symbol in that modifier's color. Tapping
a key repeatedly cycles through related symbols, such as ∫, ∬ and ∭. In all, Mathpad types
[over 120 symbols](https://mathpad.summacogni.com/#/symbols): the lowercase Greek alphabet, the
uppercase Greek letters that differ from Latin, and symbols from algebra, calculus, set theory and
logic. A few things you can type directly:

<p align="center">
E = mc²<br>
∛β ≫ ∯Ω(t)dt<br>
(A ⊂ B) ∧ (A ⊂ C) ⇔ A ⊂ (B ∩ C)
</p>

The mode key switches what each key types: the Unicode symbol itself, the LaTeX command (`\int` for
∫), Microsoft Office Equation Editor codes, or LibreOffice Math syntax.

No desktop OS lets a keyboard type an arbitrary Unicode character on its own, so the firmware sends
each symbol's code point through a small helper: IBus on Linux, WinCompose on Windows, and Mathpad
Service (in [`software/mac`](software/mac)) on macOS. See
[compatibility](https://mathpad.summacogni.com/#/compatibility) for supported systems and keyboard
layouts.

## Repository layout

| Folder | Contents | License |
|---|---|---|
| [`hardware/pcb`](hardware/pcb) | KiCad project, schematic PDF, STEP model | CERN-OHL-S v2 |
| [`hardware/enclosure`](hardware/enclosure) | Enclosure CAD, laser-engraving artwork, manufacturing specifications | CERN-OHL-S v2 |
| [`hardware/keycaps`](hardware/keycaps) | Keycap CAD and legend decals | CERN-OHL-S v2 |
| [`firmware`](firmware) | QMK keymap and build files, with QMK as a submodule | GPL-3.0 |
| [`software`](software) | Mathpad Service, the macOS helper app | GPL-3.0 |
| [`docs`](docs) | Source of [mathpad.summacogni.com](https://mathpad.summacogni.com/#/) | CC BY 4.0 |

## Firmware

Official releases are in [Releases](https://github.com/Summa-Cogni/Mathpad/releases), and the most
recent version can always be [downloaded from the documentation](https://mathpad.summacogni.com/#/firmware-download).
New firmware installs by drag and drop.

The firmware is built on [QMK](https://qmk.fm). To add a symbol or build the binaries yourself,
start with the [firmware guide](https://mathpad.summacogni.com/#/firmware) and the
[build prerequisites](https://mathpad.summacogni.com/#/firmware_prerequisites).

## Licenses

<p align="center">
<img src=".github/images/oshw_facts.svg" width="250" alt="Open source hardware facts">
</p>

The hardware is licensed under the CERN Open Hardware Licence v2, Strongly Reciprocal
([`hardware/LICENSE`](hardware/LICENSE)). The firmware and Mathpad Service are licensed under the
GNU General Public License v3 ([`firmware/LICENSE`](firmware/LICENSE),
[`software/LICENSE`](software/LICENSE)). The documentation is licensed under Creative Commons
Attribution 4.0 International ([`docs/LICENSE`](docs/LICENSE)). Everyone may replicate, modify,
share and distribute Mathpad based on these files, as long as the terms of those licenses are
respected.

The Summa Cogni logo and the Mathpad logo are the property of Summacogni OÜ and may not be
replicated.

The OSHWA certification ID `UK000074` is issued to Summacogni OÜ and may not be replicated.

## Certification

Mathpad is [certified](https://certification.oshwa.org/uk000074.html) by the Open Source Hardware
Association.

<p align="center">
<img src=".github/images/certification-mark-UK000074-wide.png" width="350" alt="OSHWA certification mark UK000074">
</p>
