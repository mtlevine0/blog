---
title: "IN-9 Spectrum Analyzer, Part 4: The First Working Prototype"
cover:
    image: "prototype-cover.jpg"
    relative: true
    alt: "The finished prototype on a workbench: ten IN-9 tubes glowing orange-red at different heights above a black 3D-printed body, with the wiring and circuit boards visible through its open front"
    caption: "Ten tubes, one box, no PC required."
date: 2026-12-23
draft: false
tags: ["hardware", "esp32", "firmware", "pcb", "audio", "3d-printing", "freecad", "in-9", "claude", "unconventional-displays", "product-design"]
description: "The IN-9 spectrum analyzer becomes a standalone device: an ESP32-S3 controller board, ten bands of on-board audio analysis, a phone app, and a one-piece printed body."
---

[Part three]({{< ref "posts/in-9-spectrum-analyzer/part-3-freecad-assembly" >}}) ended with seven unlit tubes in a printed frame and a pile of parts in the mail. The parts arrived, and I now have a working ten-tube display. It has its own microphone and does its own audio analysis. You plug it into 12V, press a button, and it follows whatever is playing in the room.

{{< video src="sine-wave-loop.mp4" poster="sine-wave-loop-poster.jpg" loop="true" caption="All ten tubes running the built-in sine wave mode." >}}

It also has a name: the **Spektr-10 Plasma Organ**. Spektr is the brand and 10 is the number of tubes. "Plasma organ" is a nod to the color organs of the 1960s and 70s, and a row of IN-9s does look a bit like organ pipes.

# The controller board
The [part one]({{< ref "posts/in-9-spectrum-analyzer/part-1-driver-prototype" >}}) prototype needed a PC to capture the audio, run the FFT, and send three numbers over serial. The ESP8266 on the other end was only a PWM generator, and it didn't have the pins for ten tubes anyway. The new controller replaces both.

![Render of the assembled controller board: a row of green screw terminals along the back edge, USB-C, audio and power jacks on the left, a round black microphone module in the middle, and the ESP32-S3 module on the right above three small buttons](controller-r1.jpg "Controller R1, fully populated. M1 to M5 along the back edge are the five tube modules.")

- **ESP32-S3** for the audio analysis, tube control, and Wi-Fi.
- **INMP441 digital microphone**, so it works anywhere there's music playing.
- **3.5 mm line in**, with an op-amp that mixes left and right to mono for the ESP32's ADC.
- **Ten PWM outputs** on screw terminals, grouped in pairs to match the dual-channel driver boards.
- **High-voltage enable.** One pin controls the shutdown input on the 150V boost supplies, so the firmware can turn the tubes off completely.
- **Three buttons and three LEDs.** One LED is RGB and works as a tiny level meter.

The driver boards are a new revision too. The circuit is the one from [part two]({{< ref "posts/in-9-spectrum-analyzer/part-2-ai-pcb-design" >}}), on a larger 40 × 27.3 mm board with proper screw terminals for every connection.

# Bringing it up
The first controller board took some work.

**It ran on USB but not on 12V.** The buck converter that makes 5V was dead. I replaced the chip and the board came up.

**Then I killed the ESP32.** While wiring the first tube module, I swapped the PWM and ground leads. The 3.3V rail sagged to 2.3V and the power LED went out. The most likely explanation is that the module's ground current returned through a GPIO pin and its protection diode. With the ESP32 off the board the rail recovered, so I soldered on a new one. Two wires on identical screw terminals are easy to swap, and nothing on this board prevents it.

**Line in read 0V.** The input should idle at about 1.65V. The op-amp's output was fine, but the voltage never reached the ESP32. Claude tested the pin from the firmware by driving it high, releasing it, and timing the decay. It fell in 7 µs, which looks like about 1k to ground with 10nF across it. I had swapped a 1k resistor and a 10nF capacitor that sit next to each other. Once they traded places, the input idled at 1.64V.

With those fixed, I wired up all ten tubes on the bench before putting anything in a case.

![All the electronics spread out on a blue work mat: ten IN-9 tubes lying in their bracket, five driver boards wired to them, five small boost supplies, and the controller board at the bottom with its LEDs lit](bench-bring-up.jpg "The whole display laid out on the bench. From top to bottom: ten tubes, five driver boards, five 150V boost supplies, and the controller.")

<!-- TODO: the 12V rail also collapsed below 1V when the first boost PSU was plugged into J15 (Dec 1). What was the cause? Worth a paragraph if it's a good story. -->

<!-- TODO: at 100% PWM the glow only reached ~90% of the tube, and swapping the 270 ohm resistors for 220 ohm was the suggestion. Did you do it? -->

# From sound to tubes
Everything the PC script did in part one now happens on the ESP32:

```mermaid
flowchart LR
    mic["Microphone"] --> fft["FFT → 10 bands<br/><small>62 times a second</small>"]
    line["Line in"] --> fft
    net["Computer<br/><small>over Wi-Fi</small>"] --> fft
    fft --> scale["Scaling<br/><small>auto-range · squelch · smoothing</small>"]
    scale --> pwm["10 × PWM<br/><small>20 kHz · flicker gate</small>"]
    pwm --> drv["Driver ×5"]
    drv --> tubes["IN-9 ×10"]
```

The firmware samples at 32 kHz and runs a 2048-point FFT every 16 ms. With ten tubes, each band is one octave wide:

| Tube | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Starts at (Hz) | 22 | 44 | 88 | 177 | 354 | 707 | 1.4k | 2.8k | 5.7k | 11.3k |

