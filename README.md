# ESP-C3-13 Breakout Board

[![KiCad](https://github.com/m3y54m/pcb-esp-c3-13-breakout-board/actions/workflows/kicad.yml/badge.svg)](https://github.com/m3y54m/pcb-esp-c3-13-breakout-board/actions/workflows/kicad.yml)

A simple breakout board for the Ai-Thinker ESP-C3-13 module (ESP32-C3), designed in [KiCad](https://www.kicad.org/). It was originally designed in Altium Designer.
It brings the module's GPIOs, `EN`, `TX`/`RX`, and power rails out to two 1×10 2.54 mm pin headers, so you can plug the board into a breadboard.

## Features

- USB-C receptacle (GCT USB4105-GF-A, USB 2.0) for 5 V power and the ESP32-C3's native USB, with 5.1 kΩ CC pull-downs so it gets 5 V from standard USB-C sources.
- 500 mA resettable fuse (Littelfuse NANOSMDC050F/13.2-2) on `VBUS`, sized for the module's >500 mA peak supply recommendation.
- TLV1117LV33 low-dropout regulator (Texas Instruments, 1 A, SOT-223) that converts the 5 V input to 3.3 V for the module.
- 10 kΩ pull-up on the `GPIO2` strapping pin so the chip always starts in the expected boot mode.
- Native USB (`GPIO18` = D−, `GPIO19` = D+) connected to the USB-C connector. The same signals are also available on header `J3` through 100 Ω series resistors.
- Breadboard-friendly: the two headers are 22.86 mm (0.9 in) apart on the standard 2.54 mm grid and mount on the bottom side. The board fits a standard breadboard across the center channel and leaves one free hole next to each pin on both sides.
- 2-layer PCB, 25.51 mm × 25.51 mm.

## Project

The KiCad 10 project is in [`project/`](project):

| File | Contents |
|---|---|
| `esp-c3-13-breakout.kicad_pro` | Project settings, net classes, and design rules |
| `esp-c3-13-breakout.kicad_sch` | Schematic |
| `esp-c3-13-breakout.kicad_pcb` | PCB layout |
| `esp-c3-13-breakout.kicad_dru` | Custom design rules |
| `lib/` | Project symbol and footprint libraries (registered in `sym-lib-table` and `fp-lib-table`) |

The footprints and PCB layout follow the original Altium design closely. Changes from Rev A (Altium):

- Rev B: the pin headers mount on the bottom side; small fabrication fixes for KiCad's design rules (two vias moved by less than 0.06 mm, the USB connector's plastic pegs drilled as non-plated holes, silkscreen texts resized and centered); a `REV` marking on the top silkscreen (see [Revisions](#revisions)).
- Rev C: the micro-USB connector is replaced by a USB-C receptacle (GCT USB4105-GF-A, the same part as the [ESP32-S3-WROOM-1 breakout board](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board)) with two 5.1 kΩ CC pull-down resistors on the bottom side, and the routing around the connector is reworked. A design review also added a 10 kΩ pull-up on the `GPIO2` strapping pin, raised the fuse to 500 mA, and replaced the AMS1117-3.3 with the TLV1117LV33 (same SOT-223 footprint).

3D models come from the standard KiCad libraries.

The original Altium Designer files are available in the git history (commit `505ec35` and earlier).

## Generated Files

Generated files are not stored on `master`. The [KiCad workflow](.github/workflows/kicad.yml) builds them with `kicad-cli` on every push and pull request, and fails if ERC or DRC finds errors:

- **Latest `master` build:** published to the [`generated`](https://github.com/m3y54m/pcb-esp-c3-13-breakout-board/tree/generated) branch, which is overwritten on every push.
- **Any build:** downloadable as a workflow artifact from the [Actions](https://github.com/m3y54m/pcb-esp-c3-13-breakout-board/actions/workflows/kicad.yml) page.
- **Releases:** the Release workflow (or pushing a `rev*` tag, see [Revisions](#revisions)) attaches the fabrication files to a [GitHub release](https://github.com/m3y54m/pcb-esp-c3-13-breakout-board/releases).

The outputs are the schematic (PDF and PNG), a 3D render, Gerber and drill files, a BOM, pick-and-place positions, a STEP model, and the ERC and DRC reports. Gerber, drill, and position files use the board's top-left corner as the origin.

## Revisions

Revisions follow the drawing-revision convention of [ASME Y14.35](https://www.asme.org/codes-standards/find-codes-standards/y14-35-revision-engineering-drawings-associated-documents), with the bare board and the assembly revised separately. A revision such as **B.1** has two parts:

| Part | Meaning | Changes when | Shown on |
|---|---|---|---|
| Letter (`B`) | Bare PCB revision | Anything in the fabrication files changes: copper, drills, outline, solder mask, paste, or silkscreen. The assembly number restarts at 1. | PCB title block and the `REV` text on the top silkscreen |
| Number (`.1`) | Assembly revision | Only the schematic or BOM changes: part values, part numbers, fitted or not-fitted parts. The bare PCB can be reused. | Schematic title block, release files |

Letters run A, B, C, …, Y, AA, AB, …, skipping I, O, Q, S, X, and Z. Rev A was the original Altium Designer board with micro-USB; the KiCad version starts at Rev B.1 (micro-USB), and Rev C.1 switches to USB-C.

A schematic change that alters connections also changes the PCB, so it needs a new letter.

The revision is stored once, as the `REVISION` and `BOARD_REV` text variables in the KiCad project (**File → Schematic Setup → Project → Text Variables**). The title blocks and silkscreen read these variables, so they never need to be edited by hand.

To make a release, run the [Release workflow](https://github.com/m3y54m/pcb-esp-c3-13-breakout-board/actions/workflows/release.yml) from the Actions tab (**Run workflow**):

- **Release type:** `pre-release` creates the next `rev<revision>-rcN` tag (`revB.2-rc1`, `revB.2-rc2`, …); `release` creates `rev<revision>` (`revB.2`).
- **New revision** (optional): for example `B.2` or `C.1`. The workflow updates both text variables and commits the change first. Leave it empty to release the revision already in the project.

The Release workflow pushes the tag and runs the KiCad workflow on it, which builds the outputs and publishes the GitHub release. If the build fails, the tag is deleted again, but a revision change that the workflow already committed stays on the branch. Tags can also be created by hand: set the text variables, commit, then `git tag revB.2 && git push origin revB.2`.

### Pre-releases and releases

A release is final: once `revB.2` exists, any further change needs a new revision (`B.3` or `C.1`). Pre-releases let you order and test boards before committing to a revision:

1. Run a **pre-release** and order prototype boards from its files (`revB.2-rc1`).
2. If testing finds a problem, fix it and run another pre-release (`revB.2-rc2`). The revision stays `B.2`, and the bare PCB may change between pre-releases of the same revision.
3. When the hardware is verified, run a **release** (`revB.2`). GitHub shows it as the latest release; pre-releases are marked as such and never shown as latest.

Pre-release boards and final boards carry the same `REV` letter on the silkscreen, so keep track of which tag each fabrication order was made from.

### Revision checks

On a tag, the KiCad workflow fails if:

- the tag does not match the project revision;
- the revision does not come after the previous release (a new letter must start at `.1`);
- the bare PCB changed since the previous release or pre-release of an earlier revision, but the letter did not change.

It compares the generated Gerber and drill files, so saving the PCB without real changes does not count. Builds that are not tagged are labeled `<revision>-dev`, for example `B.1-dev`.

## Schematic

![Schematic](https://raw.githubusercontent.com/m3y54m/pcb-esp-c3-13-breakout-board/generated/schematic.png)

A PDF version is available on the [`generated`](https://github.com/m3y54m/pcb-esp-c3-13-breakout-board/blob/generated/schematic.pdf) branch.

## 3D View

![3D render](https://raw.githubusercontent.com/m3y54m/pcb-esp-c3-13-breakout-board/generated/3d-render.png)

## Datasheets

- [ESP-C3-13 module specification](docs/esp-c3-13_specification.pdf)
- [ESP32-C3 SoC datasheet](docs/esp32-c3_datasheet_en.pdf)

## License

See [LICENSE](LICENSE).
