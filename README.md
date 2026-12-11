### Mohit Kumar

Analog and mixed-signal IC design. Master's student at Concordia University, Montreal.

I design CMOS circuits down to the layout and then measure what the wiring actually costs — schematic
first, then extracted with real parasitics, with the delta reported rather than hidden.

[LinkedIn](https://www.linkedin.com/in/mohit-kumar7o7) · [mkr68044@gmail.com](mailto:mkr68044@gmail.com) · [ku_mohi@live.concordia.ca](mailto:ku_mohi@live.concordia.ca)

---

## Selected work

### [Exact 1-bit full adder — 0.18 µm CMOS](https://github.com/mkr7o7/full-adder-0.18um-cmos)

42-transistor full adder built from five mirror-CMOS cells, hand-drawn layout, DRC clean and LVS
CORRECT, extracted with Calibre PEX and re-simulated.

**198.5 ps** mean delay · **257.2 µW** · **815.8 µm²** · **PDP 64.3 fJ**

Extraction adds 31.1 fF of switched capacitance per input transition: +21 % delay, +24 % power.

### [5T OTA — 0.18 µm CMOS](https://github.com/mkr7o7/5t-ota-tsmc180)

Single-stage five-transistor OTA, sized by square law from the PDK's own model-card constants rather
than a generic table, then verified in BSIM3 across five test benches.

**41.64 dB** gain · **21.95 MHz** UGBW · **68.6°** phase margin · **83.6 dB** CMRR · **80 µW**

Meets 4 of 6 specs and derives the 44.4 dB process ceiling that makes the 45 dB target unreachable.

### [Wide-swing cascode current mirror — 0.18 µm CMOS](https://github.com/mkr7o7/wide-swing-cascode-current-mirror)

Sooch-bias cascode at 1 µA, benchmarked against the conventional cascode on identically sized
devices, with the output resistance traced back to individual device conductances.

**Vout,min 0.643 V → 0.116 V** · **650 MΩ → 19 MΩ** Rout · **+1.9 % → +6.6 %** transfer error

Recovers a full threshold of headroom and explains the resistance gap as a gds penalty, not topology.

---

## Tools

Cadence Virtuoso and Spectre (IC6.1.7) · Calibre DRC / LVS / PEX · LTspice · TSMC 180 nm CMOS

Reports, layouts, decks and measured data are in each repository.
