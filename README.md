# VTX Cooler

A small, self-contained cooling fan for an FPV video transmitter (VTX), built
around the DJI O4 Air Unit Lite. It runs off a single 18650 cell. The 3.7 V
cell is boosted to drive the fan, recharged through an onboard charging
board, and switched on and off with a power switch.

![The finished cooler with the lid on, showing the hexagonal fan grille](docs/images/4.jpg)

## Photos

| Inside, wired up | Air outlet and power switch | USB-C charging port |
| :---: | :---: | :---: |
| ![Lid off: the 18650 cell in its printed holder, the blower fan, and the charging and boost board](docs/images/1.jpg) | ![The fan's air outlet and the slide power switch in the case wall](docs/images/2.jpg) | ![The charging board's USB-C port through the case wall](docs/images/3.jpg) |

## Parts

- 1 × 18650 Li-ion cell
- 1 × 1S charge and step-up board, USB-C variant (J5019)
- 1 × slide switch (SPDT)
- 1 × [5015 blower fan, 5 V](https://www.robotistan.com/rulmanli-bilyeli-hava-ufleyici-fan-5v) (50 × 50 × 15 mm)
- 2 × M3 screws and nuts, to hold the fan
- Red and black wire

## Wiring

![Wiring diagram: the 18650 cell to BAT+ and BAT−, VOUT+ through the slide switch to the 5 V fan's +, VOUT− to the fan's −](docs/wiring.drawio.svg)

The switch is in the fan's positive lead, so it turns off only the fan. The
cell still charges over USB-C with the switch off. Before you connect the fan,
turn the board's trimpot to set VOUT to 5 V.

To edit the diagram, open [`docs/wiring.drawio.svg`](docs/wiring.drawio.svg)
in draw.io. The diagram is embedded in the SVG.

## Model

The enclosure is modelled in FreeCAD: [`VTX Cooler.FCStd`](VTX%20Cooler.FCStd).
It has two parts, exported for printing as
[`VTX Cooler-Body.stl`](VTX%20Cooler-Body.stl) and
[`VTX Cooler-Lid.stl`](VTX%20Cooler-Lid.stl).

![Body and lid on the print plate, with the battery holder merged into the body](docs/images/print-plate.png)

![Top view of the print plate, showing the holder's printed spring over the floor cutout](docs/images/print-plate-top.png)

Both images are Bambu Studio renders of [`VTX_Cooler.3mf`](VTX_Cooler.3mf).

## Battery holder

The 18650 holder is not modelled here. It is the
[EZ 18650 charging tray with printed spring](https://www.printables.com/model/34002-ez-18650-charging-trays-with-printed-spring)
by [FiveAngle](https://www.printables.com/@FiveAngle) on Printables, licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Because
that license is not compatible with GPL-3.0, its STL is not included in this
repository: download it from the link above.

To print, merge the holder with the body in the slicer:

1. Load `VTX Cooler-Body.stl` and the holder STL as one object with two parts.
2. Rotate the holder 90° and stand it on the case floor, in the corner where
   `Pocket004` cuts through the floor. The holder's bottom sits at z = 2.2 mm,
   so it overlaps the 2.5 mm floor slightly and fuses to it.
3. Put the spring end over the `Pocket004` cutout.

[`VTX_Cooler.3mf`](VTX_Cooler.3mf) is the Bambu Studio project from the first
print attempt, with the holder already merged into the body. Because it
contains the holder's mesh, this file is licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), not
GPL-3.0.

## License

GPL-3.0. See [LICENSE](LICENSE).
