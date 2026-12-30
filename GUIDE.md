# Build Guide

How to make the EN-EL10 charger from start to finish. Parts list is in [bom.csv](bom.csv), files are in [`3d models/`](3d%20models/).

You'll also need: a soldering iron, kapton tape, a small screwdriver, and a multimeter if you have one.

## 1. Print the parts

![Printed parts](media/guide/01-printed-parts.jpg)

Print everything in PLA — 0.2 mm layer height, 15% infill, tree supports (I sliced in Bambu Studio and printed on a Bambu Lab A1).

Files are in `3d models/parts/`:
- `body` — the cradle: battery tray + electronics bay
- `top hat` — the cover over the electronics
- `back face plate`
- `rod` — the spring holder

## 2. Make the contact springs

![Contact springs](media/guide/02-contact-springs.jpg)

Two springs from the dead original charger (or pogo springs if you don't have one). I soldered an orange wire to each spring and held them in the `rod` with kapton tape so they don't pop out.

## 3. Put the contacts in the body

![Springs in the body](media/guide/03-springs-in-body.jpg)

Seat the spring holder in the body so the springs poke into the battery tray, and feed the two wires through the holes at the back.

## 4. Route the wires

![Wires out](media/guide/04-wires-out.jpg)
![Wires routed](media/guide/05-wires-routed.jpg)

Pull the wires through the channel into the electronics bay.

## 5. Wire the electronics

![Electronics wired](media/guide/06-electronics.jpg)

- USB-C breakout: VBUS → TP4056 IN+, GND → TP4056 IN−
- TP4056 BAT+ and BAT− → the two spring wires (one each)

Plug in USB-C: the LED on the TP4056 should light up. With a multimeter, check the voltage across the two spring tips before a battery ever goes in.

## 6. Fit the board in the top hat

![Board in the top hat](media/guide/07-board-in-top-hat.jpg)
![Top hat on](media/guide/08-top-hat.jpg)

Put the TP4056 in the electronics bay, sit the USB-C breakout in its slot, and close it up.

## 7. Screw it shut

![Screw](media/guide/09-screw.jpg)

The small screw holds the top hat to the body. Mine came from the old charger.

## 8. Done!

![Finished charger with the battery in](media/guide/10-finished.jpg)

Drop the battery in and plug in USB-C. The LED lights up while it's charging.

Charge it awake and on a non-flammable surface — it's a 3.7 V lithium cell, so don't leave it unattended.
