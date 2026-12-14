<h1 align="center">EverFront</h1>

<p align="center">
  <strong>Your game collection, back on the shelf.</strong><br>
  A beautiful, themeable game library for the EverDrive GBA Pro.
</p>

<p align="center">
  <img src="docs/images/demo.gif" alt="Scrolling through the shelf and starting a game" width="480">
</p>

<p align="center">
  <a href="../../releases/latest"><strong>Download</strong></a> ·
  <a href="https://nelynes.github.io/everfront/label-maker/"><strong>Label Maker</strong></a> ·
  <a href="GUIDE.md"><strong>User guide</strong></a> ·
  <a href="CHANGELOG.md">What's new</a>
</p>

---

EverFront replaces the EverDrive's list of file names with something that feels like owning the games. Flick through your carts, see their labels, pick one, and watch it drop into the console. Then play, with everything working the way it always has.

## Three themes, one collection

| **Slot** | **Shelf** | **Pixel** |
| :---: | :---: | :---: |
| ![Slot theme](docs/images/slot-gba.png) | ![Shelf theme](docs/images/shelf-gba.png) | ![Pixel theme](docs/images/pixel-gba.png) |
| Detailed carts on warm wood, based on the much-loved [Slot](https://github.com/BrandonKowalski/slot) front end. | A clean, flat-shaded shelf with a console waiting underneath. | Chunky blocks and pixel-art consoles, inspired by the classic [Pixel](https://github.com/RetroPie/es-theme-pixel) theme for EmulationStation. |

Switch between them any time from the settings menu.

## More than Game Boy Advance

Add an emulator and EverFront gives each system its own shelf, with its own carts. Press Up or Down to move between them.

| | | |
| :---: | :---: | :---: |
| ![Game Boy Color](docs/images/slot-gbc.png) | ![NES](docs/images/slot-nes.png) | ![Game Gear](docs/images/slot-gg.png) |
| **Game Boy Color** | **NES** | **Game Gear** |
| ![Game Boy](docs/images/shelf-gb.png) | ![NES on Shelf](docs/images/shelf-nes.png) | ![Master System](docs/images/shelf-sms.png) |
| **Game Boy** | **NES** (Shelf theme) | **Master System** |

> [!NOTE]
> **About the labels in these pictures:** EverFront doesn't come with label art or emulators. The **[Label Maker](https://nelynes.github.io/everfront/label-maker/)** adds labels for you: open your SD card in your browser, check the carts, and write them back. Until then, each cart shows a tidy plain label with the game's name.

## What you get

- **Your games as carts.** Real cart shapes for every system, with real labels on them.
- **Labels in a couple of clicks.** The [Label Maker](https://nelynes.github.io/everfront/label-maker/) finds a label for every game on your card, right in your browser.
- **Three themes.** Slot, Shelf and Pixel, switchable in seconds.
- **Six systems.** Game Boy Advance, Game Boy, Game Boy Color, NES, Master System and Game Gear.
- **Favourites and recently played.** Mark the games you love and jump back into what you played last.
- **Nothing lost.** Saves, the real-time clock, Boktai's solar sensor, tilt games and the EverDrive's in-game menu all work as they do from the EverDrive's own menu. Your saves are shared between the two.
- **Straight to your shelf.** Set it up once and your EverDrive powers on directly into EverFront.
- **Big libraries welcome.** Up to 3000 GBA games tested.

## Get started

1. **[Download the latest release](../../releases/latest)** and unzip it.
2. Copy the `everfront` folder onto your EverDrive's SD card.
3. Start `everfront.gba` from the EverDrive menu.
4. Want real labels? Open your card in the **[Label Maker](https://nelynes.github.io/everfront/label-maker/)**.

That's all it takes. The **[user guide](GUIDE.md)** covers everything else: the buttons, adding other systems, making labels, and what to do if something isn't right.

> [!TIP]
> **Have an EverDrive GBA X5 Mini?** There's an early test build for it in each release. See [the guide](GUIDE.md#everdrive-gba-x5-mini).

## AI Disclosure

Claude was used to help me understand the Everdrive firmware and inner workings. A lot of the work from both Slot and slotPlus were ported in, both of which use AI. Fully understand anyone who finds this a dealbreaker. I built this for myself, figured I'd share it.  

## Thanks

EverFront stands on other people's work:

- **[Slot](https://github.com/BrandonKowalski/slot)** by Brandon Kowalski, with art by [Markus](https://github.com/MarkusMaribu). The Slot theme is built from their art, with their blessing.
- **[Pixel](https://github.com/RetroPie/es-theme-pixel)** by Rookervik, the EmulationStation theme that inspired the Pixel theme (its art is drawn fresh for EverFront).
- **krikzz**, maker of the EverDrive, for publishing the cart's drivers. EverFront is not made or supported by him.

EverFront is free and open source under the [GPL-3.0](LICENSE). Full credits are in [NOTICE.txt](NOTICE.txt). Curious how it works, or want to build it yourself? See [Building from source](docs/building.md).
