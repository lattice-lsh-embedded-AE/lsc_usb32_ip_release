# Lattice USB 3.2 Device Controller for CertusPro-NX100 - Releases

This repository is the release index of the Lattice USB 3.2 Gen1 / Gen2 device
controller for CertusPro-NX100 (`LFCPNX-100-9LFG672C`). The deliverables
themselves are attached to the GitHub Release page of each tag; this
repository records what each release contains and which versions belong
together.

## Release Contents

Each release (tag `vX.Y.Z`, same number as the IPK) carries these assets:

| Part | Asset | Description |
|------|-------|-------------|
| IPK | `lsh_usb32_dev_controller_<ver>.ipk` (`lsh_cpnx_usb3_dev_controller_<ver>.ipk` in 0.4.0, `usb3_dev_controller_<ver>.ipk` up to 0.3.2) | Encrypted controller RTL, `lsc_usb` firmware driver (C) and example constraints (`.pdc`). Install in Radiant / Propel. |
| Evaluation projects | `lsc_usb32_eval-<design_ver>.zip` | Ready-to-build designs: `x1` (Gen1, Gen2x1, USB 2.0) and `x2` (Gen1, Gen2x1, Gen2x2, USB 2.0), UVC + DFU + EP0 device control (UVC + CDC + DFU up to design 0003). |
| Demo images | `lsc_usb32_eval_x1_*_<design_ver>.bit`, `lsc_usb32_eval_x2_*_<design_ver>.bit`, `usb3_eval_*_<design_ver>.mem` | Prebuilt x1 / x2 bitstreams and firmware memory image of the evaluation design, used by Quick Demo. |
| USB Tools | `lsc_usb32_tools_<ver>_<hash>_win64.zip` | Windows tools: UVC streaming, device console (EP0 control or CDC), DFU firmware update, test suite. |
| Documents | `*.pdf` | IP User Guide, Tools User Guide, Quick Demo Usage. |
| Test Report | `test-report/` | Class-function reports (USB Tools) and USB-IF Chapter 9 reports of the evaluation design, with a summary README. |

## Version Compatibility

| Release | IPK | Controller | Driver | Register ABI | Eval design | Tools | Radiant |
|---------|-----|------------|--------|--------------|-------------|-------|---------|
| v0.5.0 | 0.5.0 | 0x0303 | 0x0103 (v1.3) | 0x0101 | 0004 | 0.6.8 | 2026.1 |
| v0.4.0 | 0.4.0 | 0x0302 | 0x0102 (v1.2) | 0x0101 | 0003 | 0.5.12 | 2026.1 |
| v0.3.2 | 0.3.2 | 0x0301 | 0x0101 (v1.1) | 0x0100 | 0002 | 0.5.5 | 2026.1 |

- The IPK, controller and driver versions are independent numbers; an
  evaluation project is only valid with the IPK listed in its row.
- Firmware must be built against the same register ABI as the IPK; the
  driver checks it at `lsc_usb_init`.

## Repository Layout

| File | Purpose |
|------|---------|
| `README.md` | This overview and the compatibility table. |
| `RELEASE_NOTES.md` | Changes, known issues and test status per release. |
| `manifest.yml` | Per release: every asset, its version and the source tag / commit it was built from. |

## Hardware

- Lattice CertusPro-NX100 board, `LFCPNX-100-9LFG672C`
- USB 3.2 SerDes Quad 0 CH2 / CH3, Type-C via FUSB301 and PS8828 re-timer
- USB 2.0 via USB3320 ULPI PHY (DFU only)

## Getting Started

1. Download the assets of the latest release from the Release page.
2. Follow **Quick Demo Usage** to program the evaluation bitstream and run the
   demo with the USB Tools.
3. To integrate the controller into your own design, install the IPK and
   follow the **IP User Guide**.