By default each band scales itself between its own noise floor and its own recent peak. Every tube then uses its full height, even though music has far more energy in the bass than in the treble. There's also a shared scale that shows the true balance between bands, and a fixed one that doesn't adapt at all.

{{< video src="bench-audio-test.mp4" poster="bench-audio-test-poster.jpg" caption="An early audio test on the bench, before the enclosure. Bass is on the left and treble is on the right. Music: [Funky Christmas (feat. Big Freedia)](https://music.apple.com/us/album/funky-christmas-feat-big-freedia/1539416695) by Too Many Zooz." >}}

The ten PWM channels took some thought. The ESP32-S3's usual PWM peripheral has only eight. The chip also has two motor-control PWM units with six outputs each, so the tubes run on those. The 85Hz flicker from part one is still there, and it still keeps the glow anchored to the bottom of the tube.

# Controlling it from a phone
At first I tuned everything by typing commands into a serial console. That got old, so the ESP32 now serves its own web app. On first boot it creates a Wi-Fi network, and you join it from your phone to connect the display to your home network. After that the app lives at `http://in9.local`.

![The Live tab of the web app: a tube power switch, auto power sliders, ten glowing bars, mode buttons and the choice of input](app-live.png "The Live tab, captured shortly before I added animation mode.")
{.compact}

The first version of the live view polled over HTTP and managed 5.5 updates a second. Switching to a WebSocket brought that up to 31.

Two features matter more than the rest:

- **Auto power.** Sound turns the tubes on, and a stretch of silence turns the high voltage off. These tubes are decades old and wear only while they glow, so I don't want them lit for an empty room.
- **Animations.** With no music, the tubes can run one of ten scenes, including a fireplace, a lava lamp, and a pendulum wave. An IN-9 always lights from the bottom up, so every scene had to work as ten bars of varying height.

It can also take audio directly from a computer. A small Rust program captures whatever the PC is playing and streams it to the display over Wi-Fi. This is the newest part and the least polished. In a 38-second test on my network, 1.5% of the packets were lost and the audio buffer ran dry five times.

# One printed body
Part three was all about a MakerBeam frame with five printed modules sliding into it. The tube grommets and the bracket across the top carried over, but the frame didn't. Late in the build I dropped the aluminum beams, the corner cubes, and the hardware that went with them, and replaced the whole structure with one printed body. It's easier to print and easier to assemble, and I think it looks nicer too.

The body is a single 220 mm print that stands on end and uses the full height of my printer. The driver boards clip to the back wall and the power supplies clip to the floor. The controller mounts in front of them in the same cavity, so no wire has to pass through a wall. Two end caps close it up with eight screws. One cap has the ports and the other has the logo, printed in color as part of the first few layers.

| | Part three (MakerBeam) | Prototype (one-piece) |
|---|---|---|
| Main structure | 12 beams, 8 corner cubes, 5 modules | 1 body, 2 end caps |
| Frame or cap screws | 24 | 8 |
| Board and PSU screws | 15 | 4 |

![The prototype before its control plaque was fitted, with green light from the RGB LED spilling out of the open front across the workbench](prototype-before-plaque.jpg "Before the control plaque. The RGB LED was bright enough to light up the desk.")

The front was going to be a sheet of clear acrylic. I liked seeing the wiring, so I left it open and printed a small plaque that covers only the controls. It labels the LEDs and has three flexible keys that press the buttons on the board behind it.

![Close-up of the open front: the black control plaque with MODE, HV and RESET keys on the left, and white connectors, colored wires and blue indicator LEDs on the right](front-closeup.jpg "The control plaque and the wiring next to it. The blue LEDs are the PWM indicators on the driver boards.")

The first plaque didn't work well. The keys are 8 mm apart but the buttons are only 4.5 mm apart, so the posts behind the keys had to lean. Pressing a key pushed its post sideways, and it slid off a button less than 2 mm wide. The second version has stiffer fingers that meet the buttons straight on, plus a comb that locates the plaque on the switches themselves. That one works.

An open front has an obvious downside. There's 150V in there, and you can reach it. That's acceptable for a prototype on my bench, but not for anything I'd hand to someone else.

# The noise problem
Line in worked, but quiet songs left the tubes dark. When I paused the music, static danced across the display. No squelch setting fixed both, so I stopped adjusting it and had Claude measure where the noise came from.

| Condition | Level at the ADC |
|---|---|
| Cable unplugged | 4.6 mV |
| Cable in, music paused | 7.1 mV |
| A quiet song | 12–25 mV |

The quiet song sits only slightly above the noise, so no threshold can separate the two reliably. About half of the noise is on the controller board, at or after the ESP32's ADC. The rest arrives with the cable and is probably a ground loop through the PC. The high voltage turned out to be innocent: switching the tubes on or off made no real difference.

The firmware now averages the level over 0.3 seconds before deciding whether it's quiet, and short bursts of noise no longer open the squelch. That treats the symptom. The real fix is a better input circuit, and that means a new board.

# What I'd change
The prototype does what I set out to build in September: a row of neon columns that moves with the music. Building it also made the next list easy to write:

- **Less wiring.** Every tube module needs its own PWM, 12V, ground, and high-voltage connections, all cut and screwed down by hand.
- **Connectors that only fit one way.** I've already paid for that lesson with an ESP32.
- **A cleaner line input.**
- **A closed front**, so the high voltage is out of reach.

The next revision is already underway, and I'll cover it in part five.
