# Osiris wiring diagram

Avionics-bay wiring diagram for Osiris, McMaster Rocketry's 2025-2026 rocket.

This is a personal copy of the team project. The starting point is [McMaster-Rocketry-Team/Osiris-Wiring-Diagram](https://github.com/McMaster-Rocketry-Team/Osiris-Wiring-Diagram). Earlier schematic work in that repository was done by [theboxboy1](https://github.com/theboxboy1) and Daniel ([KnightVoid](https://github.com/KnightVoid)). Later revisions here are the July 2026 file rename, the Void Lake / Blue Raven swap, the VL Mini and recovery swap, and a few follow-up fixes.

## Schematic

The current sheet is a single KiCad 10 schematic, *Osiris Avionics Bay Wiring Diagram* (rev r3), last updated 3 August 2026. Click the preview for a larger PNG, or open the PDF to zoom.

[![Osiris avionics bay wiring diagram](docs/osiris-wiring-diagram.png)](docs/osiris-wiring-diagram.png)

[PDF export](Wiring%20Diagram%20Exports/Osiris_Wiring_Diagram_Aug32026.pdf)

The sheet shows how the shared 2S2P pack, Void Lake Fusion, Blue Raven, and FeatherWeight GPS power domains are wired through the nosecone and avionics bay, including the Mini A.M.P., bulkhead / pyro, VLF5, VL Mini V3, recovery, charging, and CAN.

Color key from the sheet:

- Orange: shared 2S2P power
- Gray: FeatherWeight GPS power
- Purple: Void Lake Fusion power
- Blue: Blue Raven power
- Black: CAN bus

```mermaid
flowchart TB
  subgraph packs [Packs]
    SHARED["Shared 2S2P"]
    VL["Void Lake Fusion"]
    BR["Blue Raven"]
    FW["FeatherWeight GPS / 1S 18650"]
  end

  subgraph bay [Avionics bay]
    MINI["Mini A.M.P."]
    BH["Bulkhead PCB / pyro"]
    VLF["VLF5"]
    VLM["VL Mini V3"]
    REC["Recovery"]
    GRY["GRYPHON"]
    CAN["CAN bus"]
    CHG["Charging"]
  end

  SHARED --> MINI
  SHARED --> CHG
  FW --> MINI
  VL --> VLF
  VL --> VLM
  BR --> GRY
  MINI --- CAN
  BH --- CAN
  VLF --- CAN
  VLM --- CAN
  REC --- CAN
  GRY --- CAN
```

## Opening the project

KiCad 10.x is required. Open `Osiris_Wiring_Diagram_Aug32026.kicad_pro`. The schematic and the PDF export should be treated as the source of truth; the PNG in `docs/` is a render of that PDF.

## File map

| Path | What it is |
| --- | --- |
| `Osiris_Wiring_Diagram_Aug32026.kicad_pro` | KiCad 10 project |
| `Osiris_Wiring_Diagram_Aug32026.kicad_sch` | Current wiring schematic (3 Aug 2026, plus a 6 Aug fix) |
| `Wiring Diagram Exports/Osiris_Wiring_Diagram_Aug32026.pdf` | PDF export of the current sheet |
| `docs/osiris-wiring-diagram.png` | Raster preview of that PDF |

KiCad backup zips and the `.history/` folder from the team repository are not included here.
