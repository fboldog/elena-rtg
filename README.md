# Elena RTG

An open-hardware RTG graphics card for Amiga Zorro II slots. A Sipeed Tang Nano 20K module
(Gowin GW2AR-18 FPGA) with a carrier board, with HDMI/DVI output up to 1360×768.

The goal is a cheap, hand-solderable card built from parts that are still in production.

![Rev 2 carrier board](docs/images/rev2_pcb.png)

*Rev 2 carrier (KiCad render). The Tang Nano 20K is in the middle; the optional USB host
module goes in the Core2350B sockets (U11, right) or at the Pico footprint (U14, top).*

## Main features

- **Zorro II card** with Autoconfig and a 4 MB board, working in an A2000 (Zorro II slots of an A3000 or
  A4000 should work too)
- **HDMI output** (DVI-compatible), 8 MB of video memory
- **Screen modes**: 640×480, 800×600, 1024×768 and 1280×720 at 60 Hz; 848×480 (16:9); 1360×768 and
  1280×800 at 56 Hz
- **Colour depths**: 8-bit palette and 16-bit RGB565 in every mode, 32-bit up to 800×600
- **2D blitter**: fill, copy, text (colour expansion), invert, patterns, lines and ellipses
- **Hardware cursor**: 64×64, 3 colours
- **Display padding**: shows 4:3 modes with black borders on wide monitors that don't switch to 4:3
  automatically (unfortunately most of them)
- **Drivers**: A native PrismRTG driver and a Picasso96 `.card` driver

## Examples
Early demo via [Amiberry Zorro2 HWLink](https://github.com/fboldog/zorro2-amiberry-hwlink)

https://raw.githubusercontent.com/fboldog/elena-rtg/refs/heads/main/docs/videos/zorro2rtg-with-nano20k-final.mp4

or 

https://clip.place/w/mQnxJ9eP2aFb8wrAajYt4S



## Optional features

These need the USB host module on the carrier (Waveshare Core2350B, or a Raspberry Pi Pico or Pico 2):

- **USB keyboard and mouse** through a 4-port hub, working from power-on (driver in the card's boot ROM)
- **JPEG decoding** on the card, with a JPEG datatype
- **MP3 decoding** on the card: an MP3 datatype, an `mpega.library` for MP3 players and an MHI driver.
  This takes the decoding load off the Amiga's CPU.

These need only the card:

- **HDMI audio**: 48 kHz stereo through an AHI driver
- **JPEG decoder in the FPGA**, as a gateware build option (not stable)

## Settings app

`ElenaRTGPrefs` sets the card up and shows its state: display padding, HDMI audio, JPEG and MP3 options,
and the card's tests.

![Settings, Display page (MUI)](docs/images/prefs_display.png)

![Settings, Card info page (MUI)](docs/images/prefs_info.png)

## Requirements

- An Amiga with a Zorro II slot and a 68020 or better, running AmigaOS 3.x
- Picasso96 or PrismRTG
- AHI for HDMI audio

## License

The P96 driver, Amiga tools and gateware are GPL-3.0-or-later.
