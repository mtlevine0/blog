---
title: "Open Video Wall, Part 3: Calibrating with a Webcam"
cover:
    image: "calibration-cover.jpg"
    relative: true
    alt: "Two contrast-boosted photos of the LED wall showing plain white. Before calibration the left half is purplish, the right half is yellowish, and there are colored spots. After calibration it is a nearly even gray."
    caption: "The wall showing plain white, before and after per-LED calibration. Contrast is boosted 5x."
date: 2026-12-30
draft: false
tags: ["hardware", "python", "led", "video-wall", "reverse-engineering", "claude", "ai", "opencv", "computer-vision", "calibration", "unconventional-displays"]
description: "Pointing a webcam at the LED wall so Claude could see the results of its own experiments, then using that loop to reverse-engineer LEDVISION's configuration protocol and calibrate every LED."
---

<!-- TODO: photo of the setup. The webcam on its mount with the wall lit in the background. -->

[Part one]({{< ref "posts/video-wall/part-1-driver" >}}) replaced the piece of LEDVISION that streams video to the wall. It left two jobs in the vendor's Windows software: configuring the receiver cards and calibrating the panels. This post covers both.

Part one was slow because the cards never tell you when you got something wrong. You send a frame, then someone has to look at the wall. That someone was me. This time I pointed a USB webcam at the wall and let Claude look for itself.

# The webcam as a test instrument
The camera is a Logitech C925e, off to one side of the wall. The first job was turning it from a camera into a measuring device.

**Exposure.** HUB75 panels are scanned a few rows at a time, so a short exposure catches the panel mid-scan. At 3 ms the photo is mostly dark bands. At 33 ms the scan averages out. The colored ripples that remain are moire between the camera's pixels and the LED grid.

![The same white screen photographed at 3, 12 and 33 ms](exposure-sweep.jpg "The same white screen at three exposures. The bands are the panels' row scanning.")

**Position.** Claude's calibration script lights 288 dots, and each one blinks its own ID in binary. The camera reads the IDs back, which gives 288 matched points between LED coordinates and camera pixels. A homography fitted to those points predicts where any LED appears in the photo, with an average error of about 0.3 camera pixels. That's a fraction of one LED.

![The wall photographed at an angle, then flattened so each panel is a square with its row and column number](panel-ids-rectified.jpg "A webcam photo after correction. The camera is well off-axis, but the software sees the wall straight on.")

The rig paid off almost immediately. Claude sent red and the wall turned blue. The cards expect blue, green, red, and part one says RGB. I'd never noticed because GRID was already sending BGR, and the two mislabels canceled out.

# A smart plug as the undo button
I also put the wall's power supply on a TP-Link HS100 smart plug that Claude could control. My worry was that Claude would eventually send a card bad data and leave it in a corrupted state. My understanding was that a power cycle would recover the card as long as the bad data hadn't been saved to flash, because the card reloads its stored config when it boots. With the plug, Claude could do that itself if something went wrong while I was away.

![Front of a white TP-Link HS100 smart plug, with a power button above a single grounded US outlet](tp-link-hs100.jpg "The TP-Link HS100. The script switches it directly over the local network. Image: TP-Link.")
{.half}

Claude never needed it for a rescue. Temporary changes could be undone by resending the stored config. The plug earned its place in a different way: cutting the power is the only real proof that a setting was saved. Claude cut the power nearly two dozen times, nearly all of them to load or check something it had written to flash.

# Getting LEDVISION to talk
Claude's reference for the config protocol was LEDVISION itself, running on Linux under Wine. LEDVISION sends raw Ethernet frames through WinPcap, which needs a Windows kernel driver, so back in August we replaced that library with a shim. No packets came out. Disassembly showed why: one of LEDVISION's DLLs skips the WinPcap API, digs the driver handle out of a private struct, and calls the driver directly. The shim now intercepts that call.

