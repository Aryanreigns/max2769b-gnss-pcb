# max2769b-gnss-pcb
4-layer KiCad GNSS receiver PCB layout around MAX2769BETI/V+
# MAX2769B GNSS Receiver PCB (KiCad)

4-layer RF/GNSS receiver prototype layout designed in KiCad around the **MAX2769BETI/V+** universal GPS/GNSS receiver IC.

## Overview
- **Board Dimensions:** 65 mm × 45 mm (`Edge.Cuts`)
- **Stackup:** 4-layer PCB (`F.Cu` signal, `In1.Cu` GND, `In2.Cu` PWR, `B.Cu` signal), ~1.617 mm total thickness, 35 µm copper
- **Status:** Layout draft in progress (ERC/DRC and netlist verification pending; not yet fabricated)

## Key Subsystems
- **RF Front-End:** Edge-mount SMA connector (`J8`), ESD protection (`D6`), SAW filtering (`FL1`, ~1582.47 MHz), matching/bias network (`C25`, `L4`, `FL2`, `L3`)
- **Receiver & Clock:** `MAX2769BETI/V+` (`U2`, TQFN-28) with 16.368 MHz TCXO (`Y2`) and AC-coupling path (`C15`)
- **Power:** 2.8 V LDO (`U7`, MCP1700T-2802E/TT) feeding `+2.8VA` with `0402` decoupling capacitors
- **I/O & Debug:** `0201` status LEDs (`D2`–`D5`) with `330 Ω` resistors, loop/bias components, and two 2×6 pin headers (`J2`, `J3` on `B.Cu`)

## Files in Repo
- `pcb 2nd draft.kicad_sch` — KiCad schematic draft
- `pcb 79th draft.kicad_pcb` — KiCad 4-layer PCB layout draft

## Known Review Items (Rev-B / Pre-Fab Checklist)
- Verify `J8` SMA signal vs. ground/shield net assignments.
- Re-check `U2` `LNA1` (`unconnected` flag), `LNA2`, and `LNAOUT`–`MIXIN` loop routing against the schematic.
- Confirm TCXO coupling capacitor value/biasing per datasheet.
- Confirm surface finish (`ENIG` / `HASL`), `0201` assembly constraints, and `0.2 mm` thermal via capabilities with the fab house.
