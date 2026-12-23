# 3D Printed FPV Drone Frame: Enclosed 2.5 Inch Cinewhoop (STL, 3MF, STEP)

**A fully enclosed 2.5 inch FPV drone frame you can print at home.** Ducted props, a closed supercar-style body, hidden wiring, and a place for everything: 16x16 flight stack, optical flow sensor, GPS, and DJI O3 camera.

![3D printed 2.5 inch FPV drone frame with prop guards, front view](images/3d-printed-fpv-drone-frame-front-view.jpg)

> [!WARNING]
> **Prototype v0.1.** Designed and checked in CAD, but **not printed or flight tested yet**. Print a test fit first, measure your own parts, and have someone with build experience look it over before you fly. First builders are very welcome: [open an issue](../../issues) and share your results.

**[Download the STL files](stl) · [Download the 3MF print plates](3mf) · [Assembly guide](docs/assembly.md) · [Report your build](../../issues)**

![Turntable of the 3D printed cinewhoop frame](video/3d-printed-fpv-drone-frame-turntable.gif)

## Why build this one

- **No visible wires.** Motor leads run through channels in the arms, and the electronics sit under one lid.
- **Prop guards all around.** Each duct is a separate part, so after a crash you reprint one 7 g ring and not the whole frame.
- **Designed for position hold indoors.** A window in the floor holds a MicoAir MTF-02P optical flow and lidar sensor with a clear view of the ground.
- **GPS under the lid.** Room for a Flywoo GM10 Mini V3 with compass, for outdoor use.
- **Strong threads.** Every heat-set insert is pressed in from the side opposite its screw, so tightening pulls it into the plastic, not out of it.
- **Tool-free battery swap.** Hook-and-loop strap and adjustable stops for 2S packs 57 to 61 mm long.
- **Soft TPU feet** that clip in without glue and swap without touching the motors.
- **Fully editable.** STEP files included, so you can adapt it to your own parts.

## Specifications

| | |
|---|---|
| Prop size | 2.5 inch (Gemfan 2512, 63.76 mm) |
| Motors | 1202.5, 4 x M2 on a 9 mm circle |
| Stack mounting | 16 x 16 mm, M2 |
| Battery | 2S LiPo, about 650 mAh, XT30 |
| Printed parts | 18, about 81 g (76 g PETG, 5 g TPU) |
| Estimated weight without camera | about 173 g with a 40 g battery |
| Estimated weight with DJI O3 | about 215 g with a 40 g battery |
| Prop tip clearance | 1.7 mm |
| Print bed | plates laid out for 256 x 256 mm |

Weights are CAD estimates and leave out wiring. **With the DJI O3 it is heavy for a 2S build, so make the first flights without the camera.**

## Gallery

| Rear | Top |
|---|---|
| ![Rear view of the enclosed FPV drone frame](images/3d-printed-fpv-drone-frame-rear-view.jpg) | ![Top view of the 2.5 inch quadcopter frame](images/3d-printed-fpv-drone-frame-top-view.jpg) |
| **Bottom, battery and flow sensor** | **DJI O3 camera mask** |
| ![Bottom view with 2S battery and optical flow sensor](images/3d-printed-fpv-drone-frame-bottom-view.jpg) | ![DJI O3 camera mount in the nose](images/3d-printed-fpv-drone-frame-nose-close-up.jpg) |
| **Exploded view** | **Inside** |
| ![Exploded view of all printed parts](images/3d-printed-fpv-drone-frame-exploded-view.jpg) | ![Cutaway showing the flight stack, GPS and DJI O3 unit](images/3d-printed-fpv-drone-frame-cutaway-inside.jpg) |

## Quick start

