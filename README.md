# NIGHT RUN 2.0

**A Commodore 64 demo by Breadbin Runner, 2026**
*64 Kilobytes. Endless Stories.*

![Night Run: a red car drives through a neon city of chips under the Breadbin Runner logo](images/night-run.png)

It starts with a blinking cursor. Then the screen rips open.

NIGHT RUN is a midnight drive through a neon city built on a motherboard. Chips are skyscrapers, capacitors line the road, and the SID tower lights up to the music, live. Then a storm rolls in, a ring of light swallows the car, and the road is gone.

## "Make this demo 10 times better"

Version 1.0 was a drive through the city, with the Breadbin Runner banner at the end. Then the AI that wrote it got a new instruction, just one sentence: *make this demo 10 times better.* This is the result. It runs for about three minutes, about twice as long as the first version, and it still fits on one floppy disk.

## Download

**[⬇ Download breadbin-night-run.zip](https://github.com/breadbin-runner/night-run/raw/main/breadbin-night-run.zip)**: the free D64 disk image and a short guide.

Using a C64 Ultimate? You can also grab the [plain D64 file](https://github.com/breadbin-runner/night-run/raw/main/breadbin-night-run.d64).

Want to compare? [Version 1.0](https://github.com/breadbin-runner/night-run/raw/main/v1.0/breadbin-night-run-v1.0.d64) is still here.

![From the ripped start screen through storm, portal, tunnel and city flight to the final banner](images/night-run.gif)

## How to run it

1. Mount `breadbin-night-run.d64` in drive 8 (1541 mode).
2. Type `LOAD"*",8,1` and press RETURN.
3. Type `RUN` and press RETURN.

After `RUN`, the demo keeps loading for about 23 seconds while the "start screen" types by itself. That is part of the show.

### What you need

- A **PAL** Commodore 64, a C64 Ultimate or an emulator such as VICE (NTSC machines are not supported)
- A 1541 drive, or true drive emulation switched on
- Turbo or CPU speed-up switched **off**: the demo is made for 1 MHz

**Please note:** the demo contains lightning and flashing colours.

Version 2.0 has been tested in VICE so far. If you run it on real hardware, please [tell us how it went](https://github.com/breadbin-runner/night-run/issues).

## What you see

| The screen rips open | The neon moon |
|---|---|
| ![Start screen torn open, road behind it](images/screen-rips-open.png) | ![Car on the road, yellow moon behind the SID tower](images/neon-moon.png) |
| **The thunderstorm** | **The data tunnel** |
| ![Rain over the chip city and a wet road](images/thunderstorm.png) | ![Car in a glowing tunnel that fills the screen](images/data-tunnel.png) |
| **The flight over the city** | **The finale** |
| ![Car flying between high-rises at sunset](images/city-flight.png) | ![Breadbin Runner banner mirrored in water, with scrolling text](images/finale.png) |

- The road runs at 50 frames per second, with a moon, changing skies, rain and lightning.
- The windows of the SID tower are an equalizer, driven by the music.
- The tunnel and the city flight fill the whole screen.
- Every new part loads from disk while you watch the one before it. The music never stops.
- At the end, the complete banner is mirrored in moving water, with a scroller in the lower border.

## Versions

- **2.0**: neon moon, thunderstorm, portal, data tunnel, city flight, new ending and new music
- **1.0**: the first night drive

## Credits

- **Idea and direction:** Breadbin Runner
- **Code, graphics and music:** Claude (AI by Anthropic)
