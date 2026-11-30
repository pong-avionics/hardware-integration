# Pong v6 module library for KiCad 10

Use this library to place the Pong v6 receiver module in a carrier schematic and PCB. The paths below are relative to this README. Keep this directory in the location where KiCad will read it.

| Register in KiCad | Library path | Library nickname |
| --- | --- | --- |
| Schematic Editor | `symbols/pong-lib.kicad_sym` | `pong-lib` |
| PCB Editor | `footprints/pong-v6.pretty/` | `pong-v6` |

## Register the libraries

1. Open the carrier project in KiCad. In the Schematic Editor, choose **Preferences → Manage Symbol Libraries**. Select **Project Specific Libraries** to register the symbols for this project, or **Global Libraries** for all projects.
2. Click the folder button to add an existing library. Select `symbols/pong-lib.kicad_sym`, check that the nickname is `pong-lib`, and click **OK**.
3. In the PCB Editor, choose **Preferences → Manage Footprint Libraries** and select the same scope. Click the folder button and select the directory `footprints/pong-v6.pretty/`, which contains `Pong-v6.kicad_mod`. Set the nickname to `pong-v6` and click **OK**.

KiCad uses the footprint library nickname to resolve the footprint assigned to each symbol. [KiCad 10 Schematic Editor manual](https://docs.kicad.org/10.0/en/eeschema/eeschema.html) · [KiCad 10 PCB Editor manual](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)

## Place the module

1. In the Schematic Editor, press **A** and search for `Pong_v6`. Choose `pong-lib:Pong_v6` or `pong-lib:Pong_v6-breakout`, then click on the schematic to place it. Both use the carrier footprint `pong-v6:Pong-v6`. To check the assignment, hover over the symbol, press **E**, and read the **Footprint** field.
2. Wire and annotate the symbol, then save the schematic. In the PCB Editor, choose **Tools → Update PCB from Schematic** (**F8**). Review the proposed changes and click **Update PCB**.
3. Click **Close**, then click on the board to place the module footprint. [KiCad 10 schematic-to-PCB workflow](https://docs.kicad.org/10.0/en/getting_started_in_kicad/getting_started_in_kicad.html)
