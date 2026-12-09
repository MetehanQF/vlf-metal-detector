# VLF Metal Detector

A continuous-wave, two-coil (transmit/receive) metal detector built from a 555 timer, an LM324 and hand-wound
air-core coils, mounted on a table tennis racket. A metal object near the coils pulls eddy currents out of the
transmit field, the receive coil picks up less signal, and a comparator turns that drop into a buzzer and an LED.
No microcontroller and no firmware: the detection is analog all the way.

<p>
  <img src="media/detector-front-coils.jpg" width="40%" alt="Detector front: TX and RX coils">
  <img src="media/detector-back.jpg" width="40%" alt="Detector back: electronics on perfboard">
</p>

Built as a course project and hands-on demonstration of Faraday's law of induction. Full report:
[docs/project-report.pdf](docs/project-report.pdf).

---

## How it works

![Schematic](media/schematic.png)

```text
555 astable ──► TX coil ~~ magnetic coupling (M) ~~ RX coil ──► LM324 amplifier ──► D1 + C7 envelope
   (~4.2 kHz)    3 mH, 120 turns                      6 mH, 165 turns                      │
                                                                                            ▼
                                     buzzer + LED ◄── Q1 BC547 ◄── LM324 comparator ◄── RV1 threshold
```

1. **Transmitter.** A 555 in astable mode drives the TX coil with a square wave. The sharp edges give a large
   dI/dt, which is what induces voltage in the receive coil.
2. **Coupling.** The RX coil sits directly on top of the TX coil. Its voltage follows
   `V_RX = M · dI_TX/dt` with `M = k · √(L_TX · L_RX)`.
3. **What metal does.** A conductive object in the field carries eddy currents whose own field opposes the TX field
   (Lenz's law). Less flux reaches the RX coil, M effectively drops and the RX amplitude falls.
4. **Receiver.** The RX signal is AC-coupled (C3) into one LM324 section biased at mid-supply and amplified
   (R1/R6 feedback network).
5. **Envelope detector.** D1 and C7 turn the amplified AC into a voltage that follows its peak amplitude.
6. **Decision.** A second LM324 section compares the envelope (inverting input) with a threshold set by RV1
   (500 kΩ, non-inverting input). When the envelope drops below the threshold the output goes high, lighting the LED
   and driving the buzzer through Q1.

This is an amplitude-only detector: it senses *that* the coupling changed, not the phase shift that more advanced
VLF detectors use to tell ferrous from non-ferrous metals.

---

## Build

| | |
|---|---|
| ![Air-core coils](media/air-core-coils.jpg) | ![Breadboard prototype with coils](media/breadboard-prototype.jpg) |
| TX and RX coils: enamelled copper wire, 120 and 165 turns, measured at about 3 mH and 6 mH with an LCR meter | Breadboard prototype, tested with a spoon and a phone before soldering |

After the breadboard version worked, the circuit was moved to perfboard and mounted on the back of a table tennis
racket: the blade is a light, rigid base large enough for the coils, and the handle makes it easy to sweep.

![Perfboard](media/perfboard.jpg)

### Components

| Part | Role |
|---|---|
| NE555 (U15) + R17 100 kΩ, R18 22 kΩ, C2 1 nF | Astable oscillator driving the TX coil |
| TX / RX air-core coils | 3 mH / 6 mH, coupled face to face |
| LM324 (U1:A) + R3, R4, R6 100 kΩ, R1 820 kΩ, R7, C1 10 µF, C5 0.1 µF | Mid-supply bias and RX amplifier |
| 1N4148 (D1), C7 2.2 nF, R5 1 kΩ | Envelope detector |
| LM324 (U2:A), RV1 500 kΩ, R2 820 kΩ (output to envelope node) | Comparator with adjustable threshold (sensitivity) |
| BC547 (Q1), R8 1 kΩ, R10 8.2 kΩ, buzzer, green LED + R11 300 Ω | Audible and visual alarm |
| 9 V battery | Supply |

---

## Measurements

![Oscilloscope: TX, RX and envelope node](media/scope-tx-rx-envelope.png)

Agilent MSO-X 2004A, all channels AC-coupled:

| Channel | Node | Reading |
|---|---|---|
| 1 (yellow) | TX coil | peak 520 mV |
| 2 (green) | Amplified RX | peak 13.0 V, frequency 4.228 kHz |
| 3 (blue) | Diode / RC (envelope) node | peak 700 mV |

The RX trace is not a copy of the square wave: every TX edge makes the RX coil ring at its own resonance (its
inductance with the circuit's stray capacitance), so it shows a damped oscillation after each transition. The
envelope node follows the peaks of that ringing; this is the signal that drops when metal comes near.

**Response to different targets** (second test stage in the report; objects were not the same size or mass, so
this compares how strongly each one disturbs the field, not material properties alone):

| Target | None (air) | Smartphone | Stainless steel | Enamelled copper | Aluminium foil |
|---|---|---|---|---|---|
| Voltage (V) | 14.0 | 12.2 | 13.6 | 13.4 | 13.8 |
| Drop (V) | | 1.8 | 0.4 | 0.6 | 0.2 |

The phone, with its large conductive layers, disturbs the field the most; thin foil the least.

---

## Opening the design

The schematic and simulation are a **Proteus Design Suite** project
([src/vlf-metal-detector.pdsprj](src/vlf-metal-detector.pdsprj)). The two coils are modelled as a coupled
transformer (L_P = 3 mH, L_S = 6 mH, coupling M = 0.5); moving the coupling value down mimics a metal object.
`.pdsprj` is a proprietary format and needs Proteus 8.x or newer.

## Limitations

- Amplitude detection only: no ferrous / non-ferrous discrimination.
- Short range; sensitivity is set by hand with RV1 and drifts with battery voltage and coil position.
- The coils are taped, so any flex changes the coupling and can trigger the alarm.

## Reference

M. S. Sharawi and M. I. Sharawi, "Design and implementation of a low cost VLF metal detector with metal-type
discrimination capabilities," *2007 IEEE International Conference on Signal Processing and Communications
(ICSPC)*, 2007. doi:10.1109/ICSPC.2007.4728360

## License

MIT ([LICENSE](LICENSE)).
