# Celestial Reverb — Manual

*Alternative firmware for the Qu-Bit Aurora, by Miguel Oliveira.*  
*Version 1.0, released on 13 December 2026.*

*[Português](MANUAL-PT.md) · [Español](MANUAL-ES.md) · [Français](MANUAL-FR.md) · [Cymraeg](MANUAL-CY.md)*

![The eight tanks](panels/oito-modos.png)

---

## Contents

1. [What it is](#1-what-it-is)
2. [Installing](#2-installing)
3. [The panel at a glance](#3-the-panel-at-a-glance)
4. [First steps](#4-first-steps)
5. [Choosing the tank: Shift + Mix](#5-choosing-the-tank-shift--mix)
6. [The sky tanks](#6-the-sky-tanks): Halo, Aether, Abyss, Frost
7. [The earth tanks](#7-the-earth-tanks): Strings, Piano, Chapel, Relic
8. [The generator tanks: Frost, Strings and Piano](#8-the-generator-tanks-frost-strings-and-piano)
9. [Freeze, Purge and Reset](#9-freeze-purge-and-reset)
10. [The modifiers: Shift + Reverse](#10-the-modifiers-shift--reverse)
11. [Tempo: Pulse and Clock](#11-tempo-pulse-and-clock)
12. [The filter: Shift + Blur](#12-the-filter-shift--blur)
13. [The lights](#13-the-lights)
14. [Special start-ups](#14-special-start-ups)
15. [Recipes](#15-recipes)
16. [Specifications](#16-specifications)

---

## 1. What it is

Celestial Reverb turns the Aurora into a reverb for ambient music: celestial, ethereal sounds for slow playing, for generative music, or for giving space to any voice in the rack.

There are two families of choices, and it helps to know them by name:

- **The tanks** (Shift + Mix): the reverb itself. Eight spaces, each with its own character, its own colour and its own role for each knob.
- **The modifiers** (Shift + Reverse): six ways to act on the chosen tank: make it fall, rise, breathe, play backwards or move in time. The **Reverse** button turns the chosen modifier on and off.

You say it like this: *"on the Halo tank, turn on the Horizon modifier"*.

### Three kinds of tank

The eight tanks fall into three kinds, each with its own way of playing:

- **Long reverbs** (Halo, Aether, Abyss): huge spaces and tails that can last up to 30 s. Whatever comes in turns into sky: blooming octaves, growing clouds, a choir at the bottom of the sea.
- **Reverb + sound generator** (Frost, Strings, Piano): a reverb tank with a **generator** inside. The module listens to the notes you play and **creates new sounds on those notes**: particles of light, a harp and violins, a felt piano. They play **generatively** (on their own, at random, when the music calls for it) or **in time**, with the Clock modifier (the notes are born on the beats). They never leave your harmony. With Atmosphere at zero, the generator falls silent and they are a normal reverb (see [section 8](#8-the-generator-tanks-frost-strings-and-piano)).
- **Short, intimate reverbs** (Chapel, Relic): small, close spaces that dress the sound without drowning it. A stone chapel with echoes that come and go, and the plate and spring of the old studios.

| Kind | Tank | Subtitle | In a few words | Colour |
|---|---|---|---|---|
| **Long reverb** | **Halo** | *golden shimmer* | a wide, luminous hall with blooming octaves | ![](cores/tank-halo.svg) gold |
| | **Aether** | *a palette of skies* | a large, clear cloud with five skies | ![](cores/tank-aether.svg) sky blue |
| | **Abyss** | *voices from the deep* | the ocean floor, with a choir that transforms | ![](cores/tank-abyss.svg) crimson |
| **Reverb + generator** | **Frost** | *crystals of light* | a long reverb that generates particles of light on your notes | ![](cores/tank-frost.svg) ice silver |
| | **Strings** | *the singing strings* | a room that generates a harp (and violins) on your notes | ![](cores/tank-strings.svg) emerald green |
| | **Piano** | *a piano in the mist* | a room that generates a felt piano improvising over your harmony | ![](cores/tank-piano.svg) amber |
| **Short reverb** | **Chapel** | *stone echoes* | a stone chapel: echoes that come and go | ![](cores/tank-chapel.svg) rosy salmon |
| | **Relic** | *an ode to classic studio reverbs* | the plate and spring of the old studios | ![](cores/tank-relic.svg) champagne |

On Shift + Mix the tanks come in this order: Halo, Aether, Abyss and Frost on the left half of the knob (the **sky**: the long tails); Strings, Piano, Chapel and Relic on the right half (the **earth**: the short spaces).

A few ideas run through the whole module:

- **Never harsh.** Every tank was tuned to sound beautiful at any knob position. Turn everything to maximum and the sound gets big, not aggressive.
- **Every knob changes something you can hear.** The roles change from tank to tank, but the logic stays similar: **Blur** shapes the texture, **Atmosphere** adds the tank's "something more", and **Warp** changes the colour or the pitch.
- **The lights tell you what is going on.** Each note launches a point of light, each tank has its colour, and each knob has a visual echo.

---

## 2. Installing

1. Copy the `.bin` file from the package (for example, `CelestialReverb-1.0.bin`) to a USB stick. **It must be the only `.bin` file on the stick.**
2. With the rack off, plug the stick into the Aurora.
3. Turn the rack on. The Aurora installs the firmware and starts up in Celestial Reverb.

The chosen tank and modifier are saved: after you turn the rack off, the module comes back as it was. The filter is not saved: it always starts off.

**To go back to the original Qu-Bit firmware**, do the same with the official `.bin` (for example, version 1.4.4).

---

## 3. The panel at a glance

![The panel (Halo)](panels/modos/1-Halo-escuro.png)

### Knobs (each with its own CV input, which adds to the knob)

| Knob | What it does, in general | With Shift |
|---|---|---|
| **Time** | How long the reverb lasts. On the sky tanks, 1 s to 30 s; on the earth tanks, each tank has its own range | — |
| **Reflect** | The size of the space (and, on some tanks, the stereo width) | — |
| **Blur** | The texture. This is the knob that changes role most from tank to tank | **The filter** (see [section 12](#12-the-filter-shift--blur)) |
| **Mix** | Dry/wet | **Chooses the tank** |
| **Atmosphere** | Each tank's "something more": shimmer, bloom, song, particles, strings, piano notes, distance, pre-delay | — |
| **Warp** | The colour or the pitch: octaves, skies, materials, vowels. The CV input is **V/oct** (1 V = 12 semitones = one fifth of the knob) | — |

### Buttons

| Button | On its own | With Shift |
|---|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Freezes the tail (and releases it again) | **Purge**: clears the tail in 0.3 s. Hold 3 s: **Reset** |
| ![](cores/painel-reverse.svg) **Reverse** | Turns the chosen modifier on and off | **Chooses the modifier** (see [section 10](#10-the-modifiers-shift--reverse)) |
| **Shift** | — | Hold it and turn **Mix** (tank) or **Blur** (filter), or press **Reverse** (modifier) or **Freeze** (Purge and Reset) |

### Gate inputs

| Gate | What it does |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Each gate turns Freeze on or off |
| ![](cores/painel-reverse.svg) **Reverse** | With the **Pulse** and **Clock** modifiers, it is the clock. Otherwise, each gate launches a point of light (so the lights can follow a sequencer) |

### Audio

- **Stereo input.** The reverb receives the sum of both inputs (mono); the dry sound stays stereo.
- **Stereo output.** The sum of dry and reverb goes through a soft limiter: the module does not distort, even with hot inputs and long tails.
- **Noise gate on the input.** With no sound coming in, the reverb stays silent instead of turning the background noise into an endless tail.

---

## 4. First steps

1. Patch a voice (an oscillator with an envelope, a synth, a guitar) into the input, and the outputs into your mixer.
2. The module starts on **Halo** (or on the last tank you used).
3. **To feel the Halo right away:** set every knob to noon, except **Warp**, at 10 o'clock. Press **Reverse** to turn on the **Descend** modifier (it is the one selected out of the box). Play single notes.
4. Turn up **Atmosphere**: the octaves start to bloom after each note. Past 50%, the sky opens.
5. Turn **Warp** slowly: to the right, the halo rises; to the left, it gains an octave below.
6. Press **Freeze**: the tail hangs in the air and you can play over it.
7. **Shift + Freeze** clears the tail, so you can start again.

Then try other tanks with **Shift + Mix** (next section).

---

## 5. Choosing the tank: Shift + Mix

1. Hold **Shift**.
2. Turn **Mix**. The knob is split into eight zones, in the order of the table in [section 1](#1-what-it-is): the left half is the **sky**, the right half is the **earth**.
3. While you choose, the whole arc lights up in the tank's colour, and the colour glides from one tank to the next.
4. Let go of **Shift**. The arc double-pulses in the new tank's colour, the old tail fades out in 0.3 s and the new tank starts clean. Freeze turns off and the filter goes back to off.

A few details:

- **Mix pick-up.** While you choose, Mix stops controlling dry/wet. When you let go of Shift, Mix stays at its old value until the knob passes through it again. That way the volume never jumps.
- **Tapping Shift does not change the tank.** Mix has to move a little with Shift held to count as a choice. You can use Shift for Purge or for the modifiers without worry.
- **The tank is saved** and comes back the same when you turn the rack on.

---

## 6. The sky tanks

The four tanks with long tails: three long reverbs (Halo, Aether, Abyss) and one long reverb with a generator (Frost). **Time** goes from **1 s to 30 s**, on a curve that gives more resolution to the short times.

### 6.1 Halo — *golden shimmer*

![Halo](panels/modos/1-Halo-escuro.png)

**A long reverb.** A wide, luminous hall. The octaves bloom after the note: the note sounds clean first and the octaves arrive afterwards, one by one, like a rising staircase. It is the first tank, the one where Celestial Reverb began, and the way into the module.

| Knob | On Halo |
|---|---|
| **Time** | The decay, from 1 s to 30 s |
| **Reflect** | The size, from a large hall to a huge one. As you turn it, the pitch drifts slightly, as on tape |
| **Blur** | **The mist.** At zero, off: Halo in sharp focus. As you turn it up, the notes dissolve: the attack blooms into a cloud and the note lights up slowly inside the halo (up to about 1.5 s at the end of the knob). At the very end, the highs gain a crystal sheen |
| **Mix** | Dry/wet |
| **Atmosphere** | **The shimmer**: the octaves cascade upwards inside the tail. At zero, a clean hall. **From 50 to 100%, the sky opens**: the octaves bloom more slowly (some arrive only after 0.7 s), the tail gets longer and the octaves softer. Vaster, never brighter or louder |
| **Warp** | **The halo's register.** At the centre, pure Halo. To the right, the halo rises: first an octave up, then the octave and fifth, finally two octaves up, diffuse and inside the tail itself. To the left, an octave below, warm, like an organ |
| **Freeze** | The tail freezes, stable forever. The shimmer stops creating new octaves: the sheen already there hangs in the air |

**The lights:** gold. Atmosphere pulls the gold towards a rosy tone (aurora). Warp pulls it towards a pale white-gold on the right and a deep amber on the left.

**With Clock:** the shimmer blooms on the beat. The octave lights up just after each beat and fades until the next one.

### 6.2 Aether — *a palette of skies*

![Aether](panels/modos/2-Aether-escuro.png)

**A long reverb.** A large, clear cloud, inspired by the Clouds reverb. Warp travels through five different skies.

| Knob | On Aether |
|---|---|
| **Time** | The decay, from 1 s to 30 s |
| **Reflect** | The size of the cloud |
| **Blur** | **The substance.** From 0 to 50%, from smooth to dense and bright. From 50 to 100%, the cloud plays **backwards** |
| **Mix** | Dry/wet |
| **Atmosphere** | **The bloom.** After the note, the cloud grows for a few seconds before it falls |
| **Warp** | **The sky**: **Clear**, **Silk** (a chorus), **Aurora** (an octave up), **Abyss** (an octave down), **Storm** (the cloud sways). A slow LFO on the CV makes the cloud travel through the skies |
| **Freeze** | The cloud freezes |

**The lights:** sky blue. Warp pulls it towards turquoise and Atmosphere towards a soft violet. When you change sky with the knob, the first LEDs pulse: 1 to 5, the number of the sky.

**With Clock:** the cloud swells on each beat (about 3 dB, subtle; more with more Atmosphere).

### 6.3 Abyss — *voices from the deep*

![Abyss](panels/modos/3-Abyss-escuro.png)

**A long reverb.** The ocean floor: dark, deep, with a choir that transforms as you go down.

| Knob | On Abyss |
|---|---|
| **Time** | The decay, from 1 s to 30 s |
| **Reflect** | The size (and the time between the sonar echoes) |
| **Blur** | **The sonar.** The note comes back in dark echoes, from side to side, like a submarine's sonar pings, and sinks into the cloud. From no echoes to many blurred ones |
| **Mix** | Dry/wet |
| **Atmosphere** | **The song.** The tail gains a voice, unpitched, that moves slowly from a low "ooh" through "oh" to "ah" and back (about 11 s). The knob sets how much of the cloud sings, without changing the volume |
| **Warp** | **The descent.** The choir at the surface, full; then it opens, sinks and dissolves. It is continuous: every position sounds different |
| **Freeze** | The deep freezes |

**The lights:** crimson (at the bottom of the sea, red is the first colour to disappear). Warp darkens it to wine. With the song, the colour breathes with the vowels: lighter and rosier on "ah", darker on "ooh".

**With Clock:** the sonar echoes lock to the tempo, and the ping-pong becomes regular.

### 6.4 Frost — *crystals of light*

![Frost](panels/modos/4-Frost-escuro.png)

**A long reverb and a generator of particles of light.** The tank is a "constellation" reverb (a tail made of twinkling points); inside it, the generator creates tiny particles from the last second of sound, tuned by Warp: stardust glittering over your notes. It plays **generatively** (the particles are born at random, denser or sparser depending on Atmosphere) or **in time**, with the Clock modifier (one particle on the beat and a cascade after it). With Atmosphere at zero, it is just the reverb (see [section 8](#8-the-generator-tanks-frost-strings-and-piano)).

| Knob | On Frost |
|---|---|
| **Time** | The decay, from 1 s to 30 s |
| **Reflect** | The size, and how wide the particles spread in the stereo field |
| **Blur** | **Particle size**: from tiny, unpitched glitter to pitched droplets |
| **Mix** | Dry/wet up to 50%. From 50 to 100%, your note leaves the reverb and only the particles remain |
| **Atmosphere** | **Density.** At zero, just the reverb. Then from scattered particles (one per second) to continuous dust |
| **Warp** | **The particles' pitch**, with the note at the centre: octave below → half an octave below and half on the note → **the note** → octave above → octave above and octave plus a fifth |
| **Freeze** | The reverb and the memory freeze; the particles keep glittering over what is left |

**The lights:** ice silver. Each particle makes an LED glint white, like a star. Warp pulls the colour towards steel blue on the left and a pale lilac on the right.

**With Clock:** one particle exactly on the beat, and a cascade right after it.

**Lovely spots:**
- **Mix at maximum, Blur high and Warp at the centre**: fragments of the original note glittering among the particles.
- **Mix at maximum and Atmosphere low**: just the clicks, the glitter and the crystals, without the note.
- **Frost + Freeze**: the note freezes in memory and the particles keep being born from it, endlessly.
- **Frost + the Reverse modifier + Freeze**: the particles and the frozen tail play backwards, endlessly. The grains swell instead of fading.

---

## 7. The earth tanks

The four tanks with short spaces: two reverbs with a generator (Strings and Piano, each with its own room) and two short, intimate reverbs (Chapel and Relic). Each has its own **Time** range.

### 7.1 Strings — *the singing strings*

![Strings](panels/modos/5-Strings-escuro.png)

**A room reverb and a string generator: an invisible harp.** The module listens to which notes the music is playing (and remembers the last few seconds) and plays loose strings on those notes: plucked (harp, koto) or bowed (violins floating in the air; cellos with Warp low). It plays **generatively** (the strings are born at random, when the music calls for it) or **in time**, with the Clock modifier (the strings are born on the beats). It works in any key, with no setup. When the music stops, the strings thin out and fall silent about 3 s after the silence. With Atmosphere at zero, the generator falls silent and the room remains, an intimate reverb (see [section 8](#8-the-generator-tanks-frost-strings-and-piano)).

| Knob | On Strings |
|---|---|
| **Time** | Reverb only: the room's decay, from 0.8 s to 8 s. With the generator: how long each note lasts, from 0.4 s to 4 s (when bowed, also how long it takes to swell) |
| **Reflect** | The space: from a small, close room to a large room where the strings dissolve; and the stereo spread |
| **Blur** | **The gesture**: plucked (harp, nylon koto) → soft attack → bowed (the note swells, sustains and fades, with the warmth of a violin body) |
| **Mix** | See [section 8](#8-the-generator-tanks-frost-strings-and-piano) |
| **Atmosphere** | At zero, reverb only. From 2% up, how many strings: from one now and then to a dense cloud |
| **Warp** | **The strings' octave**, with the note at the centre: octave below → below and the note → **the note** → the note and above → octave above |
| **Freeze** | Reverb only: the room freezes. With the generator: the notes heard are kept and the strings keep being born: a generative harp over the frozen chord |

**The lights:** emerald green, from milky (plucked) to clear (bowed). Each string lights the LED for its note (C and C# on the 1st, …, A# and B on the 6th): a chord lights scattered LEDs, and the pattern changes with the harmony. Plucked notes give a white spark.

**With Clock:** the strings are born on the beats: none, one, or a strummed chord of up to three strings.

**Lovely spots:** loose harp (Blur at zero, Atmosphere low); soft fingers (Blur at the middle); violins (Blur at maximum, Reflect high); cello (Warp to the left, bowed).

### 7.2 Piano — *a piano in the mist*

![Piano](panels/modos/6-Piano-escuro.png)

**A room reverb and a piano generator: an invisible felt piano**, recorded up close, slowly improvising over what you play. It only plays the notes it hears: it never leaves your harmony, and without music it falls silent. It plays like a person: phrases of 2 to 6 notes separated by silences, the dynamics swelling or fading, sometimes two notes together. It plays **generatively** (the phrases are born at random, when the music calls for it) or **in time**, with the Clock modifier (the notes are born on the beats). With Atmosphere at zero, the generator falls silent and the wooden room remains, an intimate reverb (see [section 8](#8-the-generator-tanks-frost-strings-and-piano)).

| Knob | On Piano |
|---|---|
| **Time** | Reverb only: the room's decay, from 0.8 s to 8 s. With the generator: **the pedal**, how long the notes ring, from 0.5 s to 8 s |
| **Reflect** | The room: from small and close (wooden walls right beside you) to large and open |
| **Blur** | **A palette of sounds**: **breath** (the note fades in, no attack) → **felt** (muffled, intimate) → **open piano** (bright) → **piano with bell** → **celesta** (sweet metal bells) |
| **Mix** | See [section 8](#8-the-generator-tanks-frost-strings-and-piano) |
| **Atmosphere** | At zero, reverb only. From 2% up, how many notes: from a phrase now and then to a slow rain |
| **Warp** | **The register**, with the note at the centre: octave below → below and the note → **the note** → the note and above → octave above |
| **Freeze** | Reverb only: the room freezes. With the generator: the notes heard are kept and the piano keeps improvising over them |

**The lights:** the colour follows Blur: dusty pink (breath) → honey (felt) → amber → ivory (open) → pearl (celesta). Each note lights a cream dot on the LED for its pitch, with a small spark at the hammer strike.

**With Clock:** the notes are born on the beats. The phrases and the silences stay the same, but counted in beats.

### 7.3 Chapel — *stone echoes*

![Chapel](panels/modos/7-Chapel-escuro.png)

**A short, intimate reverb.** Clapping in an empty chapel: the walls answer. A clear echo on each side, bouncing between them; with each bounce it gets darker, wider and softer, until it melts into the stone tail.

| Knob | On Chapel |
|---|---|
| **Time** | How long everything lasts (the tail and the echoes), from 0.2 s to 4 s |
| **Reflect** | **The distance to the walls**: from a quick echo (45 ms, a stone cell) to separate echoes (300 ms, a large chapel: "hello… hello…") |
| **Blur** | **The tape**: clean (marble: sharp, bright echoes) → tape (the echoes waver and warm up) → worn cassette (they waver a lot, lose lows and highs and sometimes drop out). Each echo goes back through the tape: each one more worn than the last |
| **Mix** | Dry/wet |
| **Atmosphere** | **The distance**: close, strong and sharp echoes; far, a silence first, no attack, almost only tail, as if the sound came from another room |
| **Warp** | **The chapel's voice**: the echoes sing a vowel, without changing the pitch. At the centre, the normal chapel. To the left, "oh" then "ooh" (dark and round); to the right, "ah" then "eh" (bright, a distant choir). A slow LFO on the CV moves from vowel to vowel |
| **Freeze** | Everything freezes: the echoes keep coming and going forever |

**The lights:** rosy salmon. Each note launches a light that bounces between the walls in time with the real echoes, each time further in. With Atmosphere, the light moves away and a candle remains at the back, flickering.

**With Clock:** the echoes lock to the tempo: the beat divided by 2, 4, 8 or 16 (Reflect chooses the division).

**Lovely spot:** marble (Blur at zero) with Reflect high: separate echoes that ring for a long time and melt into the tail.

### 7.4 Relic — *an ode to classic studio reverbs*

![Relic](panels/modos/8-Relic-escuro.png)

**A short, intimate reverb**, a tribute to the classic studio reverbs: the steel plate, the gold foil and the spring. It starts at once, dense, with no separate echoes, silky highs and little low end: the "honest" reverb for voices, pads and single notes.

| Knob | On Relic |
|---|---|
| **Time** | The decay, from 0.5 s to 8 s |
| **Reflect** | The size of the plate and the stereo width |
| **Blur** | **Studio ducking.** At zero, off. As you turn it up, the plate shrinks back while you play and opens up in the pauses: melodies stay clear, even with long tails. It is a classic mixing trick. With Blur high and Mix at maximum, the plate drops quite a lot while you play (about 11 dB): that is the effect, not a loss of volume |
| **Mix** | Dry/wet |
| **Atmosphere** | **Tape pre-delay**, from 0 to 150 ms (separates the note from the tail), with very light wow and flutter |
| **Warp** | **The material**, continuous: steel sheet (left: wide and silky) → gold foil (centre: smaller, denser and brighter) → spring (right: the dark, singing "boing" of the spring, with the plate underneath) |
| **Freeze** | The plate (and the spring) freeze |

**The lights:** the colour follows the material: champagne silver (steel) → champagne (gold) → rosy bronze (spring).

**With Clock:** the pre-delay locks to the tempo. Atmosphere chooses the fraction of the beat: 0, 1/16, 1/8, 3/16 or 1/4.

**To start with:** Warp at the centre (gold), Time 2 to 3 s, Blur at the middle (the plate breathes around the music), Atmosphere just above zero (20 to 40 ms of pre-delay). It is the classic plate for voices and pads. With the spring and a dry beat, the sound of an old amplifier.

---

## 8. The generator tanks: Frost, Strings and Piano

This is perhaps the most beautiful part of the module. Three tanks are **a reverb and a sound generator at the same time**: the generator listens to what you play and creates new sounds on those notes. They are the **Frost** particles, the **Strings** strings and the **Piano** notes. They play **generatively** (on their own, at random, when the music calls for it) or **in time**, with the Clock modifier (on your music's grid). On all three, **Atmosphere** turns the generator on and off, and the module works in two ways.

**1. Reverb only (Atmosphere at zero).** The generator is off and the tank is a normal reverb: your music goes into the tank's space and Mix is a dry/wet from 0 to 100%. With Mix at maximum you hear only the reverb, never silence.

**2. Reverb + generator (Atmosphere above zero).** Right at the start of the knob (from 2%) the first generated sounds appear, sparse; the rest of the knob sets how many. Your music keeps going through the tank's space and the generated sounds join it. Mix gains a second half:

- **From 0 to 50%**: normal dry/wet. The dry sound, the reverb of your music and the generated sounds.
- **From 50 to 100%**: your music gradually leaves the reverb. From 95% of the knob there are **only the generated sounds** (and the space around them). This is where the module becomes an instrument: a harp, a piano or stardust playing on their own over your harmony.

| | Reverb only (Atmosphere at zero) | Reverb + generator (Atmosphere above zero) |
|---|---|---|
| **Mix** | Dry/wet from 0 to 100% | Dry/wet up to 50%; from 50 to 100%, your music leaves the reverb and the generated sounds remain |
| **Time** | The reverb's decay | Frost: the reverb's decay. Strings and Piano: how long each generated note lasts |
| **Reflect** | The size of the space | The size of the space (on Strings and Piano, also the room's decay) |
| **Freeze** | The reverb freezes | What the module heard is kept and the generator keeps playing over it |

The change between the two ways is smooth: you can turn Atmosphere in the middle of a piece with no clicks or jumps.

**Ideas for playing:**

- Start with Atmosphere at zero (an intimate reverb) and slowly open the generator: the first notes appear one by one.
- **Mix at maximum and Atmosphere at zero**: just the reverb, without the dry sound (useful on a send).
- **Mix at maximum and Atmosphere high**: just the generator. The dry sound and the reverb of your music disappear, and the harp, the piano or the particles remain.

---

## 9. Freeze, Purge and Reset

![](cores/painel-freeze.svg) **Freeze** (button or gate): the tail hangs in the air, stable forever, and whatever you play over it goes through the dry sound. The button LED turns red ![](cores/freeze-ligado.svg). Press again (or send another gate) to release it.

- On the generator tanks, Freeze keeps the notes heard and the generator keeps playing over them.
- The Reverse modifier works with Freeze: the frozen tail plays backwards.

**Purge** (**Shift + Freeze**): the tail fades out in 0.3 s, with no click, and Freeze turns off. The Freeze LED flashes white ![](cores/freeze-purge.svg). The next notes sound as in a freshly started reverb.

**Reset** (**hold Shift + Freeze for 3 s**): Purge happens as soon as you press; if you keep holding, at 3 s everything that the knobs do not show goes back to default:

- the **filter** goes back to the centre (off);
- the **modifier** turns off (the chosen modifier stays chosen);
- the **Pulse** tempo goes back to 15 BPM and the **Clock** tempo to 60 BPM.

The tank stays the same. The Freeze LED blinks **3 times in yellow** ![](cores/freeze-reset.svg) to confirm, and the arc sweeps white from the centre out to the ends. It is the "start from zero" gesture without turning the rack off.

---

## 10. The modifiers: Shift + Reverse

The modifiers act on the chosen tank: they make the tail fall, rise, breathe, play backwards or move in time. They work with every tank. The **Reverse** button turns the chosen modifier on and off.

To choose the modifier:

1. Hold **Shift**.
2. Press **Reverse**: each press moves to the next modifier. The LED shows the colour.
3. Let go of **Shift**. The LED blinks twice to confirm.

| Modifier | Colour | What it does |
|---|---|---|
| **Descend** | ![](cores/mod-descend.svg) red | The whole tail glides smoothly down an octave (over 1.5 s). When you turn it off, it comes back the same way. With the shimmer, it sounds like a chord of octaves, from the low end to the bright |
| **Ascend** | ![](cores/mod-ascend.svg) yellow | The notes gain a halo one and two octaves up, and the tail lengthens: the sound rises to the skies. It only acts on notes played after you turn it on |
| **Horizon** | ![](cores/mod-horizon.svg) white | Descend and Ascend together: the halo rises and the tail falls. The line where the deep meets the sky |
| **Pulse** | ![](cores/mod-pulse.svg) magenta | The tail breathes to a clock (see [section 11](#11-tempo-pulse-and-clock)) |
| **Reverse** | ![](cores/mod-reverse.svg) cyan | The whole tail plays backwards: each sound swells instead of fading. **Time** chooses the size of the waves (low Time: 0.5 s pieces, quick; high Time: 2 s waves, slow and wide) |
| **Clock** | ![](cores/mod-clock.svg) green | Each tank puts its events in time (see [section 11](#11-tempo-pulse-and-clock)) |

With the modifier on, the Reverse LED lights in the modifier's colour; off, it stays dark. The chosen modifier is saved.

---

## 11. Tempo: Pulse and Clock

The **Pulse** and **Clock** modifiers follow a tempo. There are three ways to give it:

- **A clock on the Reverse gate.** Each pulse is one beat (1:1). The clock only sets the tempo: it does not turn the modifier on or off. If the clock stops, the module carries on at the last tempo. To divide or multiply the tempo, use another module before it.
- **Tap tempo on the Reverse button**: three or more taps in a row (up to 4.5 s apart) set the tempo. One or two taps just turn the modifier on and off, as always.
- **Nothing at all**: Pulse runs at **15 BPM** (a 4 s cycle, the pace of a resting breath) and Clock at **60 BPM**.

The tempo is not saved: when you leave Pulse or Clock (or with Reset), it goes back to default.

### Pulse

The tail breathes in a continuous, subtle wave. On each beat it sinks slowly for a third of the time (down to about −3.7 dB) and swells back for the rest. The button breathes with it.

### Clock

Each tank puts **in time** whatever events it already has. On the generator tanks, this gives you two ways to play: **generative** (no Clock: the notes are born at random, when the music calls for it) and **in time** (with Clock: the notes are born on the tempo grid, synced to your music).

| Tank | With Clock |
|---|---|
| Halo | the shimmer blooms on the beat |
| Aether | the cloud swells on each beat |
| Abyss | the sonar echoes lock to the tempo |
| Frost | one particle on the beat and a cascade after it |
| Strings | the strings are born on the beats (none, one, or a strummed chord) |
| Piano | the notes are born on the beats |
| Chapel | the echoes lock to the tempo (Reflect chooses the beat division) |
| Relic | the pre-delay locks to the tempo (Atmosphere chooses the fraction of the beat) |

With Atmosphere at zero, the tanks stay a normal reverb with Clock too, except Abyss and Chapel, where Clock acts on the echoes.

The button blinks gently: on every beat up to 120 BPM, every 2 beats up to 180 BPM and every 4 beats above that.

---

## 12. The filter: Shift + Blur

A DJ-style filter for the reverb's "tone", on every tank. It acts only on the wet sound: the dry sound passes untouched.

- **At the centre: off.** The sound stays exactly the same.
- **To the left: cuts the highs.** The tail darkens, until only a warm low end remains (250 Hz at the end of the knob).
- **To the right: cuts the lows.** The tail gets lighter, until only the shine remains (2.5 kHz at the end of the knob).

It has no resonance: it darkens or lightens, never whistles. You can turn it in the middle of a piece with no clicks.

**How to use it:**

1. Hold **Shift** and move **Blur** a little. The arc now shows the filter:
   - ![](cores/filtro-desligado.svg) **off**: the two middle LEDs in soft white;
   - ![](cores/filtro-agudos.svg) **cutting highs**: amber, growing from the centre to the left, deeper the more it cuts;
   - ![](cores/filtro-graves.svg) **cutting lows**: ice blue, growing from the centre to the right, lighter the more it cuts.

   The light breathes slowly, so you can tell the arc is showing the filter.
2. **Catching the filter.** The knob is where you left Blur, not where the filter is. A faint white dot shows where the knob is: turn it to the filter's light. When it gets there, the arc glows and the filter follows the knob from then on. That way the filter never jumps.
3. Let go of **Shift**. Blur stays at its old value until the knob passes through it again (pick-up, like Mix).

**Details:**

- The filter **is not saved**: it starts off when you turn the rack on and goes back to off when you change tank. **Reset** also turns it off (see [section 9](#9-freeze-purge-and-reset)).
- Outside Shift there is no light for the filter: you hear it.
- The filter ignores the Blur CV.

---

## 13. The lights

The arc of six LEDs shows the tank and what the knobs are doing, in a calm, subtle way.

- **The colour** is the tank's (see the table in [section 1](#1-what-it-is)). On several tanks it changes with Warp, Atmosphere or Blur (see each tank).
- **Brightness follows Mix**: dry = soft lines; wet = full brightness.
- **Breathing follows Time**: a 2 s cycle with short Time, 10 s with long Time.
- **Twinkling follows Reflect**: in a larger space, more stars twinkling, more slowly.
- **Each note launches a point of light** that runs along the arc from left to right. Loud notes shine brighter; if the note stops, the point fades. With the Reverse gate (outside Pulse and Clock), each gate also launches a point.
- **With Shift**: turning Mix shows the colour of the tank being chosen; moving Blur shows the filter (see [section 12](#12-the-filter-shift--blur)).

The buttons:

| LED | What it shows |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | ![](cores/freeze-ligado.svg) red = frozen; ![](cores/freeze-purge.svg) white flash = Purge; ![](cores/freeze-reset.svg) 3 yellow blinks = Reset |
| ![](cores/painel-reverse.svg) **Reverse** | ![](cores/mod-descend.svg) ![](cores/mod-ascend.svg) ![](cores/mod-horizon.svg) ![](cores/mod-pulse.svg) ![](cores/mod-reverse.svg) ![](cores/mod-clock.svg) the modifier's colour when it is on; with Shift held, the modifier being chosen |

---

## 14. Special start-ups

Hold a button while you turn the rack on:

- **Shift**: the module starts on **Halo**. It is an emergency exit, in case a tank ever leaves the module unresponsive. Until you let go of Shift, it is ignored.
- **Freeze**: **diagnostic mode**. The arc shows how much of the processor is in use: green up to 70%, amber up to 90%, red above that (close to 100% you may hear crackles). With Shift held, the arc goes back to normal. To leave, turn the rack off and on again.

---

## 15. Recipes

> *This section will grow with the favourite settings of the people who play the module.*

- **Celestial shimmer** (Halo): Time at two thirds, Atmosphere at the middle, Warp slightly to the right (the octave up enters the tail), Blur at zero. Slow, single notes.
- **The open sky** (Halo): Atmosphere at three quarters or more, long Time. The octaves arrive slowly and the tail never ends.
- **Cathedral organ** (Halo): Warp to the left (the octave below), Atmosphere at the middle, long Time. Sustained chords.
- **Notes that light up** (Halo): Blur at two thirds. The notes lose their attack and bloom inside the halo, like a pad born from each note.
- **Stardust** (Frost): Mix at maximum, Blur high, Warp at the centre, Atmosphere at the middle.
- **Generative harp** (Strings): Atmosphere low, Blur at zero, Mix at 75% and a slow chord sequence.
- **Cello** (Strings): Warp to the left, Blur at maximum (bowed), Reflect high.
- **Piano in the mist** (Piano): Blur on felt (a quarter of the knob), Atmosphere low, long Time (the pedal), Mix at 75%.
- **Marble chapel** (Chapel): Blur at zero, Reflect high, long Time.
- **The classic plate** (Relic): Warp at the centre, Time 2 to 3 s, Atmosphere 20 to 40 ms.
- **The breathing melody** (Relic): Blur at the middle. The plate shrinks back while you play and opens up in the pauses.
- **A frozen world** (Frost): the Reverse modifier (cyan) + Freeze. The particles play backwards, endlessly.
- **Far away** (any tank): the filter slightly to the left (Shift + Blur). The tail darkens and seems to come from another room.

---

## 16. Specifications

- Platform: Qu-Bit Aurora (Daisy, STM32H750), audio at 48 kHz.
- Stereo input (the reverb receives the mono sum); stereo output.
- Eight tanks and six modifiers; the chosen tank and modifier are saved in the module's memory.
- A DJ-style filter on the tail (Shift + Blur), on every tank.
- CV on every knob (adds to the knob). The Warp CV is calibrated in V/oct.
- Soft limiter on the output: no digital distortion, even with hot inputs.
