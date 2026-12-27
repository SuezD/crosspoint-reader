# PocketReader port (experimental)
This target ports CrossPoint to the DIY XIAO ESP32-S3 PocketReader, without
merging the old reader application. The existing firmware repository is unchanged.

## Wiring

The display and button GPIO assignments come from SuezD/PocketReader.
The microSD pins are a proposal: share MOSI and SCLK with the display, use
separate CS, and add MISO. Use a 3.3 V SPI microSD module, 3.3 V power and common ground.

| Signal | GPIO | XIAO pin |
|---|---:|---|
| SPI SCLK | 7 | D8 |
| SPI MOSI | 9 | D10 |
| EPD CS | 3 | D2 |
| EPD DC | 4 | D3 |
| EPD RST | 5 | D4 |
| EPD BUSY | 6 | D5 |
| Previous | 1 | D0 |
| Next | 2 | D1 |
| Select / power | 8 | D9 |
| SD MISO (proposed) | 43 | D6 |
| SD CS (proposed) | 44 | D7 |

USB CDC is used for logging instead of the UART on GPIO43/44.
These are UART0 pins at boot; ensure SD CS is pulled high to 3.3 V (for
example, 10 kΩ if the module does not already have a pull-up) to avoid
MISO contention. Use FAT32. No battery monitor pin has been assigned;
battery indication is hidden in the main header and reader status bar.

## Initial behaviour

- Tap previous/next to navigate; their normal press and hold events are retained.
- Tap Select once to confirm, or twice to go Back. A single tap confirms after
  the 300 ms double-tap window; a second press in that window goes Back on release.
- Hold Select for power/sleep using the existing shared-key handler. A long hold
  cancels a pending tap. The short power action cannot be remapped.
- Double-tap timing, page-key holds and menu navigation need physical testing.
- Panel is the GDEY042T81 (400x300 native, 300x400 portrait); use the GxEPD2
  controller implementation already known to work in the previous project.
  Initially use only full monochrome refresh, not grayscale or partial refresh.
- Single application partition on 8 MB flash. OTA and SD firmware updates are
  hidden because there is no second app slot. USB upload is the intended path.

## Build

Clone the CrossPoint fork and check out the port branch. Its submodule is
pinned to the matching SDK fork commit:
```sh
git submodule sync --recursive
git submodule update --init --recursive
pio run -e pocketreader
```

The full firmware build is not yet verified: dependencies could not all be
installed in the development environment. Do not flash until a complete
build succeeds. This branch is a work-in-progress hardware port.

The board profile host check verifies the selected target, framebuffer size,
shared SPI wiring, separate CS, shared select/power and absent touch/SDMMC.
On hardware, check boot and SD read/write, display orientation and polarity,
navigation/menu access, sleep/wake, and the UI at 300x400 in all four
orientations. Partial refresh is a later enhancement.