![LEDVISION's test pattern on the wall, with LED1 labels in the corners](ledvision-on-wall.jpg "LEDVISION's own test pattern on the real wall, sent from Wine on Linux.")
{.half}

Sitting in the middle turned out to be more useful than getting LEDVISION to run. The shim has a pretend mode, where it logs a packet, drops it, and tells LEDVISION it was sent. LEDVISION became an oracle. Claude could change one setting, press Send with a scripted mouse click, and read exactly which bytes changed. Nothing reached the cards.

```mermaid
flowchart LR
    claude["Claude"] -- "change one setting" --> lv["LEDVISION<br/><small>under Wine</small>"]
    lv -- "packets" --> shim["Network shim<br/><small>log and drop</small>"]
    shim -- "which bytes changed" --> claude
    claude -- "try those bytes" --> card["Receiver card"]
    card --> wall["LED wall"]
    wall -- "photo" --> cam["Webcam"]
    cam -- "what it did" --> claude
```

The second half of that loop is the webcam. Once a byte looked understood, Claude sent the change to the real card, photographed the wall, and put the original config back.

![Four photos of the wall: normal, colors swapped, each half mirrored, and the top strips exchanged](config-fields.jpg "Three config bytes, each changed for a moment and photographed. The chain direction shot mirrors each card's half separately.")

The camera could also check numbers. LEDVISION says brightness level 7 gives 0.88 of full light, and the webcam measured 0.88. After Claude worked out the formula for the panel scan timing, its predictions landed within a few percent of what the camera saw.

# What the cards store
The rest came from reading the cards' flash memory:

- **Settings.** Each card holds a complete copy of LEDVISION's own settings file. The config it loads at boot is byte-identical to the packet LEDVISION sends, so there is always a known packet that undoes an experiment.
- **Gamma.** It's a lookup table, and we can now generate our own.
- **Calibration.** Every pixel has a 3×3 color matrix. Three terms are plain brightness gains for red, green and blue. The other six let each color light the other two LEDs slightly, which corrects for LEDs of slightly different hue. LEDVISION calls this chroma calibration.

The calibration was easy to recognize. One region was exactly 192 × 192 × 4 bytes, and drawn as an image it showed the calibration I'd done by hand in LEDVISION on the right half of the wall.

![Flat colored blocks: white on the left half and three muted tints on the right](stored-calibration.png "My manual calibration, read out of the cards' flash. The left card was never calibrated, so it's plain white.")
{.half}

This is where the smart plug came in. To prove a setting could be saved for good, Claude stored a red/green swap on the left card and cut the power. When the wall came back, a solid green picture showed up red on the left half. Then it restored the original and cut the power again to prove the undo. Gamma and scan timing got the same test.

All of this now lives in a small Python tool that finds the cards, backs them up, and changes settings either temporarily or permanently:

```bash
python3 ledtool.py info
python3 ledtool.py backup my-wall/
python3 ledtool.py gamma 2.4               # temporary
python3 ledtool.py timing refresh=120      # temporary
python3 ledtool.py restore                 # back to what's stored
```

<!-- TODO: decide where ledtool.py gets published (colorlightpy or its own repo) and link it here. Leave out backup/, which holds Colorlight's firmware. -->

# Calibrating the panels
LED panels don't match out of the box. Two panels showing the same gray can differ by a few percent, and your eye goes straight to the seam between them. Fixing that by hand means nudging numbers until the seams disappear.

A webcam is a poor light meter. Its lens is darker at the edges, it sees each panel from a different angle, and its response to light isn't linear. The method works around each of those:

1. **Compare only across seams.** Two strips of LEDs on either side of a seam are next to each other in the photo. Lens shading and viewing angle affect them almost equally and cancel out.
2. **Solve for all the panels at once.** The wall has 18 panels and 27 seams. Least squares finds the one gain per panel that best evens out every seam.
3. **Apply, photograph, repeat.** The camera only has to say which side is brighter. Its tone curve stops mattering as the difference approaches zero.
4. **Defocus the lens.** Blurring the image slightly cut the moire from 9–21% down to 0.4%.

```python
# d[i] is the log brightness step across seam i, between panels a and b
for i, (a, b) in enumerate(seams):
    M[i, a], M[i, b] = 1, -1
M[-1] = 1                                  # pin the overall level
gains = np.linalg.lstsq(M, np.append(d, 0), rcond=None)[0]
```

Measuring and solving takes about 40 seconds. The average mismatch at the seams fell from **2.28% to 0.45%**, and it measured 0.49% after the result was stored on the cards and the wall was power-cycled.

![Contrast-boosted photos of the wall before and after, with clear panel blocks before and much fainter ones after](panel-calibration.jpg "Before and after the first pass, with contrast boosted 4x. The blocks on the right half of the first photo follow my manual calibration.")

## White was still wrong
Solid colors looked good, but white didn't. I told Claude that white looked the worst and asked whether the calibration really held at every brightness level. It didn't. The panels had been matched in pure red, green and blue at a couple of brightness levels, on the assumption that white would follow.

There were two separate problems:

- **Two shades of green.** To the camera, the green LEDs on the left half are slightly bluer than the ones on the right. White came out purplish on one side and yellowish on the other. No brightness gain can fix a hue difference, but the color matrix can. Mixing about 6% blue into green on the right half leveled it.
- **Panels that fade early.** Five panels lose more light than the others at dark levels because they respond poorly to very short pulses. Calibration applies the same correction at every brightness, so it can't fix this one.

## Down to single LEDs
With the panels matched, what remained was unevenness inside each panel. The card stores a matrix for every pixel, so that can be corrected too, as long as the spots are real and not moire. Focus tells them apart. Moire shifts when the focus changes and real spots stay put. Maps taken at three focus settings agreed closely, so Claude corrected what they had in common.

These are the results on white after a power cycle. "Before" here means after the first pass above:

| White level (of 255) | Unevenness inside panels | Mismatch between panels |
|---|---|---|
| about 60 | 1.6% → 1.1% | 3.0% → 2.3% |
| 80 | 1.3% → 0.8% | 2.0% → 1.2% |
| about 110 | 1.2% → 0.6% | 1.5% → 1.0% |
| about 150 | 1.5% → 0.9% | 2.5% → about 1.0% |

These numbers are in linear light and the 0.45% above is in camera units, so the two can't be compared directly.

![Contrast-boosted photos of white at two brightness levels, before and after](white-before-after.jpg "White at two levels, with contrast boosted 5x. At the darker level, the panels that fade early are still visible on the right.")

## Too bright for the camera
The feedback loop also has a ceiling. Somewhere above level 150 of 255, a white screen overexposes the webcam. Once the image clips, a brighter panel and a dimmer one look the same, and there's nothing left to measure. The usual fix is a shorter exposure, but the exposure has to cover at least one full refresh cycle of the panels or the scan banding comes back. At the wall's current settings that's about 8 ms, and it's still too long for bright white.

We couldn't auto-calibrate white past that point. The highest level measured was 160. Single colors put out less light, so those were measured up to 190. The stored correction still applies at higher levels because the card uses the same matrix at every brightness, but nothing has confirmed how well the panels match up there. A neutral density filter over the lens might extend the range.

## The tradeoffs
It isn't free. Solid green got slightly worse, from 0.9% to 1.6% between panels, because white got priority. The webcam also isn't a colorimeter and sees the wall from one angle. A match for the camera isn't guaranteed to be a match for a person standing somewhere else.

# One card for the whole wall
Part one said LEDVISION didn't seem to offer a way to run the whole wall from one card. I had tried and never got it to work, so Claude had to figure out how.

The clues were in the cards' flash. The stored config on both cards already described a full 384×192 cabinet, even though each card only showed half of it. A separate page held four numbers that matched the screen area each card reports when it's discovered: left, top, right and bottom. The wiring and the card's share of the picture turned out to be two different settings, and only the second one was wrong for a single card.

I rewired all 18 panels to the right-hand card, and half the wall showed noise. That card still thought its picture started at column 192. Claude changed the stored left edge from 192 to 0, read it back to verify it, and power-cycled the wall. A photo of numbered panels confirmed that every one showed the right part of the picture. Then it joined the two cards' calibration tables into one and retuned it with the webcam. A single 5A-75B now drives all 384×192 pixels.

It turns out LEDVISION can do this after all. Claude went looking afterward, set up one 384×192 card in LEDVISION with the shim blocking the changes, and watched which packets came out. The two settings live on different tabs, and each tab has its own Send and Save buttons. Receiver Parameters describes how the panels are wired, and Receiver Mapping says which part of the picture belongs to the card. My best guess is that I only ever changed the first one.

# What went wrong
Letting an agent run experiments on real hardware needs some guardrails. I let Claude make temporary changes freely, but writing to flash needed my explicit OK. Before the first write it backed up the full flash of both cards.

Things still went wrong:

- **It erased the wrong block of flash.** Two neighboring blocks held calibration, so Claude assumed the third did too. The erase landed right next to the card's second copy of its firmware. A full comparison against the backup caught it, the backup repaired it, and the tool now checks a block's contents before erasing. The lost block turned out to be the other half of the color matrix.
- **A power cycle would have made it worse.** Saving a setting also wiped the left card's stored position in the wall. The card was still running from the copy in its memory, and cutting the power would have thrown that away. Claude caught this when it read the flash back, and repaired the data before the next power cycle. The save routine now repairs that data every time and warns against cutting the power if it can't.
- **LEDVISION was haunting the measurements.** Brightness readings would randomly jump by 40–58%. The copy of LEDVISION in the background was still drawing its own window on the wall. If you look closely at the chain direction photo above, you can make out its "LED1" label.
- **A power cycle that never happened.** A stored gamma setting seemed to have no effect after a reboot. The card reported 8 hours of uptime. The script had looked up the smart plug and never switched it. Tests now check the uptime.
- **The score looked fine and the picture didn't.** The first per-LED correction darkened a band along the edge of the wall by up to 8.5%. The scoring ignored the edges, so the numbers looked great. Looking at the picture is what caught it.

# Takeaways
The webcam made the difference. In part one, every guess about the protocol waited on me to look at the wall. With a camera in the loop, Claude could form a guess, test it, measure the result and find out it was wrong without waiting on me. Most of this work happened in a single day, and I was away for a good part of it.

It still needed me for judgment. The measurements said the calibration was good, and I could see that white wasn't. That one observation led to the color matrix fix and the per-LED correction.

# What's next
Part one listed three jobs that LEDVISION does: configuring the cards, calibrating the display and streaming video to it. For this wall, all three now work from Linux without it. `colorlightpy` streams the video, `ledtool.py` changes the settings, and the webcam scripts handle calibration.

That isn't a replacement for LEDVISION yet. It's a set of tools that know about my wall. The goal is a fully open-source replacement that works on someone else's, and a few things stand in the way:

- **Setup from scratch.** My cards were first configured in LEDVISION, and `ledtool.py` only edits what's already there. A real replacement has to take a blank card and a description of the panels and build the whole config.
- **Other hardware.** Everything here was tested on two 5A-75B cards and one type of panel. The wall's size and panel layout are written into the calibration scripts.
- **One tool.** Streaming, configuration and calibration should be one project with one interface. Calibrating a wall should be as simple as pointing a webcam at it and running a command.
- **Dark levels.** Longer light pulses fix the five panels that fade early. A test at 120 Hz instead of 240 Hz brought the mismatch at level 60 down to about 1.1%, with a risk of flicker in dark areas. Splitting the wall's three chains across six of the card's outputs should do the same at the full 240 Hz. The cost is half as many gray levels and another round of rewiring.
