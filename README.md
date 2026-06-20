# 27 MHz Crystal-Locked RF Transmitter (Mic-Modulated "Bug" Circuit)

A simple two-transistor RF transmitter built around a 27 MHz crystal oscillator, with audio picked up by an electret microphone and an RF buffer/amplifier stage feeding the antenna output.

![Schematic](docs/schematic.png)

## Overview

This circuit is a classic crystal-controlled oscillator + buffer ("spy bug" style) transmitter:

1. **Q2 (BC547-B)** forms a crystal oscillator locked to a 27 MHz crystal.
2. An electret microphone modulates Q2's emitter bias, slightly pulling the oscillator frequency in sync with audio — a basic crystal-pulling FM technique.
3. **Q1 (2SC3357-RF)** buffers and amplifies the oscillator output before it reaches the antenna connector.

Signal path: `Mic → Q2 oscillator (crystal-locked) → C4 coupling → Q1 buffer/amp → C6 coupling → RF OUT`

## Bill of Materials

| Ref | Value | Description |
|-----|-------|-------------|
| Q1  | 2SC3357-RF | NPN RF transistor — buffer/amplifier stage |
| Q2  | BC547-B | NPN transistor — crystal oscillator |
| Xtal | 27 MHz | Crystal, sets oscillator frequency |
| R1  | 5.6 kΩ | Q2 base bias |
| R2  | 100 Ω | Q2 emitter resistor (mic injection point) |
| R3  | 47 Ω | Q2 collector load |
| R4  | 100 Ω | Q1 collector load |
| R5  | 27 kΩ | Q1 base bias |
| C1  | 47 pF | Oscillator feedback capacitor |
| C4  | 27 pF | Interstage AC coupling (Q2 → Q1) |
| C5  | 10 pF | Oscillator feedback capacitor |
| C6  | 100 pF | Output coupling to RF OUT |
| P1  | — | Electret microphone (2-pin) |
| J1  | — | RF OUT connector (antenna) |
| J3  | — | Power input connector (VCC / GND) |

## How It Works

### Oscillator stage (Q2)
- R1 and R2 set Q2's DC bias point.
- The crystal, together with the C1/C5 feedback capacitor pair, forms the resonant feedback loop that forces Q2 to oscillate at 27 MHz.
- The electret mic is coupled into the emitter node through R2. Audio-driven changes in emitter current shift the transistor's junction capacitance, which slightly "pulls" the crystal's oscillation frequency — this is the modulation mechanism.

### Buffer/amplifier stage (Q1)
- C4 AC-couples the oscillator signal from Q2's collector into Q1's base, blocking DC.
- R5 biases Q1's base; R4 is its collector load.
- C6 couples the amplified RF signal to J1 (RF OUT), where an antenna would be connected.

### Power
- J3 supplies VCC and GND to the circuit, distributed to both transistor stages through R3 and R4.

## Notes & Limitations

- **Output frequency:** With a 27 MHz crystal and no LC tank or frequency multiplier, the fundamental output sits in the HF/CB band, not the 88–108 MHz FM broadcast band. (For reference, the 4th harmonic of 27 MHz lands at 108 MHz, but this circuit has no tuned network to select or boost that harmonic.)
- **No output matching network:** Both collector loads are plain resistors with no LC tank, so there's no impedance matching to the antenna — expect limited range.
- **Modulation depth:** Crystal-pulling via emitter bias produces a small, somewhat non-linear frequency deviation compared to a dedicated VCO/varactor-based FM design — expect narrowband, low-fidelity audio rather than broadcast-quality FM.

## Possible Improvements

- Replace the crystal with an LC tank tuned directly to the desired output frequency for true wideband FM.
- Add a varactor diode in the tank for cleaner, deeper frequency modulation.
- Add an LC matching/tank network at the output for better antenna coupling and range.

## License

MIT — feel free to use, modify, and share.
