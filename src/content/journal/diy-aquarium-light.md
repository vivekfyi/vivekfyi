---
title: "Building a 24V WRGB Aquarium Light with ESP32 and WLED"
publishedDate: 2026-12-24
category: "project"
description: "A build log for my planted tank light, from a breadboard mistake that broke dimming to a red LED channel that took several tries to get right."
---

My old SunSun aquarium light was blindingly bright, and I couldn’t dim it. With the light stuck at full brightness, algae became a problem in my planted tank.

I wanted a light I could dial back and tune over Wi-Fi without relying on a proprietary app. Off-the-shelf programmable lights were expensive, so I built my own with 3 W star LEDs, a 24 V supply, and an ESP32 running WLED.

On paper, it looked simple. In practice, my first channel only knew how to be fully on or fully off, and the red LEDs taught me a separate lesson about current limiting.

<figure class="my-6">
  <img
    src="/images/journal/diy-aquarium-light/finished-aquarium.webp"
    alt="The light bar shining over a planted aquarium with fish, driftwood, and rocks."
    width="1440"
    height="1920"
    class="aspect-[4/3] w-full rounded-lg object-cover object-[center_54%]"
    fetchpriority="high"
    decoding="async"
  >
  <figcaption class="mt-2 text-sm text-[var(--muted)]">The finished planted tank with the light running.</figcaption>
</figure>

## What I used

- **Housing and heat sink:** I reused the original SunSun casing because it already had a good heat sink for the LEDs.
- **Controller:** ESP32 DevKit running WLED, powered through a buck converter that steps 24 V down to 5 V.
- **Light source:** 3 W white, red, green, and blue star LEDs on a 24 V supply.
- **Switching:** One IRLZ44N N-channel MOSFET per color channel in the prototype, with 10 kΩ gate pull-down resistors.
- **Current limiting:** 30 Ω and 220 Ω resistors from my parts bin during testing. The required resistance and power rating depend on the LED string and its target current.

<figure class="my-6">
  <img
    src="/images/journal/diy-aquarium-light/workbench.webp"
    alt="Individually wired star LEDs across the light fixture, with a breadboard and buck converter behind it."
    width="1440"
    height="1080"
    class="h-auto w-full rounded-lg"
    loading="lazy"
    decoding="async"
  >
  <figcaption class="mt-2 text-sm text-[var(--muted)]">The wired LED fixture on my workbench during testing.</figcaption>
</figure>

WLED uses pulse-width modulation (PWM) to dim the four analog channels. Each output controls its whole color channel together. [WLED's notes on non-addressable LEDs](https://kno.wled.ge/basics/compatible-led-strips/#non-addressable-led-strips)

## The breadboard mistake that broke dimming

The white LEDs were my first milestone. With the signal wire plugged in, the chain lit up. Pull the wire and it went dark. The brightness slider did nothing in between.

I switched WLED from PWM RGBW to PWM White, moved the signal from GPIO 16 to GPIO 18, checked for segment conflicts, and nearly did a factory reset. Then I looked at the breadboard. I had put the MOSFET legs on the wrong breadboard connections. Once I reseated the MOSFET so its pins landed on separate connected strips, the brightness slider finally worked from 1% to 100%. Next time, I’ll check continuity before changing the firmware settings.

<figure class="mx-auto my-6 max-w-sm">
  <img
    src="/images/journal/diy-aquarium-light/breadboard.webp"
    alt="A USB-powered ESP32 on a breakout board with jumper wires running to a white breadboard."
    width="900"
    height="1200"
    class="h-auto w-full rounded-lg"
    loading="lazy"
    decoding="async"
  >
  <figcaption class="mt-2 text-sm text-[var(--muted)]">The ESP32 and breadboard setup I used during prototyping.</figcaption>
</figure>

## Mapping the four channels in WLED

I call the light WRGB, but in WLED’s **PWM RGBW** setup the GPIO fields are ordered **red, green, blue, white**. Enter the GPIO numbers in that order. For a separate white output, you can configure one **PWM White** output and add a second **PWM RGB** output.

## Two MOSFETs with similar names

When I started adding color, I considered reusing an IRFZ44N with a bidirectional level-shifter board meant for I²C. The IRFZ44N is specified for low on-resistance with a 10 V gate drive, and an I²C level shifter is a poor fit for charging and discharging a power MOSFET gate at PWM speeds. [IRFZ44N specifications](https://www.infineon.com/part/IRFZ44N)

The IRLZ44N was what I used in the prototype. Infineon specifies its on-resistance at gate voltages of 4 V, 5 V, and 10 V. An ESP32 GPIO is 3.3 V, so for a permanent build I’d choose a MOSFET with on-resistance specified at 3.3 V or below, or use a suitable gate driver. [IRLZ44N datasheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-irlz44n-datasheet-en.pdf)

## The red LEDs that blinked, faded, and failed

Seven white, green, or blue LEDs in series worked in my tests. At roughly 3.0–3.2 V per LED, those strings add up to about 21–22.4 V. Red was different. With a forward voltage around 2.0–2.2 V per LED, my first string of three red LEDs needed only about 6–6.6 V across the LEDs. It lit at low brightness and failed as soon as I moved WLED to 100%.

With eight red LEDs, I got a different symptom. The string would run bright for a few seconds, go very dim for about a minute, then repeat. The MOSFET stayed cool, and I suspected the small series resistor was overheating. Eight LEDs at 2.2 V each leave about 6.4 V to drop in the rest of the circuit. At full brightness, the resistor has to dissipate the power from that voltage drop and the current through it. That’s the condition I’d use to check both the resistance and its power rating.

## A temporary fix with parts I already had

I experimented with putting white and red LEDs in series to see how much voltage the string would drop.

- **Six red and one to four white:** I saw flicker at higher brightness during these tests.
- **Six red and five white:** The flicker stopped, but the reds were very dim on 24 V.
- **Six red and four white with two 30 Ω resistors in parallel:** This gave me steady light on the bench. The pair had an effective resistance of 15 Ω, and the red and white LEDs in that string dimmed together.

That last combination was a workaround with the parts I had. Forward voltage changes with current and temperature, so those voltage estimates are only a starting point. In a second build, I’d give red a dedicated, current-limited channel so I could tune a warm sunset independently in WLED.

If I built it again, I’d test each channel at full output on the bench before putting the fixture over the tank. And if the brightness slider did nothing, I’d reach for the continuity tester before opening WLED settings.

<figure class="my-6">
  <img
    src="/images/journal/diy-aquarium-light/tank-close-up.webp"
    alt="A close-up of the planted aquarium with blue and white LEDs visible above the waterline."
    width="1440"
    height="1080"
    class="h-auto w-full rounded-lg"
    loading="lazy"
    decoding="async"
  >
  <figcaption class="mt-2 text-sm text-[var(--muted)]">A closer look at the tank with the light on.</figcaption>
</figure>
