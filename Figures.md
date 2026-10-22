# Figures

The book has **201 figures**. Every one is specified by a `<!-- FIGURE ... -->` marker at the point it belongs in its chapter and drawn by a Python script, `figures/scripts/chNN.py`, from the same numbers the text uses (numpy, scipy, matplotlib; circuits with schemdraw). The full plan, with what each figure shows, is [`FIGURES.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/FIGURES.md).

## Regenerating

```bash
pip install -r requirements.txt
python scripts/build-figures.py          # all chapters
python scripts/build-figures.py ch14     # one chapter
node scripts/insert-figures.mjs          # place newly drawn figures below their markers
npm run figures:plan                     # rebuild FIGURES.md
```

CI runs every figure script on each push.

## By kind

| Kind | Count |
|---|---|
| plot | 94 |
| circuit | 27 |
| block-diagram | 27 |
| schematic | 13 |
| pole-zero | 10 |
| spectrum | 10 |
| bode | 9 |
| phasor | 6 |
| flowchart | 2 |
| smith-chart | 1 |
| table-graphic | 1 |
| constellation | 1 |

## By chapter

| Ch. | Title | Figures |
|---|---|---|
| 1 | Electrical Quantities and Circuit Models | 5 |
| 2 | Fundamental Circuit Laws | 6 |
| 3 | Network Analysis | 5 |
| 4 | Network Theorems | 6 |
| 5 | Capacitors and Inductors | 6 |
| 6 | First-Order Circuits | 6 |
| 7 | Second-Order Circuits | 5 |
| 8 | Sinusoidal Steady-State Analysis | 6 |
| 9 | AC Power | 5 |
| 10 | Three-Phase Circuits | 6 |
| 11 | Laplace-Domain Circuit Analysis | 5 |
| 12 | Two-Port Networks | 6 |
| 13 | Network Frequency Response | 6 |
| 14 | Transmission Lines | 6 |
| 15 | Signal Fundamentals | 6 |
| 16 | System Fundamentals | 5 |
| 17 | Linear Time-Invariant Systems | 6 |
| 18 | Frequency-Domain System Analysis | 6 |
| 19 | Sampling and Reconstruction | 6 |
| 20 | Discrete-Time Signals and Systems | 6 |
| 21 | DSP Fundamentals | 6 |
| 22 | Discrete Fourier Transform | 6 |
| 23 | Digital Filters | 5 |
| 24 | Advanced Signal Processing | 6 |
| 25 | Communication-System Fundamentals | 6 |
| 26 | Analog Communication | 6 |
| 27 | Digital Communication | 6 |
| 28 | Information Theory and Coding | 5 |
| 29 | Random Signals and Communication Noise | 5 |
| 30 | Wireless and Mobile Communications | 6 |
| 31 | Optical Communications | 6 |
| 32 | RF and Microwave Fundamentals | 6 |
| 33 | Dynamic-System Modeling | 6 |
| 34 | Feedback and Stability | 6 |
| 35 | Control Design Fundamentals | 6 |

## Gallery

### Figure 3.2

![Figure 3.2](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch03/fig-3-2-supernode-supermesh.png)

*A supernode enclosing a floating voltage source, and a supermesh around a shared current source.*

### Figure 7.3

![Figure 7.3](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch07/fig-7-3-three-damping-cases.png)

*Natural response of a series RLC circuit (L = 10 mH, C = 1 uF, capacitor initially at 10 V) for three resistances.*

### Figure 13.3

![Figure 13.3](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch13/fig-13-3-ecg-bandpass-bode.png)

*Bode plot of an ECG front end with a 0.5 Hz high-pass and 150 Hz low-pass corner and mid-band gain 1000.*

### Figure 14.4

![Figure 14.4](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch14/fig-14-4-smith-chart-stub-match.png)

*Single shunt-stub match of the load 100 + j50 ohm on a 50-ohm line, plotted on the Smith chart.*

### Figure 19.1

![Figure 19.1](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch19/fig-19-1-sampled-spectrum-replicas.png)

*Spectrum of a band-limited signal before and after ideal sampling, for adequate and inadequate sampling rates.*

### Figure 22.4

![Figure 22.4](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch22/fig-22-4-window-shapes-spectra.png)

*Common windows in time (left) and their spectra in dB versus bin offset (right): narrower main lobes come with higher side lobes.*

### Figure 27.5

![Figure 27.5](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch27/fig-27-5-constellations.png)

*Gray-coded constellations of BPSK, QPSK, 8-PSK and 16-QAM, all normalised to unit average symbol energy, with decision boundaries and minimum distances.*

### Figure 30.2

![Figure 30.2](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch30/fig-30-2-rayleigh-fading-envelope.png)

*Simulated Rayleigh fading envelope for a vehicle at 120 km/h at 2 GHz.*

### Figure 34.3

![Figure 34.3](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/figures/ch34/fig-34-3-root-locus-servo.png)

*Root locus of L(s) = K/[s(s+1)(s+5)]: breakaway at -0.47 for K = 1.13, zeta = 0.5 at K = 3.59 and imaginary-axis crossing at K = 30.*
