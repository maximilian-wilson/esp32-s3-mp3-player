# esp32-s3-mp3-player


This is a slim portable music player with a custom PCB made in Kicad. It features a round touchscreen and a
spinning vinyl GUI, inspired by 2000s players like the iPod Classic.
<img width="2128" height="1208" alt="mp3 player" src="https://github.com/user-attachments/assets/39e3fa59-96a8-4238-9c44-d81813df22e2" />


**Status:** PCB routed and passing design rule checks. Not yet manufactured.

## Features
- Album art shown as a spinning record, with spin-to-scrub on the touchscreen
- Round button pad for menus, plus side volume buttons
- 3.5 mm headphone output through a PCM5102A I2S DAC brak out board
- 2000 mAh LiPo battery

## Hardware
| Part | Purpose |
|---|---|
| Waveshare ESP32-S3-Touch-LCD-1.46 | Processor - Esp-32 and touchscreen |
| PCM5102A | Headphone audio |
| 103450 LiPo, 3.7 V | Power |
| Custom PCB (KiCad 10) | Connects everything together |

[Full schematic (PDF)](mp3%20player.pdf)

## Design decisions
- **Separate DAC:** the screen board's audio chip only drives a speaker which isn't ideal on public spaces and is too quite.
- **Buttons on one pin:** a resistor network replaced the I/O expander,
  saving space and a chip.
- **Button pad, not rotary encoders:** encoders stuck out of the case too far which I think would make it impractical in the long term.

## Problems and fixes
The first version stacked the PCB and battery behind the screen, making the
case about 33 mm thick. This was due to the Waveshare screen to be on the same plane as the rest of the PCB. I redesigned it with both below the screen, joined by
a ribbon cable. The decision dissociate the screen from the PCB allowed the design to be noticeably slimmer 

## Firmware
Arduino IDE and LVGL. Code to be added.

## Next steps
- [ ] Order and test the PCB
- [ ] Finish the case
- [ ] Upload the firmware
