# Assembly Guide: 3D Printed 2.5 Inch FPV Drone Frame

Prototype v0.1, not built or flown yet. If a step doesn't work for you, please [open an issue](../../../issues).

![Exploded view of the 3D printed FPV drone frame](../images/3d-printed-fpv-drone-frame-exploded-view.jpg)

**You need:** soldering iron with a fine tip, M2 and M1.6 screwdrivers, smoke stopper, foam tape, all parts from the [bill of materials](../README.md#bill-of-materials).

## 1. Melt in the threaded inserts

Set the iron to about 220 to 240 °C for PETG. Push slowly and straight until the insert rests on the plastic inside. **Always insert from the side opposite the screw.**

| Where | Qty | Insert from | Screw comes from |
|---|---|---|---|
| Body: lid posts 6, stack posts 4 | 10 | below | above |
| Body: guards 8, antenna holder 2 | 10 | above | below |
| Battery stops | 4 | below, through the wider hole | above |
| Camera mask | 2 | above, through the side slots | below |

Four of the guard inserts sit deep next to the arms, so use a long, thin tip. When everything is cool, run a screw into each insert from its working side.

## 2. Battery stops

1. Hold each stop under the floor and fit M2 x 6 screws from above through the slots.
2. Lay the battery in place, slide the stops to its ends, then tighten. Never squeeze the pack.

## 3. Motors, guards and legs

1. Feed each motor's wires through the channel in its arm, and label them.
2. Slide each guard in from below, with its flange under the motor plate. Don't pinch a wire.
3. Fix each guard to the body with two M2 x 6 screws from below.
4. Put the leg under the guard. Four **M2 x 6** screws inside it hold the leg, guard, body and motor together. Start all four, then tighten crosswise.
5. **Turn the motor by hand.** If it rubs, the screw is too long. Change it before you connect power.
6. Push in the soft feet until all three clips snap into the windows, and pull on each to check it. To remove one, pinch the clips through the windows.

## 4. Electronics

1. Solder the motor wires, XT30 lead and capacitor to the ESC, above the body. Extend 40 mm motor leads if they don't reach.
2. Pass the XT30 plug out through the oval hole at the rear of the floor.
3. Stack from the bottom: rubber grommets, ESC, then the flight controller plugged into the ESC. USB-C faces the opening on the right side.
4. Fit four M2 x 18 screws. The grommets must stay springy.
5. Fix the MTF-02P in the front floor window, **lenses down**, with thin tape at its edges. Nothing may cover the lenses. Connect it to a free UART.
6. Fix the GPS on the two rails in the tail, antenna up, with foam tape. GPS goes to UART4, compass to SDA and SCL.
7. Lay the ELRS antenna flat along the body wall, away from the ESC and battery leads.

## 5. First test, without props

1. USB only: check the 3D model in Betaflight.
2. Battery through a smoke stopper.
3. Check the number and direction of every motor.

Do this now, while everything is still easy to reach.

## 6. DJI O3 (optional)

1. Put the camera into the mask from behind and fit four M2 x 3 screws, two a side.
2. Slide the mask into the nose and fit two M2 x 6 screws from below.
3. Fit the antenna holder to the tail with two M2 x 6 screws from below, then push in the antenna.
4. Mount the air unit under the lid with four **M1.6 x 4** screws. Turn them by hand, and stop if you feel resistance.
5. Never power the O3 without its antenna. It gets hot on the bench, so keep tests short and blow air over it.

## 7. Close it up

1. Set the lid about 1.2 mm too far back, then slide it forward under the two catches in the tail.
2. Check for pinched wires, then fit six M2 x 12 screws crosswise.
3. Lay the battery on a thin anti-slip pad, run the strap through the closed channel in the floor, and tighten it without denting the pack.
4. Tuck the plug into the opening above the pack.

## 8. Props, last

Fit them only with the **battery unplugged**. Props on the same diagonal match, neighbors are opposite, and the lettering faces up. None may touch its guard.

Make the first flight outdoors or in an empty room, without the camera, in Angle mode.
