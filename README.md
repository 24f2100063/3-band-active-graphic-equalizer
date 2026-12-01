# 3-Band Active Graphic Equalizer — Design & Hardware Prototyping

Design, LTspice AC analysis, and breadboard hardware prototyping of a **three-band active audio equalizer** using operational amplifier filter stages centered at **300 Hz**, **1 kHz**, and **10 kHz**.

---

## Architecture Overview

```text
Audio Input ──▶ [ Input Buffer ] ──┬──▶ [ Low Band: 300 Hz ] ──┐
                                   ├──▶ [ Mid Band: 1 kHz  ] ──┼──▶ [ Summing / Gain Stage ] ──▶ Output
                                   └──▶ [ High Band: 10 kHz] ──┘
```

### Center Frequencies
| Band | Center Frequency ($f_0$) | Function |
| :--- | :--- | :--- |
| **Low** | **300 Hz** | Bass cut / boost |
| **Mid** | **1 kHz** | Midrange presence adjustment |
| **High** | **10 kHz** | Treble / high-frequency boost & attenuation |

---

## Design & Validation Workflow
1. **Filter Sizing:**
   - Selected RC network values around the target center frequencies using standard active filter relationships:
     $$f_0 = \frac{1}{2\pi R C}$$
   - Configured op-amp feedback paths with potentiometers to allow adjustable boost/cut across each band.
2. **LTspice AC Sweep (`.ac dec`):**
   - Simulated magnitude and phase response from 20 Hz to 20 kHz to verify center-frequency alignment (300 Hz, 1 kHz, 10 kHz), passband gain, and minimal unwanted interaction between adjacent bands.
3. **Breadboard Hardware Prototyping:**
   - Built the physical op-amp filter circuit on a breadboard and validated band attenuation/amplification across test frequencies.

---

## Tools Used
- **LTspice** (SPICE AC Sweep Analysis)
- **Hardware Prototyping** (Breadboard setup & laboratory test instruments)
