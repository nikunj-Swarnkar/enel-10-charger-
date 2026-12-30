# EN-EL10 Charger

**Bring your point and shoot camera back to life, that's if the charger is dead :p**

A 3D printed USB-C cradle charger for the Nikon EN-EL10 battery.

![EN-EL10 charger](gallary/IMG20261127230539.jpg)

**[Watch the demo video on YouTube](https://youtube.com/shorts/mY-IY_HXeP0)**

## What is this?

It's a replacement charger for the EN-EL10 battery in my family's old point-and-shoot camera. The battery slides into the 3D printed cradle, two springs from the dead original charger press against the battery tabs, and a TP4056 charging module with a USB-C port on the side does the charging.

Everything needed to build one is in this repo: the Fusion 360 + STL files in `3d models/`, the [BOM](bom.csv) with buy links, the [build guide](GUIDE.md) with photos, and the print settings below.

## Why I built it

I found my family's old camera in a drawer and wanted to actually use it. First thing anyone does with a camera: charge the battery.

The battery was at 0.03 V. I tried the original charger, nothing. Opened the charger — 17 years old, as old as me, big resistors and diodes — but couldn't find the fault. So I decided to make my own charger: if the camera worked with a charged battery, great; if not, I'd look inside the camera next.

Spoiler: it worked and the camera turned on!

## How it was made

- **CAD:** Fusion 360. Final model in [`3d models/main/main_.f3z`](3d%20models/main/main_.f3z), exported as `main.step` and `main.stl`. Separate parts (body, top hat, back face plate, rod) are in `3d models/parts/`.
- **Printed:** sliced in **Bambu Studio**, printed on a **Bambu Lab A1** — PLA, 0.2 mm layer height, 15% infill, tree supports.
- **Electronics:** TP4056 1A charging module + USB-C female breakout.
- **Contacts:** springs salvaged from the dead original Nikon charger.
- **Made with:** Fusion 360, Bambu Studio, Bambu Lab A1, soldering iron, multimeter.

![First sketch](media/illistration/illitration%202%20.png)

## How to build one

Full step-by-step: **[GUIDE.md](GUIDE.md)**

### 1. Print the parts

PLA, 0.2 mm layer height, 15% infill, tree supports (Bambu Studio, Bambu Lab A1). [`3d models/main/main.stl`](3d%20models/main/main.stl), or the parts in `3d models/parts/`.

![Printed parts](media/guide/01-printed-parts.jpg)

### 2. Make the contact springs

Two springs from the dead charger in the `rod` holder, taped with kapton, one wire soldered to each.

![Contact springs](media/guide/02-contact-springs.jpg)

### 3. Put the springs in the body

Seat the holder so the springs poke into the battery tray, feed the wires through the holes at the back.

![Springs in the body](media/guide/03-springs-in-body.jpg)

### 4. Route the wires

Pull the wires through the channel into the electronics bay.

![Wires out](media/guide/04-wires-out.jpg)
![Wires routed](media/guide/05-wires-routed.jpg)

### 5. Wire the electronics

USB-C breakout VBUS → TP4056 IN+, GND → IN−. TP4056 BAT+ and BAT− → the two spring wires. Plug in USB-C: the LED should light up.

![Electronics wired](media/guide/06-electronics.jpg)

### 6. Fit the board in the top hat

TP4056 in the electronics bay, USB-C breakout in its slot, close it up.

![Board in the top hat](media/guide/07-board-in-top-hat.jpg)
![Top hat on](media/guide/08-top-hat.jpg)

### 7. Screw it shut

![Screw](media/guide/09-screw.jpg)

### 8. Done

Drop the battery in and plug in USB-C. Charge awake on a non-flammable surface — it's a lithium cell.

![Finished charger](media/guide/10-finished.jpg)

## BOM

| Part | Qty | Cost (USD) | Where |
| --- | --- | --- | --- |
| PLA filament, 1 kg spool | 1 | ~$6.32 | [Numakers](https://india.numakers.com/products/pla) |
| TP4056 1A charging module, Type-C | 1 | ~$0.16 | [MakerBazar](https://makerbazar.in/products/tp4056-1a-li-ion-lithium-battery-charging-module) |
| USB-C female breakout | 1 | ~$0.19 | [MakerBazar](https://makerbazar.in/products/type-c-usb-female-to-dip-pcb-breakout-board) |
| Contact springs | 2 | free | pulled from the dead original charger |
| **Total** | | **~$6.67** | |

The print uses roughly 30 g of the spool. Same table as [bom.csv](bom.csv).

## Build story

- **v1:** printed cradle, springs from the old charger, TP4056 + USB-C breakout wired up. First print had a fit issue → fixed → the battery charged → put it in the camera and it worked!
- **v2:** [redesigned the body](media/photos/IMG20261123234538.jpg) to close the open back.
- **The fail:** resoldering went badly — knocked a few resistors off the TP4056 and merged the pads, board dead.
- **Rebuild:** made a "top hat" for the electronics, the USB port mount broke, printed it again, got a [prototype that worked](media/photos/IMG20261124035734.jpg).
- **Final:** teardown, redesign, [final assembly](https://lapse.hackclub.com/timelapse/GVwVN45t4aXp).

Timelapses: [CAD](https://lapse.hackclub.com/timelapse/ZiS325HHBFvG) · [v2 redesign](https://lapse.hackclub.com/timelapse/gDcWkcd7ygnP) · [v2 print + assembly](https://lapse.hackclub.com/timelapse/YJucF-B9Xx3N) · [resoldering fail](https://lapse.hackclub.com/timelapse/pohwAjjofp9s) · [removing the old charging board](https://lapse.hackclub.com/timelapse/NOY_SiSL0NGK) · [new top hat](https://lapse.hackclub.com/timelapse/au9QLn1uInzu) · [USB port redo](https://lapse.hackclub.com/timelapse/BodhSowjKcCj) · [teardown](https://lapse.hackclub.com/timelapse/xjB_1Kk8ocSM) · [final redesign](https://lapse.hackclub.com/timelapse/s10Q6Cqr5Y3N) · [final assembly](https://lapse.hackclub.com/timelapse/GVwVN45t4aXp)

## Gallery

![Battery in the cradle](gallary/IMG20261127230546.jpg)
![Printed parts](media/photos/DSCN3934.JPG)
![Charging the battery](media/photos/IMG20261123223831.jpg)
![Redesigned body](media/photos/IMG20261123234538.jpg)
![Prototype](media/photos/IMG20261124035734.jpg)

## AI disclosure

No AI was used in this project.
