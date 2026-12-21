# Manufacturing — CCE MC-1000 (Rev. 1)

[Português](README.md) | **English**

This folder contains the files needed to **manufacture the printed circuit board** of the CCE MC-1000 replica.

It is only the **manufacturing** package: the input files to send to the PCB manufacturer, the component shopping list and the schematic as a PDF. The complete project (schematic, layout and photos) is in the root of the repository; the *boardview* file is in the [`boardview`](../boardview) folder.

| File | What it is |
|---|---|
| `CCE_MC-1000_Rev1.zip` | The **Gerber X2** and drill (Excellon) files to manufacture the board. This is the file you send to the factory. |
| `CCE_MC-1000_Rev1.html` | The **interactive BOM** (KiCad Interactive BOM). Open it in a browser to buy and assemble the board part by part. |
| `CCE_MC-1000_Rev1_Esquema.pdf` | The complete **schematic** as a PDF. |

The files are **self-contained** (they work offline) and were generated with KiCad 9.0.8 / iBOM v2.12.0 from the project at revision 1 (2026-11-08). The board DRC reports no errors and no unconnected items.

The same files (plus the boardview) are attached to the **[Revision 1 release](https://github.com/clemarfolly/MC-1000/releases/tag/rev1)** on GitHub.

---

## 1. What is inside the ZIP

**Double-sided** board, **204.1 × 171.1 mm** (~204 × 171 mm), 1.6 mm thick, 885 pads, **1326 plated holes** and no non-plated holes.

| File | Layer / Function |
|---|---|
| `CCE_MC-1000-F_Cu.gtl` | Copper, top side (L1) |
| `CCE_MC-1000-B_Cu.gbl` | Copper, bottom side (L2) |
| `CCE_MC-1000-F_Mask.gts` / `CCE_MC-1000-B_Mask.gbs` | Solder mask, top / bottom |
| `CCE_MC-1000-F_Paste.gtp` / `CCE_MC-1000-B_Paste.gbp` | Solder paste, top / bottom (empty: through-hole parts only) |
| `CCE_MC-1000-F_Silkscreen.gto` / `CCE_MC-1000-B_Silkscreen.gbo` | Silkscreen, top / bottom (the bottom has no silkscreen) |
| `CCE_MC-1000-Edge_Cuts.gm1` | Board outline (cutting profile) |
| `CCE_MC-1000-PTH.drl` | Plated drilling (1326 holes, 7 diameters: 0.4 to 3.18 mm) |
| `CCE_MC-1000-PTH-drl_map.gbr` | Drill map (for checking at the factory only, not for manufacturing) |
| `CCE_MC-1000-job.gbrjob` | Gerber X2 job file (describes the stack-up and the layer list) |

To produce the board, send the **whole** `.zip`: most factories cannot rebuild the set from loose files.

---

## 2. The interactive BOM (what you will actually use to assemble)

Open `CCE_MC-1000_Rev1.html` in a browser. It is a single file that works without internet, with the component list on the left and the **board drawing on the right**. Both views are synchronized:

- **Clicking a row in the table** highlights the components on the board drawing (and vice versa).
- **Clicking a component on the drawing** scrolls the table to the matching row.
- **`Sourced` and `Placed` checkboxes**: one for "bought" and one for "assembled". As you tick them, the menu shows your progress (`X of 116`). The state is saved in the browser, so you can resume the assembly later.
- **The `Copy` button** copies the whole table to the clipboard; the menu has **Export/Import** to save and restore your progress, and **Save as csv/txt** to produce the shopping list.
- **View filters** (Tracks, Zones, Pads, Silkscreen, Values, References, Dark mode) help you see what is under each component. The **Netlist** tab highlights a whole net (signal).
- **`Ref lookup`**: type `R23` and it points to the component's position on the board.

### List summary

**75 groups / 116 components**. The graphic logo and 13 bottom-side solder jumpers are left out of the list (see below).

| Category | Qty. | Notes |
|---|---|---|
| ICs (DIP) | 30 | **Z80** CPU (U13), **MC6847** video (U19), **AY-3-8910** sound (U21), 8 × **4116** (16 KB RAM), **6264** (U18, static RAM), 2 × **27C64** (ROM, U12/U17), **555**, 15 × 74LSxx |
| Regulator | 1 | **L7805** (U1) |
| Resistors | 26 | + 2 × **4K7** SIP-9 resistor networks (RN1, RN2) |
| Capacitors | 37 | 25 × 100 nF and the other values as listed; electrolytics from 4.7 µF to **1000 µF** |
| Diodes | 5 | **1N5819** (D2), 2 × **1N4148** (D3/D4), **5.6 V** zener (D1), generic D5 |
| Transistors | 2 | 2 × **BC548C** |
| Connectors | 9 | **9 VDC** power (J4), cassette (J1/J2), 2×25 expansion (J3), keyboard (J8), joysticks (J6/J7, 12-way), 9-pin header for the **video module** (J10) |
| Open solder jumpers | 4 | J15, X5, X13, X14 (configuration options, close with solder if needed) |

⚠ **Diode without a defined value:** `D5` (the *reset* circuit diode, next to `R26` and `C34`) appears in the BOM with the generic value `D`, as in the source schematic. A common signal diode (for example, 1N4148) should do; check the schematic (`CCE_MC-1000_Rev1_Esquema.pdf`) before buying.

⚠ **Jumpers left out of the BOM:** the bottom-side solder jumpers `X1`–`X4`, `X6`–`X12`, `X15` and `J14` are not in the list. The **closed** ones (`X1`, `X2`, `X4`, `X6`–`X9`, `X15`, `J14`) leave the factory **already bridged with copper**: there is nothing to do, and you only need to cut the bridge to change the configuration. The open ones (`X3`, `X10`–`X12`) leave the factory open.

---

## 3. Step by step to build your replica

1. **Study the BOM in the browser.** Before spending money, understand what the board does and look at the schematic PDF.
2. **Order the board.** Send `CCE_MC-1000_Rev1.zip` to a PCB manufacturer. The specifications are all in the file metadata: 2 layers, ~204 × 171 mm, 1.6 mm, no non-plated holes. Check the copper layer preview before approving production.
3. **Buy the components.** Use the `Save as csv` / `Copy` buttons of the BOM to produce the shopping list. Period ICs (Z80, MC6847, AY-3-8910, 4116) and the 74LSxx can take a while: start with them.
4. **Program the ROMs.** The ROM image (`mc1000.rom`, 16 KB, inside `cce_mc1000.zip`) is in the [`Roms`](../Roms) folder of the repository. Split it into two 8 KB halves and program each one into a 27C64 (U12 and U17) with an EPROM programmer; check the schematic for which half goes into each socket.
5. **Assemble the board.** Solder the components following the **silkscreen** and using the interactive drawing as reference. Tick `Sourced`/`Placed` in the HTML as you go; the progress is saved in the browser.
6. **Build the video module.** The original RF module was **not recreated**; the space for its terminals (J10) was kept. You need an AV output module with the **MC1372** IC and a **3.58 MHz** crystal; that clock also drives the processor. See the references in [`HardwareApoio`](../HardwareApoio) and in the [project README](../README.md).
7. **Validate.** Power it from a current-limited supply. Start with power (9 V at the input, 5 V at the 7805 output), then clock and reset, CPU and ROM/RAM, and only then video, keyboard and sound. For measurements, the [`boardview`](../boardview) file shows every pin and every signal of the board.

### Relevant design notes

- This is the **first revision** of the replica. It **has not been produced or tested yet**: it is not validated.
- The board was redrawn from the **phototool** and the schematic in the CCE Service Manual (without access to a physical original). The silkscreen was rebuilt from photos.
- The **pull-up resistors** that appear in the schematic but were missing from the original PCB were added.

---

## Credits

Board recreation: **Clemar Folly Jr.** — <https://x.com/clemarfolly> · <https://www.facebook.com/clemarjr>
Photos, original schematic and references: see the [project README](../README.md).
