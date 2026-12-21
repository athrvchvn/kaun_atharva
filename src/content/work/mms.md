## The problem

A shared lab full of expensive machines has no memory. Anyone can walk in, use a lathe or a laser
cutter, and walk out. When something breaks there is no record of who was on it, and no way to stop
someone untrained from starting it in the first place.

## What Unirig is

The whole system that runs a shared machine lab, hardware and software together: a box on every
machine, a central station where members sign in and collect a card (being designed now), a trainer
that answers questions about each machine, a dashboard for the lab manager, and an app for members.

SessionBox One is the first device of that system. The film above shows it on a bench, switching an
oscilloscope.

## SessionBox One

- **Card in.** The machine gets power only for a card that is allowed on it.
- **In session.** The screen shows who is using the machine, for how long, its power draw and its
  energy.
- **Ask it.** Touch the spot on the box and ask how to use the machine. The trainer answers from the
  machine's manual, in English or Hindi.
- **Card out.** A countdown starts. Put the card back to keep going.
- **Emergency key.** Turns the machine on without a card. Power use is still measured.
- **The app.** Members can see which machines are in use, with a live camera view.

Inside: a custom ESP32-S3 board with RFID, a relay, energy metering and a 16 A socket, firmware in C
on ESP-IDF, a 3.5-inch touchscreen for the trainer, and a 3D-printed enclosure I designed in
SolidWorks. Everything except the trainer works without internet, so access decisions never wait on
the network.

## The full film

Two and a half minutes, with sound: why shared labs keep their machines locked, then the SessionBox One
prototype on an oscilloscope. The trainer starts at 0:56. A student asks where the leads go and what Autoset does,
then switches to Hindi.

<figure class="vid">
  <video src="/media/projects/mms-full-film.mp4" poster="/media/projects/mms-full-film.jpg" controls playsinline preload="none" aria-label="SessionBox One, the full film, with the trainer answering questions about an oscilloscope"></video>
</figure>

## The first version

<figure class="vid">
  <video src="/media/projects/mms-tlmms.mp4" poster="/media/projects/mms-tlmms.jpg" controls playsinline preload="none" muted loop aria-label="TLMMS, the first version, at its card station"></video>
</figure>

TLMMS, built in 2025 in a team of two: ESP32 + MFRC522 RFID nodes switching each machine's power
through a relay, an automated card dispenser, a Raspberry Pi issuing station, and a Firebase backend
with a live dashboard. Each node decided from a locally cached list of cards, so a network drop did
not take the lab offline.

About 30 students used it in the Tinkerers' Lab, IIT Indore, for about two months in 2025. Its build
quality was not good enough and it did not work well. That is why SessionBox One exists.

It won the **IITISoC Gold Medal** (Robotics) and the **Grand Innovation and Best Maker Awards** at the
Indian Academic Makerspaces Summit 2025, IIT Gandhinagar (₹62,500).

## Where it is now

Unirig Technologies, my company, was incorporated in October 2026. SessionBox One is a prototype. It
was shown to the Tinkerers' Lab's faculty convener in November 2026, and its first deployment, on
five machines in the same lab, is planned for January 2027.

More at [unirig.in](https://unirig.in).
