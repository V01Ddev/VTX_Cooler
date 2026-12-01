# VTX Cooler

A small, self-contained cooling fan for an FPV video transmitter (VTX), built
around the DJI O4 Air Unit Lite. It runs off a single 18650 cell. The 3.7 V
cell is boosted to drive the fan, recharged through an onboard charging
board, and switched on and off with a power switch.

The enclosure is modelled in FreeCAD: [`VTX Cooler.FCStd`](VTX%20Cooler.FCStd).

## Parts

| Part | Notes |
| --- | --- |
| 18650 Li-ion cell | 1S (3.7 V nominal) |
| Step-up + charging breakout board | Charges the cell and boosts its voltage for the fan |
| Fan | 33 mm, screw holes 24 mm apart |
| Switch | Turns the fan on and off |
| M3 screws (×4) | Self-tap into the bosses to hold the fan |
| 3D-printed enclosure | From `VTX Cooler.FCStd` |

## Wiring

```
18650 (+/-) ──> charge/boost board BAT+/BAT-
board OUT+ ──> switch ──> fan +
board OUT- ──────────────> fan -
```

Set or check the boost output voltage so it matches the fan's rated voltage
before connecting the fan.

## Enclosure

The FreeCAD model is parametric. Its main dimensions live in the `Spreadsheet`
object, so you can change them there and the model updates:

| Alias | Value | Description |
| --- | --- | --- |
| `Length` | 53 mm | Enclosure length |
| `Width` | 43 mm | Enclosure width |
| `BattDepth` | 8 mm | Battery depth |
| `FanHoleSpacing` | 24 mm | Fan screw spacing (33 mm fan) |
| `FanHoleDia` | 3.2 mm | M3 self-tap into boss |
| `BossRadius` | 4.7 mm | Corner boss radius |
| `TopBossDepth` | 3.5 mm | Top boss depth |
| `BottomBossDepth` | 2 mm | Bottom boss depth |

To print it, open the file in FreeCAD, select each body and export it as STL
or 3MF (**File → Export**), then slice as usual.

## Charging

Plug a USB cable into the breakout board's charging port. The board's charge
LED shows when the cell is charging and when it is full.

## License

GPL-3.0. See [LICENSE](LICENSE).
