# Emir Erdemir

Electrical and Electronics Engineering undergraduate at **Istanbul Commerce
University**.

I build small, complete engineering tools - almost always in pure Python, with
no NumPy and no SciPy - and I test every one of them against hand calculations
with a `unittest` suite that runs on GitHub Actions. The theme is the
unglamorous part of electronics work: turning a messy input into a number you
can actually check.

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

**33 public repositories.** Every Python project below ships a passing test
suite; the two without a count are the GUI desktop tool and the MATLAB/Simulink
work.

### Signals, circuits and control

| Repository | What it is | Tests |
|---|---|---:|
| [netlist-solver](https://github.com/emirerdemir1/netlist-solver) | SPICE-style solver, MNA, DC operating point and AC sweeps. | 75 |
| [control-systems](https://github.com/emirerdemir1/control-systems) | Transfer functions, Routh-Hurwitz, Bode/step, PID design. | 127 |
| [signal-lab](https://github.com/emirerdemir1/signal-lab) | DFT, radix-2 FFT, window functions and windowed-sinc FIR design. | 60 |
| [filter-design](https://github.com/emirerdemir1/filter-design) | RC, RL and RLC filter analysis, Butterworth order selection, Bode plots. | 48 |
| [opamp-lab](https://github.com/emirerdemir1/opamp-lab) | Ideal and non-ideal op-amp gains, Sallen-Key filters, noise and stability. | 188 |
| [rlc-response](https://github.com/emirerdemir1/rlc-response) | Analytic step and Bode response for second-order RLC circuits. | 37 |
| [tline](https://github.com/emirerdemir1/tline) | Transmission lines: reflection coefficient, VSWR, quarter-wave and stub matching. | 47 |

### RF, communications and coding

| Repository | What it is | Tests |
|---|---|---:|
| [rf-tools](https://github.com/emirerdemir1/rf-tools) | Free-space path loss, Friis, VSWR/return loss, L/Pi matching, skin depth, noise figure. | 144 |
| [comm-lab](https://github.com/emirerdemir1/comm-lab) | AM/FM/ASK/FSK/BPSK/QPSK, an AWGN channel and Monte-Carlo BER curves. | 119 |
| [error-correcting-codes](https://github.com/emirerdemir1/error-correcting-codes) | Hamming, SECDED, repetition and CRC-8/16/32 over GF(2). | 109 |

### Power electronics, energy and drives

| Repository | What it is | Tests |
|---|---|---:|
| [smps-design](https://github.com/emirerdemir1/smps-design) | Buck, boost, buck-boost and flyback design: duty, L/C sizing, losses, compensator. | 150 |
| [battery-lab](https://github.com/emirerdemir1/battery-lab) | Li-ion OCV-SOC, 1-RC model, CC/CV charging, SOC and EKF, packs and thermal. | 164 |
| [power-flow](https://github.com/emirerdemir1/power-flow) | Power-system load flow: Y-bus, Newton-Raphson and Gauss-Seidel. | 129 |
| [motor-control](https://github.com/emirerdemir1/motor-control) | Clarke/Park, field-oriented control, SVPWM and six-step commutation. | 115 |
| [magnetics](https://github.com/emirerdemir1/magnetics) | Core geometry, Faraday/energy turns, Steinmetz loss, wire sizing, flyback design. | 171 |
| [photovoltaic-model](https://github.com/emirerdemir1/photovoltaic-model) | Single-diode solar-cell model: I-V/P-V curves, irradiance and temperature, MPPT. | 94 |

### Digital design, hardware and embedded

| Repository | What it is | Tests |
|---|---|---:|
| [firmware-lab](https://github.com/emirerdemir1/firmware-lab) | Register-level MCU peripherals (GPIO, timer/PWM, UART, SPI, I2C, ADC, IRQ). | 260 |
| [sensor-fusion](https://github.com/emirerdemir1/sensor-fusion) | Kalman/EKF, complementary filter, IMU orientation and GPS/IMU fusion. | 155 |
| [pcb-calc](https://github.com/emirerdemir1/pcb-calc) | IPC-2221 trace width, microstrip/stripline impedance, via current and thermal. | 82 |
| [logic-minimizer](https://github.com/emirerdemir1/logic-minimizer) | Quine-McCluskey boolean minimiser with an exact Petrick cover. | 68 |
| [matlab-simulink-projects](https://github.com/emirerdemir1/matlab-simulink-projects) | MATLAB and Simulink models: scripted sweeps, parameter study, RLC transient. | - |

### Networks and systems

| Repository | What it is | Tests |
|---|---|---:|
| [packet-lab](https://github.com/emirerdemir1/packet-lab) | Ethernet, IPv4, ICMP, UDP, TCP and HTTP parsing/building and checksums. | 210 |

### Languages and tooling

| Repository | What it is | Tests |
|---|---|---:|
| [tiny-lang](https://github.com/emirerdemir1/tiny-lang) | A language from scratch: lexer, recursive-descent parser, bytecode compiler, stack VM. | 222 |

### Scientific computing and data tools

| Repository | What it is | Tests |
|---|---|---:|
| [graph-lab](https://github.com/emirerdemir1/graph-lab) | Traversal, shortest paths, MST, topological sort, SCC, max flow, SVG. | 198 |
| [crypto-lab](https://github.com/emirerdemir1/crypto-lab) | AES, RSA, SHA-256, HMAC, Diffie-Hellman and classical ciphers. | 178 |
| [ml-lab](https://github.com/emirerdemir1/ml-lab) | Regression, logistic regression, kNN, k-means, trees, naive Bayes. | 177 |
| [image-lab](https://github.com/emirerdemir1/image-lab) | PPM/PGM I/O, filters, edges, histograms, transforms, dithering. | 170 |
| [quantum-lab](https://github.com/emirerdemir1/quantum-lab) | State-vector simulator: gates, measurement, QFT and Grover. | 159 |
| [geometry-lab](https://github.com/emirerdemir1/geometry-lab) | Convex hulls, segment intersection, point-in-polygon, triangulation. | 145 |
| [numerical-methods](https://github.com/emirerdemir1/numerical-methods) | Root finding, integration, ODE solvers, linear systems, interpolation. | 112 |
| [statistics-lab](https://github.com/emirerdemir1/statistics-lab) | Distributions, confidence intervals, hypothesis tests, regression. | 113 |
| [datasheet-extract](https://github.com/emirerdemir1/datasheet-extract) | Pulls parameter tables out of component datasheets into CSV or JSON. | 24 |
| [Markdown-Merger](https://github.com/emirerdemir1/Markdown-Merger) | Desktop app that merges Markdown files into one Word / PDF / Excel document. | - |

---

## Interests

- Signal processing, control systems and communications
- Power electronics, power systems and renewable energy
- Analog and RF design, and magnetic components
- Digital design, embedded systems and hardware description
- State estimation and sensor fusion for embedded systems
- Numerical methods, algorithms and data structures from scratch
- Applying LLMs to real engineering workflows: datasheets, lab reports, test logs

## Tools

Python | MATLAB / Simulink | Git | Markdown

## Contact

- Email: 26lele023@istanbulticaret.edu.tr
- GitHub: [@emirerdemir1](https://github.com/emirerdemir1)
