# Celestial Reverb for Qu-Bit Aurora

*Alternative firmware for the Qu-Bit Aurora, by Miguel Oliveira.*
*Version 1.0, released on 13 December 2026.*

![Celestial Reverb: 8 ambient reverbs for the Qu-Bit Aurora](images/celestial-reverb-version1_0-thumbnail.png)

Celestial Reverb turns the Aurora into a reverb for ambient music: soft, wide, celestial tails.

- **Eight tanks** (Shift + Mix): Halo, Aether, Abyss, Frost, Strings, Piano, Chapel and Relic. Four sky tanks with long tails and four earth tanks with short spaces. Three of them (Frost, Strings and Piano) are also sound generators that play on the notes you play.
- **Six modifiers** (Shift + Reverse): Descend, Ascend, Horizon, Pulse, Reverse and Clock. They work on every tank; Pulse and Clock follow a tempo (a clock on the Reverse gate, or tap tempo).
- **Freeze, Purge and Reset**, and a hidden DJ filter (Shift + Blur).

## Download

**[Download Celestial Reverb 1.0](https://github.com/MiguelOli8/celestial-reverb-aurora/releases/latest)**: under *Assets*, choose `Celestial-Reverb-1.0.zip`.

The zip contains the firmware (`CelestialReverb-1.0.bin`), the manual in English (PDF) and, in the *Other languages* folder, the manual in Portuguese, Spanish, French and Welsh.

## Installing

1. Copy `CelestialReverb-1.0.bin` to a USB stick. It must be the only `.bin` file on the stick.
2. With the rack off, plug the stick into the Aurora.
3. Turn the rack on. The Aurora installs the firmware and starts up in Celestial Reverb.

To go back to the original firmware, do the same with the official `.bin` from the Qu-Bit website.

## First patch

To feel the Halo right away: on the Halo tank, set every knob to noon, except **Warp**, at 10 o'clock. Press **Reverse** to turn on the **Descend** modifier. Play single notes.

## Manual

Read it online:
[English](manual/MANUAL-EN.md) · [Português](manual/MANUAL-PT.md) · [Español](manual/MANUAL-ES.md) · [Français](manual/MANUAL-FR.md) · [Cymraeg](manual/MANUAL-CY.md)

The PDF versions are in the download.

## About

Celestial Reverb is an independent project, made with the Aurora SDK that Qu-Bit shares with the community. It has been tested thoroughly on the module, and you can always go back to the original firmware the same way you installed this one.

**How it was made.** I'm a programmer, working with SQL for database management, but not a C++ or DSP developer, so I wrote this firmware with the help of AI coding tools. The design, the choices and the sound are mine: every tank and every knob was tuned by ear on my own Aurora, one change at a time, and nothing went in before it worked on the module.

The firmware includes third-party software (libDaisy and DaisySP by Electrosmith, and others), listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
