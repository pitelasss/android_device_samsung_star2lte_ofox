# OrangeFox R12 (fox_12.1) for the Galaxy S9+ (G965F / G965N, star2lte) - Exynos 9810

OrangeFox recovery with zip64 support (flashes ROM zips larger than 4 GB).

## Kernel

`prebuilt/F` (G965F) and `prebuilt/N` (G965N): DS-ACK V1.15 kernel,
permissive (recovery only; the ROM keeps its own kernel).

## Build

Run the "Build OrangeFox star2lte" workflow in GitHub Actions. It syncs OrangeFox 12.1,
builds `recoveryimage`, repacks it into the Samsung 9810 format with
`ofox_repack.py` (DTBH in the dt slot + SEANDROIDENFORCE) and publishes to the
`builds` branch:

- `OrangeFox-star2lte.zip` - flash from any TWRP/OrangeFox; picks the F or N image
  from the bootloader name and checks it before and after flashing.
- `OrangeFox-star2lte-F.tar` / `OrangeFox-star2lte-N.tar` - Odin (AP).
