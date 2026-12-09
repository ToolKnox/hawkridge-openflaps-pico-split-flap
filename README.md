# OpenFlaps Pico W Split-Flap Display, 4 Characters

![Four-character OpenFlaps split-flap display with the Pico W case](images/cover.jpg)

A split-flap display you can print and build at home, with the satisfying clatter of an old station board. Every character is its own module: an ATtiny84 board and a 28BYJ-48 stepper turn a wheel of 45 printed flaps with letters, digits and symbols, and a limit switch gives it a home position. A Raspberry Pi Pico W in an end case runs a web page where you pick layouts such as clock, date, weather or your own text, schedule reminders and pair new characters. This build is a block of four characters; blocks chain together for longer displays.

Remix of [OpenFlaps](https://github.com/ivan-marchand/openflaps) by ivan-marchand, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The ATtiny84 and Pico W firmware, the web app and the PCB files (Gerber, BOM and pick-and-place for the three boards) are in `source/upstream/` (`firmware/`, `frontend/`, `hardware/pcb/`), and the print files are in `print-files/`.

A printed split-flap display with the clatter of an old station board. Each character is a module of its own: a small
ATtiny84 board drives a 28BYJ-48 stepper that turns a wheel of 45 flaps, and a micro limit switch gives the wheel its
home position. A Raspberry Pi Pico W in a case at one end runs a web page where you set text, clock, date or weather
layouts and reminders. This guide builds one block of four characters with the Pico case on it.

Firmware, PCBs and print files: OpenFlaps by ivan-marchand — https://github.com/ivan-marchand/openflaps
(pinned source in the Hawkridge GitHub repo for this build). Print files CC BY-SA 4.0, everything else MIT.

### What you need

- From the shop list (Bill of Material): a Raspberry Pi Pico WH (Pico W with headers), four 28BYJ-48 5 V steppers, four
  micro limit switches (KW10 size, M2 holes), a 4-channel 3.3 V / 5 V I2C level converter with 6 pins per side, a 5 V
  5 A plug-in supply with a 5.5 x 2.5 mm barrel plug, a USBasp programmer with its 10-to-6-pin adapter, a ratcheting
  crimper, Dupont and JST XH connector kits, 24 AWG hookup wire, M2 and M3 screws and nuts, solder, and black plus
  opaque white PLA.
- **Circuit boards, ordered from a PCB fab** (JLCPCB, PCBWay and others) with the Gerber, BOM and pick-and-place files
  in the GitHub repo (`hardware/pcb/`):
  - 4 x **Controller** board (one per character). It carries surface-mount parts (ATtiny84, ULN2003), so order it
    fab-assembled.
  - 1 x **Daisy Chain** backboard (one per block of four). Through-hole parts on both sides; order it two-sided
    assembled or solder it yourself.
  - 1 x **Pico Controller** board (one per display). Through-hole only. The Pico W and the level converter plug into
    its female headers, so they are not part of the fab order.

  Check the part matches on the fab quote before you confirm. One line on the Pico Controller BOM (the 5 V output
  connectors) uses an EasyEDA supplier number; if the fab cannot match it, pick a part with the same footprint or solder
  it yourself.
- Tools: soldering iron, wire cutters and strippers, hex keys for M2 and M3, 400-grit sandpaper, a computer with USB.
- Optional: a BME280 sensor module for indoor temperature, humidity and pressure (plugs into the Pico Controller's
  accessory I2C connector).

### 1. Flash the firmware first

Both chips are easier to flash before anything is built in.

#### ATtiny84 on each Controller board

1. Install Arduino IDE 2.x and add **ATTinyCore 1.5.2** through the Boards Manager.
2. Plug the USBasp into the computer and connect its 10-to-6-pin adapter to the board's 6-pin **ICSP** header.
3. In **Tools**, pick board **ATtiny84/84A** and set: clock **8 MHz (internal)**, B.O.D. **2.7 V**, **EEPROM
   retained**, LTO enabled, pin mapping **Clockwise**, programmer **USBasp**.
4. Run **Tools → Burn Bootloader** once per chip. This only sets the fuses (low `e2`, high `d5`, extended `ff`). If the
   motor later runs very slowly, the chip is still at 1 MHz: burn the bootloader again.
5. Open `firmware/attiny84/split_flap_display_async/split_flap_display_async.ino` from the repo and click **Upload**.
6. Repeat for all four boards. Each module stays off the I2C bus until you pair it in step 7.

#### Pico W

1. Hold **BOOTSEL** on the Pico W and plug it into the computer; it mounts as the drive **RPI-RP2**.
2. Drag the MicroPython UF2 for Pico W (version 1.25 or later, from micropython.org) onto that drive. The Pico restarts.
3. Copy the firmware onto it: run `firmware/pico/deploy.sh` (needs `mpremote`, `pip install mpremote`), or upload the
   files listed in `firmware/pico/INSTALL-pico.md` with Thonny and restart the Pico.

### 2. Print the parts

PLA works; PETG copes better with heat. 0.4 mm nozzle, 20 % infill, 0.20 mm layers. Only the **Left Wheel** needs
supports; every other part prints flat as it is.

Per character (print four sets): Frame, Left Wheel, Right Wheel, Limit Switch Support, Gear 50x30 - Wheel 50,
Gear 50x30 - Stepper 30, Stepper Motor Gear Spacer, Lid, and four Front Connector Pegs (none for the character that
gets the Pico case). Per block: six Character Attachment Clips. Per display: Pico Case and Pico Case Lid.

**Flaps:** each character needs the 45 flaps from the `flaps` folder, one 3MF per flap with a black body and white
character inlaid 0.3 mm deep. Print them at **0.16 mm** layers on a printer that can change colour (multi-material
unit, or a manual filament change where the white starts). Use a very opaque white, or the characters look grey: print
one test flap and hold it against a light first. Each flap shows the top half of one character on the front and the
bottom half of the next one on the back, so keep each set of 45 together.

Dry-fit the wheel parts and mesh the two gears before you load any flaps. Sand stiff gear teeth lightly with 400 grit.

### 3. Build one character

Repeat this section for each of the four characters.

1. **Limit switch.** Cut off the switch's middle pin and solder about 20 cm of two-wire cable to the two outer pins.
   Do this now: you cannot reach the switch once it is inside the wheel.
2. **Switch holder.** Drop two M2 nuts into the hex pockets on the far face of the Limit Switch Support. Put the switch
   on the flat of the hub with its lever pointing outwards and fix it with two **M2 x 12** screws.
3. **Wheel.** Drop two M2 nuts into the pockets in the drum wall of the Left Wheel from its open end. Slide the Limit
   Switch Support in, wire first (it only fits from this end), with its shaft pointing out. Put the Right Wheel on over
   the shaft and start the two **M2 x 8** screws, but leave them a little loose.
4. **Flaps.** The Right Wheel has a small raised tab beside one peg hole: that hole takes `flap_1` (degree sign on one
   face, blank on the other). Starting there, push the pegs of all 45 flaps into the Left and Right Wheel holes in
   order. Then tighten the two wheel screws. The drum should spin freely on the holder.
5. **Wheel into the Frame.** Feed the switch wire through the small hole at the base of the Frame's axle post so it
   comes out on the back face. Lower the wheel onto the axle so the post seats in the Limit Switch Support, flaps facing
   the front window. On the back, lay the wire in the diagonal slot and push it back inside through the hole at the end
   of the slot.
6. **Motor.** Drop two M3 nuts into the hex pockets in the Frame's back wall from outside. Slide the bare motor in,
   shaft towards you, with its ears against the inside of that wall, and fix the ears with two **M3 x 20** screws.
7. **Gears.** Put the Gear Spacer on the motor shaft, press the Wheel 50 gear onto the hex boss of the Right Wheel, then
   press the Stepper 30 gear onto the motor shaft so it meshes. Its D-shaped hole only fits one way.
8. **Wiring.** Cut the switch cable to length and crimp a 2 x 1 Dupont housing (2.54 mm) onto its ends. Plug the
   switch connector and the motor's 5-wire plug into the flashed Controller board. Slide the board into the pocket at
   the top of the Frame and run both cables under the bar beside the motor and up the side wall, clear of the gears.
9. **Check the switch.** Turn the wheel by hand: the switch must click once per turn. If it clicks too early or too
   late, homing is off later, so fix its position now.
10. **Close it.** Make sure the board sits flush in its pocket. Drop four M3 nuts into the hex channels at the Frame
    corners from the back. Press the Lid onto the front face, put a Front Connector Peg on each corner and fasten each
    with an **M3 x 20** screw into the nut behind. The character for the Pico case gets the corner nuts but **no pegs
    and no corner screws**.

### 4. Join the block of four

1. Line the four characters up with the Pico-case character at the end. Push each character's pegs into the hex
   pockets on the back face of the next one until the Frames butt together.
2. Clip a Character Attachment Clip across the top and the bottom of each joint (six clips for three joints).
3. Lay the Daisy Chain backboard in the channel across the backs of the four Frames, with the **UP** arrow printed on it
   pointing to the top of the display. Plug each character into its connector on the backboard.

### 5. Fit the Pico case

1. Plug the Pico WH and the level converter into the female headers of the Pico Controller board.
2. Drop four M3 nuts into the standoffs of the Pico Case, set the board on them and fix it with four **M3 x 8** screws.
3. Set the case on the Lid of the end character and screw it on at the four corners with **M3 x 20** screws, from
   inside the case into the corner nuts of the Frame.
4. Make two cables with the crimper:
   - **Power:** two wires with JST XH 2-pin housings on both ends, from one of the board's 5 V outputs to the
     backboard's **5V** connector.
   - **I2C:** two wires with 2.54 mm Dupont housings, from the board's I2C header to the backboard's **I2CIN** header.
5. Drop three M3 nuts into the slots in the case walls, put the Pico Case Lid on with the lettering facing out and fix
   it with three **M3 x 20** screws.

Power comes from the 5 V 5 A plug-in supply into the barrel jack on the Pico Controller. Each motor draws about
0.25 A while it moves and at most four move at once by default; 3 A is the minimum for this block.

### 6. First boot and Wi-Fi

1. Plug in the supply. With no Wi-Fi saved, the Pico W opens its own network **OpenFlap-Setup** (password `openflap1`,
   set in the firmware; it is only used until your Wi-Fi is saved).
2. Join it with a phone or laptop and open `http://192.168.4.1/`. Enter your Wi-Fi name and password and click
   **Save & Connect**. The Pico restarts on your network.
3. Open `http://openflaps.local/`. If your network does not resolve `.local` names, find the device **openflaps** in
   your router's client list and use its IP address.

### 7. Pair and calibrate the characters

The firmware writes text from the lowest address at the right, so pair **right to left** as seen from the front,
starting next to the Pico case.

1. Open the **Modules** page (`http://openflaps.local/#/modules`).
2. Long-press the button on the first character's board for about 3 seconds to put it in pairing mode, then assign it
   the next address from the Modules page.
3. Move one character to the left and repeat until all four are paired.
4. Calibrate each character's offset on the same page until the flaps stop squarely on each character.

Then use the main page to set text or a layout (clock, date, weather, custom text) and the reminders page for timed
messages. An optional "Ask" feature on the main page needs your own Anthropic API key, entered on the Setup page;
the display works fully without it.

### Troubleshooting

- **`Error: unknown token` or `syntax error` in `avrdude.conf`:** ATTinyCore 1.5.2 does not work with avrdude 7.x
  or 8.x. Use Arduino IDE 1.8.19 (it bundles avrdude 6.3) for the ATtiny84 steps, or install avrdude 6.
- **USBasp "programmer is not responding":** check all six ICSP connections, try another USB port or cable, and on
  Windows install the WinUSB driver with Zadig. Some cheap USBasp clones need a firmware update from the seller.
- **A character loses its pairing after re-flashing:** the high fuse must read `d5` (EEPROM retained); burn the bootloader again
  with Save EEPROM set to retained.
- **Motor turns very slowly after flashing:** the fuses were not set; run Burn Bootloader again (low fuse must read
  `e2`, not `62`).
- **Characters show in the wrong order:** they were paired out of order. Pair again right to left.
- **A wheel never stops at the right flap:** the limit switch clicks too early or too late. Move it, then calibrate the
  offset again.
- **Grey characters:** the white is too thin or translucent; use a more opaque white.
- **Stiff gears or flaps that won't clip in:** sand the gear teeth lightly; check your extrusion multiplier for the
  flap pegs.
- **Can't join OpenFlap-Setup:** the Pico already has Wi-Fi saved and is on your network; look for it as
  `openflaps.local`.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-openflaps-pico-split-flap/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=openflaps-pico-split-flap)