1. **Measure** your battery, assembled stack and motors against [the checklist](#measure-before-you-print).
2. **Print one [battery stop](stl/battery-stop-x2.stl)** and melt in an insert, to test the hole size.
3. **Print the [3MF plates](3mf)** or the single [STL files](stl).
4. **Build it** with the [step by step assembly guide](docs/assembly.md).
5. **Test without props**, then share your build in the [issues](../../issues).

## Printed parts

| Part | Qty | Material | Walls / infill | Orientation | Supports | Each |
|---|---|---|---|---|---|---|
| [Body](stl/body-x1.stl) | 1 | PETG | 3 / 40% | floor down | no | 32 g |
| [Prop guard, left](stl/prop-guard-left-x2.stl) | 2 | PETG | 2 / 40% | motor flange down, brim | no | 7 g |
| [Prop guard, right](stl/prop-guard-right-x2.stl) | 2 | PETG | 2 / 40% | motor flange down, brim | no | 7 g |
| [Top lid](stl/top-lid-x1.stl) | 1 | PETG | 2 / 30% | open side down | inside | 11 g |
| [DJI O3 camera mask](stl/dji-o3-camera-mask-x1.stl) | 1 | PETG | 3 / 60% | face down | no | 3 g |
| [Leg](stl/leg-x4.stl) | 4 | PETG | 3 / 100% | upside down, brim | no | 2 g |
| [Battery stop](stl/battery-stop-x2.stl) | 2 | PETG | 3 / 60% | wider holes down | no | 1 g |
| [Antenna holder](stl/antenna-holder-tpu-x1.stl) | 1 | TPU 95A | 3 / 40% | flat foot down | yes | 3 g |
| [Foot tip](stl/foot-tip-tpu-x4.stl) | 4 | TPU 95A | 3 / 30% | round base down | no | 1 g |

**Print settings:** 0.4 mm nozzle, 0.2 mm layers. Use 0.12 to 0.16 mm for the lid and set it in your slicer.

**Material:** PETG is the easy choice. ASA or ABS is lighter if your printer is enclosed. Use PLA only for a test fit, because it softens near warm motors. Don't use carbon fiber filament for the lid: it can block the GPS and radio signal.

## Bill of materials

### Electronics

| Part | Used in this design |
|---|---|
| Flight controller | Flywoo GOKU GN405 Nano HD V3, ELRS 2.4 GHz |
| ESC | Flywoo GOKU BS 20A V3, 4-in-1, 16 x 16 |
| Motors | 4 x HGLRC Specter 1202.5 11000KV |
| Props | Gemfan 2512 3-blade, 1.5 mm hole |
| Battery | 2S 650 mAh LiPo, XT30 |
| Position hold | MicoAir MTF-02P |
| GPS | Flywoo GOKU GM10 Mini V3 with compass |
| Camera, optional | DJI O3 Air Unit |
| Radio | any ELRS 2.4 GHz transmitter |

### Hardware

| Item | Qty | Where |
|---|---|---|
| M2 x 3 mm heat-set insert, 3.2 mm hole | 26 | body, battery stops, camera mask |
| M2 x 6 screw | 32 | motors and legs 16, guards 8, stops 4, mask 2, antenna 2 |
| M2 x 12 screw | 6 | lid |
| M2 x 18 screw | 4 | flight stack |
| M2 x 3 screw | 4 | DJI O3 camera |
| M1.6 x 4 screw | 4 | DJI O3 air unit |
| Hook-and-loop strap, 10 x 200 mm | 1 | battery |

> [!IMPORTANT]
> Use **M2 x 6** screws for the motors. The x 5 screws may grip too little, and x 7 may touch the windings. Turn every motor by hand before you connect power.

## Measure before you print

These sizes are not published by the makers or vary between brands, so check yours:

- [ ] Battery length, width and height
- [ ] Height of the assembled FC and ESC stack
- [ ] Thread depth in the motors and in the DJI O3 unit
- [ ] Position of the side holes on the DJI O3 camera
- [ ] Thickness of the DJI O3 antenna
- [ ] Which side the GPS plug is on
- [ ] Motor lead length: 40 mm probably won't reach the ESC, so plan on 80 mm

## FAQ

**Can I build it without the DJI O3?**
Yes, and it is the best way to start. Print the same parts and leave the camera, air unit and antenna out.

**Does it fit the DJI O4?**
Not yet. A lighter version with a lower lid for the DJI O4 Lite is on the roadmap.

**Betaflight or INAV?**
Both are possible targets. Betaflight uses `FLYWOOF405NANO`. For INAV, builders report success with `FLYWOOF405HD`, but some also report GPS problems on UART4. Always back up your settings with `diff all` first.

**Can it hover in place indoors?**
That is what the MTF-02P is for, together with INAV. It needs a lit room and a floor with some texture. It has not been tested on this frame yet.

**Can it fly home by itself?**
Outdoors, with GPS, through GPS Rescue in Betaflight or RTH in INAV. Never use it indoors.

**Will other motors fit?**
Motors with M2 holes on a 9 mm circle and a similar body size should fit. Check the screw length again.

## Safety

- Test everything **without props** first, and use a smoke stopper for the first power-up.
- Charge LiPo packs attended, on a fireproof surface. Never fly a swollen or dented pack.
- The landing check is a simulation: about 2x margin for an arm at 20 N on one leg. **A weak print can break sooner**, and crashes were not simulated.
- Keep people, children and pets away from spinning props. Guards lower the risk but don't remove it.
- Follow your local drone rules. A camera drone usually needs operator registration, even under 250 g.

## Roadmap

- [ ] First test print and fit check
- [ ] First flight without a camera
- [ ] Real photos and flight video
- [ ] Lighter frame
- [ ] Low lid and nose for the DJI O4 Lite
- [ ] Tested INAV and Betaflight presets

## Contributing

Printed it? Changed it? **Please [open an issue](../../issues) with a photo, your printer, your filament and the final weight.** Failed prints help just as much as good ones. If this saved you some design time, a star helps other builders find it.

## Repository layout

| Folder | Contents |
|---|---|
| [`stl/`](stl) | one print-ready file per part, quantity in the name |
| [`3mf/`](3mf) | three print plates: two PETG, one TPU |
| [`step/`](step) | editable CAD, single parts and full assembly |
| [`source/`](source) | parametric source of the model |
| [`docs/`](docs) | assembly guide |
| [`images/`](images), [`video/`](video) | renders |

## License

Free for everyone under [Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)](LICENSE).

- **You can** download, print, use, change and share the files for free.
- **Credit** the author, link to this repository, and say what you changed.
- **Share alike:** if you share a modified version, publish it under the same license, so others can use and improve it too.

Made an improvement? Please send it back as a [pull request](../../pulls) or post it in an [issue](../../issues).

---

Designed by [Paweł Niedźwiecki](https://github.com/pawel-niedzwiecki). Product names belong to their owners. This project is not affiliated with DJI, Flywoo, HGLRC, Gemfan or MicoAir.
