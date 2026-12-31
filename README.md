<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="Multi-Purpose Fingerprint Lock. Opens with a registered fingerprint. A group project built for under £100.">
</picture>

## The prototype

<p>
<img src="assets/lock-photo.jpg" width="54%" alt="The finished lock in its white 3D-printed case, with fingerprint sensor and two LEDs">
<img src="assets/lock-case.png" width="39%" alt="The case designed in SolidWorks">
</p>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stats-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stats-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats.svg" width="100%" alt="Total prototype cost: £72.69. To recognise a fingerprint: About 1 s. Fingerprints it can store: 120. Battery life (target was 12): 4 hours.">
</picture>

## How it works

1. The sensor scans a finger and compares it with the registered fingerprints.
2. If it matches, a relay pulls back the solenoid bolt and the LED turns green.
3. After three seconds the bolt locks again and the LED turns red.

## Design decisions

- **One supply for everything.** The solenoid needs 9 V, so we powered the whole system from one 9 V battery instead of adding a second supply.
- **Wider power tracks.** The PCB was designed in EasyEDA, with thicker tracks where the current is higher.
- **LEDs beside the sensor.** Users are already looking there, so they see the result straight away.

## What we would improve

- **Battery life.** We reached about 4 hours against a 12-hour target. The red LED is always on, so switching it off when idle is the first fix.
- **Rechargeable power.** A lithium-ion battery would replace the 9 V battery.
- **Case material.** The 3D-printed case may not cope with long periods at high temperature.

## Main parts

| Part | Job |
|---|---|
| Arduino Nano | Main controller |
| Fingerprint sensor | Scans and matches fingerprints |
| Relay and solenoid | Move the bolt |
| Custom PCB | Connects everything |
| 3D-printed case | Designed in SolidWorks |

## Files

- [Software](Software): one program to register fingerprints, one to run the lock
- [Hardware](Hardware): schematic, Gerbers and case design
- [Final report](Final%20Report.pdf): design, testing and results
