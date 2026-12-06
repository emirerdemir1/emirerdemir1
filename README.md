# Emir Erdemir

Electrical and Electronics Engineering undergraduate at **Istanbul Commerce
University**.

I build a focused set of engineering tools - in pure Python, with no NumPy and
no SciPy - and verify each one against hand calculations with a `unittest`
suite that runs on GitHub Actions. The theme is the unglamorous part of
electronics work: turning a messy input into a number you can actually check.

---

## Featured work

Three projects, one for each side of electronics.

### Circuit simulation - [netlist-solver](https://github.com/emirerdemir1/netlist-solver) · 75 tests

A SPICE-style circuit solver written from scratch. It parses a subset of the
SPICE netlist format and solves it with modified nodal analysis, giving the DC
operating point and AC small-signal frequency sweeps. The linear solve - real
and complex Gaussian elimination - is hand-written, and every solution is
self-checked with a KCL residual and a power balance.

### Control engineering - [control-systems](https://github.com/emirerdemir1/control-systems) · 127 tests

Transfer functions, a Durand-Kerner root finder, Routh-Hurwitz stability with
exact rational arithmetic, Bode and step responses, and PID design. The
analytic step responses are cross-checked against a hand-written RK4 simulator,
and the Routh array handles the degenerate cases (all-zero rows and zero
pivots) with an auxiliary polynomial.

### Hardware / PCB - [pcb-calc](https://github.com/emirerdemir1/pcb-calc) · 82 tests

The numbers that come up over and over while laying out a board: IPC-2221
trace width from current and temperature rise, Hammerstad-Jensen microstrip and
stripline impedance with a width solver, via resistance, current capacity and
through-plane thermal resistance, plus the usual passive helpers. Validated
against hand-computed anchors (1 A at a 10 C rise is 0.3004 mm wide; a 3 mm
microstrip on 1.6 mm FR-4 is about 50 ohm).

---

## All projects

**10 public repositories.** Every one ships a passing `unittest` suite.

### Circuits, control and signals

| Repository | What it is | Tests |
|---|---|---:|
| [netlist-solver](https://github.com/emirerdemir1/netlist-solver) | SPICE-style solver, MNA, DC operating point and AC sweeps. | 75 |
| [control-systems](https://github.com/emirerdemir1/control-systems) | Transfer functions, Routh-Hurwitz, Bode/step, PID design. | 127 |
| [signal-lab](https://github.com/emirerdemir1/signal-lab) | DFT, radix-2 FFT, window functions and windowed-sinc FIR design. | 60 |

### Communications

| Repository | What it is | Tests |
|---|---|---:|
| [comm-lab](https://github.com/emirerdemir1/comm-lab) | AM/FM/ASK/FSK/BPSK/QPSK, an AWGN channel and Monte-Carlo BER curves. | 119 |

### Power electronics, energy and drives

| Repository | What it is | Tests |
|---|---|---:|
| [smps-design](https://github.com/emirerdemir1/smps-design) | Buck, boost, buck-boost and flyback design: duty, L/C sizing, losses, compensator. | 150 |
| [battery-lab](https://github.com/emirerdemir1/battery-lab) | Li-ion OCV-SOC, 1-RC model, CC/CV charging, SOC and EKF, packs and thermal. | 164 |
| [power-flow](https://github.com/emirerdemir1/power-flow) | Power-system load flow: Y-bus, Newton-Raphson and Gauss-Seidel. | 129 |
| [motor-control](https://github.com/emirerdemir1/motor-control) | Clarke/Park, field-oriented control, SVPWM and six-step commutation. | 115 |

### Hardware and datasheet tools

| Repository | What it is | Tests |
|---|---|---:|
| [pcb-calc](https://github.com/emirerdemir1/pcb-calc) | IPC-2221 trace width, microstrip/stripline impedance, via current and thermal. | 82 |
| [datasheet-extract](https://github.com/emirerdemir1/datasheet-extract) | Pulls parameter tables out of component datasheets into CSV or JSON. | 24 |

---

## A note on how these are built

I use large language models as an assistant in this work. What I stand behind is
the verification: every module is anchored to a hand-computed value (for
example, 1 A at a 10 C rise is 0.3004 mm wide, or the FSPL at 2.4 GHz over 1 m
is 40.05 dB), and every repository ships a `unittest` suite that runs on GitHub
Actions. I keep the projects I can explain and defend.

## Interests

- Signal processing, control systems and communications
- Power electronics, power systems and renewable energy
- Analog and digital hardware, and PCB design
- Applying LLMs to real engineering workflows: datasheets, lab reports, test logs

## Tools

Python | MATLAB / Simulink | Git | Markdown

## Contact

- Email: 26lele023@istanbulticaret.edu.tr
- GitHub: [@emirerdemir1](https://github.com/emirerdemir1)