- [Bill of Material (PDF)](docs/OpenFlaps%20Pico%20W%20Split-Flap%20Display%2C%204%20Characters%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/OpenFlaps%20Pico%20W%20Split-Flap%20Display%2C%204%20Characters%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 13 printed parts (STL) and the 45 two-colour flaps (3MF), unchanged from the original, with their CC BY-SA 4.0 notice (`LICENSE.md`).
- `source/upstream/` - the original OpenFlaps repository at commit `451fa3c04ff3a158d815c50dc3cd127877da78ef`: ATtiny84 and Pico W firmware, web app, MCP server, tools, PCB files under `hardware/pcb/`, models under `mechanical/`, README and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: ivan-marchand, OpenFlaps - https://github.com/ivan-marchand/openflaps (commit `451fa3c04ff3a158d815c50dc3cd127877da78ef`).

Print files (`print-files/`, and `source/upstream/mechanical/stl/`): Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/ - see `print-files/LICENSE.md`. If you share changed print files, credit OpenFlaps by ivan-marchand, link https://github.com/ivan-marchand/openflaps, say what you changed and keep CC BY-SA 4.0.

Everything else (firmware, web app, tools, PCB files): MIT License - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide (PCB order and firmware first, then printing, character assembly, joining the block, Pico case, first boot, pairing and troubleshooting) and Bill of Material, and the print files collected in `print-files/`. Firmware, PCB and print files are unchanged.
