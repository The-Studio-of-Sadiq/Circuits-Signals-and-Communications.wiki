# Chapter Guide

Every chapter with the questions it opens with and its sections. Click a chapter to read it on GitHub.

## Part I — Circuit Fundamentals

Every later part of this book rests on a small set of ideas about how electrical quantities behave when components are joined by wires. Part I builds that foundation. It defines the quantities an engineer measures (charge, current, voltage, power, energy), fixes the sign conventions that keep calculations honest, and states the lumped-element assumptions under which a physical gadget may be replaced by a drawing of ideal elements. On that basis it develops Kirchhoff's laws, the systematic nodal and mesh methods that solve any linear resistive network, the theorems that compress a network into a simple equivalent at its terminals, and finally the two energy-storing elements, the capacitor and the inductor, which bring time into the picture. The examples range from medical wearables and car electrical systems to building wiring, strain-gauge bridges and amplifier models, because the same few laws govern all of them.

*Part opener:* [`part-1-circuit-fundamentals/README.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-1-circuit-fundamentals/README.md)

### 1. [Electrical Quantities and Circuit Models](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-1-circuit-fundamentals/01-electrical-quantities-and-circuit-models.md)

> What exactly do current, voltage, power and energy measure, and how do we keep their signs straight?
>
> When may a real device be replaced by an ideal element or source, and when does that replacement fail?

<details><summary>10 sections · 5 figures</summary>

- **1.1** Charge, current, voltage and power
- **1.2** Reference directions
- **1.3** Passive sign convention
- **1.4** Energy
- **1.5** Circuit elements
- **1.6** Ideal and practical sources
- **1.7** Independent and dependent sources
- **1.8** Lumped-element assumptions
- **1.9** Circuit diagrams and notation
- **1.10** Basic measurement concepts

</details>

### 2. [Fundamental Circuit Laws](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-1-circuit-fundamentals/02-fundamental-circuit-laws.md)

> Which physical principles fix the currents and voltages in a network of elements?
>
> How can a network be simplified, and how can an answer be checked, without losing any information at the terminals of interest?

<details><summary>10 sections · 6 figures</summary>

- **2.1** Ohm's law
- **2.2** Circuit topology
- **2.3** Kirchhoff's current law
- **2.4** Kirchhoff's voltage law
- **2.5** Series and parallel combinations
- **2.6** Equivalent resistance
- **2.7** Voltage and current division
- **2.8** Power balance
- **2.9** Source transformations
- **2.10** Network reduction

</details>

### 3. [Network Analysis](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-1-circuit-fundamentals/03-network-analysis.md)

> How can the currents and voltages of any linear network be found by a procedure that never depends on spotting a clever simplification?
>
> When does a network have exactly one solution, and what does it mean when it does not?

<details><summary>9 sections · 5 figures</summary>

- **3.1** Network equations
- **3.2** Nodal analysis
- **3.3** Mesh analysis
- **3.4** Supernodes and supermeshes
- **3.5** Dependent-source circuits
- **3.6** Network topology
- **3.7** Branch, node and loop relationships
- **3.8** Matrix formulation
- **3.9** Circuit solvability

</details>

### 4. [Network Theorems](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-1-circuit-fundamentals/04-network-theorems.md)

> How can a network of any complexity be replaced, at one pair of terminals, by a single source and a single resistance — and when does that replacement fail?
>
> Which properties of a circuit follow from linearity alone, and which need more?

<details><summary>9 sections · 6 figures</summary>

- **4.1** Superposition
- **4.2** Thévenin's theorem
- **4.3** Norton's theorem
- **4.4** Source equivalence
- **4.5** Maximum power transfer
- **4.6** Reciprocity
- **4.7** Millman's theorem
- **4.8** Equivalent networks
- **4.9** Applications and limitations

</details>

### 5. [Capacitors and Inductors](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-1-circuit-fundamentals/05-capacitors-and-inductors.md)

> Why does a capacitor hold its voltage and an inductor its current, and what does that imply at the instant a switch operates?
>
> How much energy do they store, and what do real capacitors and inductors look like once their parasitic resistance, inductance and capacitance are included?

<details><summary>9 sections · 6 figures</summary>

- **5.1** Capacitance
- **5.2** Inductance
- **5.3** Constitutive equations
- **5.4** Energy storage
- **5.5** Series and parallel combinations
- **5.6** Initial conditions
- **5.7** Mutual inductance
- **5.8** Coupled coils
- **5.9** Ideal versus practical components

</details>

## Part II — Transient and AC Analysis

Part I treated circuits whose voltages and currents are fixed, instant by instant, by the sources acting at that instant. Capacitors and inductors break that rule: they remember. A circuit containing them responds to a switching event with a transient that may take microseconds or minutes to die away, and responds to a sinusoidal source with currents that lead or lag the voltage. This part develops the two complementary ways of handling such circuits. The first is the time domain: write the differential equation, find its natural and forced responses, and match initial conditions — the method of switching transients, relay drive, power-on reset, ringing and damping. The second is the sinusoidal steady state: replace the differential equation by complex algebra with phasors and impedances — the method of mains power, audio and radio-frequency circuits, filters and three-phase systems. Between them they cover nearly every analysis an engineer performs on a linear circuit before reaching for transforms.

*Part opener:* [`part-2-transient-and-ac-analysis/README.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-2-transient-and-ac-analysis/README.md)

### 6. [First-Order Circuits](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-2-transient-and-ac-analysis/06-first-order-circuits.md)

> How does a circuit with one capacitor or one inductor move from one state to another after a switch operates, and how long does it take?
>
> How do steps, pulses, ramps, sinusoids and impulses each shape the response, and why do all the answers share one exponential?

<details><summary>9 sections · 6 figures</summary>

- **6.1** RC circuits
- **6.2** RL circuits
- **6.3** Natural response
- **6.4** Forced response
- **6.5** Time constants
- **6.6** Initial and final values
- **6.7** Switching behavior
- **6.8** Piecewise excitation
- **6.9** Step and impulse inputs

</details>

### 7. [Second-Order Circuits](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-2-transient-and-ac-analysis/07-second-order-circuits.md)

> Why do circuits with an inductor and a capacitor ring, and what decides whether they ring, creep or settle as fast as possible?
>
> How are the frequency, the decay rate and the overshoot of that ringing predicted from component values, and what happens to the energy?

<details><summary>10 sections · 5 figures</summary>

- **7.1** RLC circuits
- **7.2** Characteristic equations
- **7.3** Natural frequency and damping ratio
- **7.4** Overdamped response
- **7.5** Critically damped response
- **7.6** Underdamped response
- **7.7** Complete response: forced plus natural
- **7.8** Resonance
- **7.9** Transient energy exchange
- **7.10** Where the second-order model ends

</details>

### 8. [Sinusoidal Steady-State Analysis](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-2-transient-and-ac-analysis/08-sinusoidal-steady-state-analysis.md)

> Why can a linear circuit driven by a sinusoid be analysed with complex numbers instead of differential equations?
>
> How are currents, voltages, resonances, frequency responses and power found in AC circuits, and what does "230 V" actually mean?

<details><summary>11 sections · 6 figures</summary>

- **8.1** Sinusoidal excitation
- **8.2** RMS and average values
- **8.3** Phasors
- **8.4** Complex impedance
- **8.5** Admittance
- **8.6** Series and parallel AC circuits
- **8.7** AC nodal and mesh analysis
- **8.8** Resonance
- **8.9** Frequency response
- **8.10** Power calculations
- **8.11** Limits of phasor analysis

</details>

### 9. [AC Power](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-2-transient-and-ac-analysis/09-ac-power.md)

> Why does an AC load draw more current than its useful power requires, and what does that cost?
>
> How are active, reactive, apparent and complex power defined, corrected and measured, and what happens to these definitions when the current is distorted?

<details><summary>9 sections · 5 figures</summary>

- **9.1** Instantaneous power
- **9.2** Active and reactive power
- **9.3** Apparent power
- **9.4** Complex power
- **9.5** Power factor
- **9.6** Power-factor correction
- **9.7** Energy consumption
- **9.8** Non-sinusoidal considerations
- **9.9** Practical power measurements

</details>

### 10. [Three-Phase Circuits](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-2-transient-and-ac-analysis/10-three-phase-circuits.md)

> Why is electrical power generated, transmitted and used in three phases, and how are line and phase quantities related in star and delta connections?
>
> What happens when the load is not balanced, how is three-phase power measured, and why can a neutral conductor carry more current than any phase?

<details><summary>10 sections · 6 figures</summary>

- **10.1** Three-phase generation
- **10.2** Phase sequence
- **10.3** Star and delta connections
- **10.4** Line and phase quantities
- **10.5** Balanced loads
- **10.6** Unbalanced loads
- **10.7** Three-phase power
- **10.8** Power measurement
- **10.9** Neutral currents
- **10.10** Practical applications

</details>

## Part III — Advanced Network Theory

Parts I and II analysed circuits one situation at a time: resistive networks with the laws and theorems of Chapters 1–5, switching transients with differential equations in Chapters 6 and 7, and sinusoidal steady state with phasors in Chapters 8–10. Each method worked, but each needed its own setup, and none of them said much about how one network behaves when it is connected to another, or what happens when a wire becomes long compared with a wavelength. Part III joins these methods into one framework. The Laplace transform turns every lumped linear circuit, with its stored energy and its sources, into algebra in the complex frequency $s$. A circuit is then summed up by a few rational functions: a transfer function, a driving-point impedance, a matrix of two-port parameters. Their poles and zeros predict ringing, overshoot, settling, selectivity and stability. Evaluated on the $j\omega$ axis, the same functions give the frequency response and the filter. When interconnects grow long, the lumped model gives way to distributed lines, which bring characteristic impedance, reflections and matching. This is the network theory behind filter design, amplifier interfacing, power-line modelling, high-speed digital interconnects and the signals-and-systems view of Part IV.

*Part opener:* [`part-3-advanced-network-theory/README.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-3-advanced-network-theory/README.md)

### 11. [Laplace-Domain Circuit Analysis](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-3-advanced-network-theory/11-laplace-domain-circuit-analysis.md)

> How can a circuit with stored energy and arbitrary sources be analysed with the same algebra as a resistive network?
>
> What do the poles and zeros of a network tell us about its transient and steady-state behaviour, and how is the time response recovered from them?

<details><summary>9 sections · 5 figures</summary>

- **11.1** Why move to the s-domain
- **11.2** Circuit equations in the s-domain
- **11.3** Impedance and admittance in the s-domain
- **11.4** Initial conditions
- **11.5** Transfer functions
- **11.6** Pole-zero analysis
- **11.7** Partial-fraction expansion
- **11.8** Network response
- **11.9** Transient and steady-state separation

</details>

### 12. [Two-Port Networks](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-3-advanced-network-theory/12-two-port-networks.md)

> How can a linear network be described by its terminal behaviour alone, so that it can be connected to any source and load without re-solving its interior?
>
> Why do some networks cascade by simple multiplication and others not, and what do reciprocity and symmetry buy us?

<details><summary>10 sections · 6 figures</summary>

- **12.1** The two-port model
- **12.2** Z parameters
- **12.3** Y parameters
- **12.4** Hybrid parameters
- **12.5** ABCD parameters
- **12.6** Parameter conversion
- **12.7** Terminated two-ports
- **12.8** Cascaded networks and other interconnections
- **12.9** Reciprocity and symmetry
- **12.10** Applications in amplifiers and transmission systems

</details>

### 13. [Network Frequency Response](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-3-advanced-network-theory/13-network-frequency-response.md)

> How does the location of poles and zeros decide the gain and phase a network applies at each frequency?
>
> How are resonance, quality factor and bandwidth related, and how do they set the selectivity of filters and tuned circuits?
>
> What can a frequency plot say about whether a feedback circuit will be stable?

<details><summary>9 sections · 6 figures</summary>

- **13.1** Magnitude and phase response
- **13.2** Poles and zeros
- **13.3** Bode plots
- **13.4** Resonant circuits
- **13.5** Quality factor
- **13.6** Bandwidth
- **13.7** Passive filters
- **13.8** Active-filter interface
- **13.9** Stability-related frequency behaviour

</details>

### 14. [Transmission Lines](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-3-advanced-network-theory/14-transmission-lines.md)

> When does a connection stop behaving as a wire and start behaving as a transmission line?
>
> What decides how much of a signal is reflected at a load, and how can reflections be removed?
>
> How do loss and frequency change what a long line delivers?

<details><summary>10 sections · 6 figures</summary>

- **14.1** Distributed parameters
- **14.2** Telegrapher's equations
- **14.3** Characteristic impedance
- **14.4** Propagation constant
- **14.5** Reflection coefficient
- **14.6** Standing-wave ratio
- **14.7** Impedance matching
- **14.8** Smith chart
- **14.9** Lossy and lossless lines
- **14.10** High-frequency interconnects

</details>

## Part IV — Signals and Systems

Parts I–III treated circuits as the object of study: given a network, find its voltages and currents. Part IV turns the question around. The voltage on a busbar, the output of an ECG electrode, the echo received by a radar and the samples stored by an audio converter are *signals*, functions that carry information. The amplifier, filter, cable, sensor, digital algorithm or control loop that acts on them is a *system*. This part develops the general theory of both, independent of the hardware that realises them, so that the same ideas serve a power-quality analyser, a hearing aid, a seismometer and a mobile-phone modem. Its central result is that a linear time-invariant system is completely described by one function, its impulse response or equivalently its frequency response, and that continuous signals can be replaced by discrete samples without loss under conditions that can be stated exactly.

*Part opener:* [`part-4-signals-and-systems/README.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-4-signals-and-systems/README.md)

### 15. [Signal Fundamentals](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-4-signals-and-systems/15-signal-fundamentals.md)

> What distinguishes a continuous-time signal from a discrete-time one, and how are they related?
>
> How are signals classified by symmetry, repetition and energy content, and why do those classes matter for analysis?
>
> What are the elementary signals and operations from which any engineering signal can be modelled?

<details><summary>9 sections · 6 figures</summary>

- **15.1** Continuous-time signals
- **15.2** Discrete-time signals
- **15.3** Periodic and aperiodic signals
- **15.4** Even and odd signals
- **15.5** Energy and power signals
- **15.6** Unit step and impulse
- **15.7** Ramp and exponential signals
- **15.8** Time shifting and scaling
- **15.9** Signal operations

</details>

### 16. [System Fundamentals](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-4-signals-and-systems/16-system-fundamentals.md)

> What exactly is a "system", and which of its properties can be decided from its input–output description alone?
>
> Why do linearity and time invariance matter so much, and how do real circuits approximate them?
>
> What do causality and stability mean precisely, and how are they tested?

<details><summary>8 sections · 5 figures</summary>

- **16.1** Systems and system classification
- **16.2** Continuous and discrete systems
- **16.3** Memory and memoryless systems
- **16.4** Linearity
- **16.5** Time invariance
- **16.6** Causality
- **16.7** Stability
- **16.8** Input–output representations

</details>

### 17. [Linear Time-Invariant Systems](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-4-signals-and-systems/17-linear-time-invariant-systems.md)

> Why does one measured response — to an impulse — determine the output of an LTI system for every input?
>
> How do differential and difference equations, impulse responses and convolution describe the same system?
>
> Why do complex exponentials pass through LTI systems unchanged in shape, and what does that imply for stability and interconnection?

<details><summary>8 sections · 6 figures</summary>

- **17.1** Impulse response
- **17.2** Convolution
- **17.3** Differential-equation representation
- **17.4** Difference equations
- **17.5** System response
- **17.6** Eigenfunctions
- **17.7** Causal and stable systems
- **17.8** Interconnection of systems

</details>

### 18. [Frequency-Domain System Analysis](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-4-signals-and-systems/18-frequency-domain-system-analysis.md)

> How can any practical signal be built from sinusoids, and why does that make LTI analysis simple?
>
> What do magnitude, phase, bandwidth and group delay of a system actually do to a signal?
>
> What is distortion, which kinds can be undone, and why can a signal not be both short and narrowband?

<details><summary>10 sections · 6 figures</summary>

- **18.1** Fourier-series representation
- **18.2** Fourier transforms
- **18.3** Frequency response
- **18.4** Transfer functions
- **18.5** Magnitude and phase
- **18.6** Filtering
- **18.7** Bandwidth
- **18.8** Group delay
- **18.9** Distortion
- **18.10** Time–frequency relationships

</details>

### 19. [Sampling and Reconstruction](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-4-signals-and-systems/19-sampling-and-reconstruction.md)

> When does a sequence of samples contain everything there is to know about a continuous-time signal, and how can the signal be rebuilt from it?
>
> What happens to frequencies the sampler cannot represent, and how do real samplers, hold circuits and filters change the ideal answer?

<details><summary>9 sections · 6 figures</summary>

- **19.1** Ideal sampling
- **19.2** The spectrum of a sampled signal and the sampling theorem
- **19.3** Nyquist frequency and Nyquist rate
- **19.4** Aliasing
- **19.5** Practical sampling
- **19.6** Reconstruction
- **19.7** Sample-and-hold behaviour
- **19.8** The quantization interface
- **19.9** Anti-aliasing filters

</details>

### 20. [Discrete-Time Signals and Systems](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-4-signals-and-systems/20-discrete-time-signals-and-systems.md)

> How are discrete-time signals and systems described, and how is the output of a discrete-time LTI system computed from its input?
>
> What does the Z-transform reveal about a digital system — its frequency response, its poles and zeros, its stability — and what makes a digital filter work?

<details><summary>8 sections · 6 figures</summary>

- **20.1** Sequences
- **20.2** Discrete-time convolution
- **20.3** Difference equations
- **20.4** The Z-transform
- **20.5** Discrete-time system functions
- **20.6** Poles and zeros
- **20.7** Discrete-time stability
- **20.8** Digital filter fundamentals

</details>

## Part V — Digital Signal Processing

Part IV ended with sampled signals described exactly: sequences, convolution sums, difference equations and the Z-transform. Part V turns that mathematics into working processing. A hearing aid that removes feedback whistle, a protection relay that measures fault impedance within one mains cycle, a radar that pulls a weak echo out of clutter, an ECG monitor that suppresses hum and baseline wander, a software-defined radio that demodulates a channel from a stream of complex samples — all of them read numbers from a converter, compute, and write numbers out, on time, with finite word lengths. This part asks how that is done well. It treats the processor as a signal-processing system in its own right: how signals and systems are represented in a machine and how finite precision changes them; how a finite block of samples is turned into a spectrum; how filters are specified, designed and implemented; and how sample rates are changed, filters made to adapt, and signals analysed in time and frequency together.

*Part opener:* [`part-5-digital-signal-processing/README.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-5-digital-signal-processing/README.md)

### 21. [DSP Fundamentals](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-5-digital-signal-processing/21-dsp-fundamentals.md)

> How is a continuous-world signal turned into numbers a processor can work on, and what is the processing chain around it?
>
> What do finite word length, fixed-point and floating-point arithmetic do to the results, and how is numerical error predicted and kept under control?

<details><summary>6 sections · 6 figures</summary>

- **21.1** Discrete-time representations
- **21.2** Sampling and quantization
- **21.3** The digital signal processing workflow
- **21.4** Finite-precision effects
- **21.5** Fixed-point and floating-point arithmetic
- **21.6** Numerical error in DSP

</details>

### 22. [Discrete Fourier Transform](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-5-digital-signal-processing/22-discrete-fourier-transform.md)

> What exactly does the DFT compute, and how is it related to the continuous Fourier transform of the signal that was sampled?
>
> Why do tones leak into neighbouring bins, what does a window buy, and why does zero padding not improve resolution?
>
> How is a reliable power spectrum estimated from a finite, noisy record?

<details><summary>8 sections · 6 figures</summary>

- **22.1** DFT definition
- **22.2** Inverse DFT
- **22.3** Spectral interpretation
- **22.4** FFT algorithms
- **22.5** Spectral leakage
- **22.6** Windowing
- **22.7** Zero padding
- **22.8** Spectral estimation

</details>

### 23. [Digital Filters](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-5-digital-signal-processing/23-digital-filters.md)

> When should a filter be FIR and when IIR, and how is each designed from a specification?
>
> Why do filters that are stable and correct on paper fail in fixed-point hardware, and how is the arithmetic arranged to prevent it?

<details><summary>10 sections · 5 figures</summary>

- **23.1** FIR filters
- **23.2** IIR filters
- **23.3** Difference-equation implementations
- **23.4** Filter specifications
- **23.5** FIR design
- **23.6** IIR design
- **23.7** Frequency transformations
- **23.8** Stability
- **23.9** Quantization effects
- **23.10** Implementation constraints

</details>

### 24. [Advanced Signal Processing](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-5-digital-signal-processing/24-advanced-signal-processing.md)

> How can the sampling rate be changed by any ratio without aliasing, and cheaply?
>
> What is the best linear filter for separating a signal from noise, and how can a filter find it from data alone?
>
> How can a spectrum be estimated from very short records, and how is a spectrum that changes in time represented?

<details><summary>9 sections · 6 figures</summary>

- **24.1** Multirate processing
- **24.2** Decimation and interpolation
- **24.3** Adaptive filters
- **24.4** Wiener filtering
- **24.5** LMS algorithms
- **24.6** Spectral estimation
- **24.7** Time-frequency analysis
- **24.8** Wavelet fundamentals
- **24.9** Digital image and audio processing fundamentals

</details>

## Part VI — Communication Theory

Parts I–V built the tools to describe how circuits and systems shape signals: networks and transmission lines, transforms and transfer functions, sampling, the DFT and digital filters. Part VI turns those tools to the purpose for which much of electrical engineering exists — moving information from one place, or one time, to another. A communication link is a chain of signal-processing blocks between a source and a destination, with a channel in the middle that attenuates, distorts, delays and adds noise and interference, all within a power and bandwidth fixed by physics, batteries and regulators. This part asks how such a chain should be designed and how well it can possibly work, and answers in numbers: link budgets, signal-to-noise ratios, energy per bit, error probabilities and the Shannon capacity that bounds them.

*Part opener:* [`part-6-communication-theory/README.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/README.md)

### 25. [Communication-System Fundamentals](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/25-communication-system-fundamentals.md)

> What is a communication system made of, and which properties of the source, the channel and the noise decide how well it can work?
>
> How are bandwidth, signal power and noise traded against one another, and what single numbers summarise a link's performance?

<details><summary>8 sections · 6 figures</summary>

- **25.1** Communication-system models
- **25.2** Information sources
- **25.3** Transmitters and receivers
- **25.4** Channels
- **25.5** Noise and interference
- **25.6** Bandwidth
- **25.7** Signal-to-noise ratio
- **25.8** Communication performance measures

</details>

### 26. [Analog Communication](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/26-analog-communication.md)

> How is an analog message placed on a high-frequency carrier, and how is it recovered?
>
> What does each method cost in bandwidth and transmitter power, and how well does each resist noise?

<details><summary>8 sections · 6 figures</summary>

- **26.1** Amplitude modulation
- **26.2** Frequency modulation
- **26.3** Phase modulation
- **26.4** Modulation index
- **26.5** Modulator and demodulator concepts
- **26.6** Superheterodyne receivers
- **26.7** Noise performance
- **26.8** Analog communication systems

</details>

### 27. [Digital Communication](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/27-digital-communication.md)

> How are analog messages turned into bits, and how are bits turned into waveforms for a cable or a radio channel?
>
> How many bits can each symbol carry, how should the receiver filter and decide, and how often will it decide wrongly?

<details><summary>10 sections · 6 figures</summary>

- **27.1** Pulse-code modulation
- **27.2** Delta modulation
- **27.3** Line coding
- **27.4** Symbol and bit rates
- **27.5** Constellation diagrams
- **27.6** ASK, FSK and PSK
- **27.7** QPSK
- **27.8** QAM
- **27.9** Matched filtering
- **27.10** Detection and error probability

</details>

### 28. [Information Theory and Coding](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/28-information-theory-and-coding.md)

> How much information does a source produce, and how far can it be compressed without loss?
>
> What is the largest rate a noisy channel can carry reliably, and which codes approach it in practice?

<details><summary>10 sections · 5 figures</summary>

- **28.1** Information and entropy
- **28.2** Mutual information
- **28.3** Channel capacity
- **28.4** Source coding
- **28.5** Lossless compression
- **28.6** Error detection
- **28.7** Error-correcting codes
- **28.8** Block codes
- **28.9** Convolutional codes
- **28.10** Fundamentals of modern coding methods

</details>

### 29. [Random Signals and Communication Noise](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/29-random-signals-and-communication-noise.md)

> What kind of random signal is receiver noise, and how much of it does a given bandwidth and amplifier chain admit?
>
> How should a receiver decide between possible signals in noise, and what error rate results?

<details><summary>8 sections · 5 figures</summary>

- **29.1** Random processes in communication
- **29.2** Gaussian noise
- **29.3** White-noise models
- **29.4** Noise bandwidth
- **29.5** Noise figure
- **29.6** Detection in noise
- **29.7** BER and SER
- **29.8** Performance trade-offs

</details>

### 30. [Wireless and Mobile Communications](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/30-wireless-and-mobile-communications.md)

> How does a radio signal lose power and fluctuate between transmitter and receiver, and how much margin must a link carry?
>
> How do cellular systems, OFDM and multiple antennas deliver high, reliable throughput to many moving users over such channels?

<details><summary>11 sections · 6 figures</summary>

- **30.1** Radio propagation
- **30.2** Path loss
- **30.3** Multipath
- **30.4** Fading
- **30.5** Diversity
- **30.6** Cellular architecture
- **30.7** Multiple access
- **30.8** OFDM fundamentals
- **30.9** MIMO fundamentals
- **30.10** Link budgets
- **30.11** Wireless-system performance

</details>

### 31. [Optical Communications](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/31-optical-communications.md)

> Why can a hair-thin glass fibre carry tens of terabits per second over thousands of kilometres, when copper cable struggles past a few hundred metres at 10 Gb/s?
>
> What limits an optical link — the light that is lost, the shape that is smeared, or the noise added on the way — and how does an engineer tell which one?

<details><summary>9 sections · 6 figures</summary>

- **31.1** Optical transmission fundamentals
- **31.2** Fiber characteristics
- **31.3** Attenuation
- **31.4** Dispersion
- **31.5** Optical transmitters
- **31.6** Optical receivers
- **31.7** Wavelength-division multiplexing
- **31.8** Optical link budgets
- **31.9** System limitations

</details>

### 32. [RF and Microwave Fundamentals](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-6-communication-theory/32-rf-and-microwave-fundamentals.md)

> Why does a circuit that works at 10 MHz stop working at 2 GHz with the same component values?
>
> How do RF engineers describe, match, measure and radiate signals when voltage and current are no longer the natural variables?

<details><summary>10 sections · 6 figures</summary>

- **32.1** RF signal behavior
- **32.2** Impedance matching
- **32.3** S-parameters
- **32.4** RF components
- **32.5** Resonators
- **32.6** Microwave networks
- **32.7** Antenna fundamentals
- **32.8** Radiation patterns
- **32.9** Gain and directivity
- **32.10** RF measurements

</details>

## Part VII — Control-System Fundamentals

The earlier parts of this book analysed circuits and signals as given: a network is built, a signal arrives, and the task is to predict the response. Control turns the question around. A motor must hold a position against a changing load, a generator must keep its speed when demand jumps, an oven must reach and hold a temperature, a laser must keep its output power constant as it ages, a drone gimbal must stay level in a gust. In each case a measurement of the output is fed back to adjust the input, and the closed loop behaves very differently from its parts — faster, more accurate and less sensitive to disturbances when the design is right, oscillating or unstable when it is not. This part develops the theory behind that behaviour. It uses only mathematics the book has already built — differential equations, the Laplace and Z-transforms, transfer functions, poles and zeros, frequency response — and applies it to systems from every energy domain, so that the same tools describe an RLC circuit, a vehicle suspension, a power-system oscillation and a position servo.

*Part opener:* [`part-7-control-system-fundamentals/README.md`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-7-control-system-fundamentals/README.md)

### 33. [Dynamic-System Modeling](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-7-control-system-fundamentals/33-dynamic-system-modeling.md)

> How do we turn a physical device — electrical, mechanical, thermal, fluid — into equations that predict its response to an input?
>
> How are the models of separate parts combined into one system model, and how far can that model be simplified before it stops being useful?

<details><summary>7 sections · 6 figures</summary>

- **33.1** Physical system models
- **33.2** Differential equations
- **33.3** Transfer functions
- **33.4** Block diagrams
- **33.5** Signal-flow graphs
- **33.6** System interconnections
- **33.7** Model simplification

</details>

### 34. [Feedback and Stability](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-7-control-system-fundamentals/34-feedback-and-stability.md)

> Why does closing a loop make a system insensitive to its own imperfections, and what does that cost?
>
> How can we decide, from a model of the open loop alone, whether the closed loop will be stable, how far it is from instability, and how accurately it will follow its command?

<details><summary>9 sections · 6 figures</summary>

- **34.1** Open-loop and closed-loop systems
- **34.2** Feedback principles
- **34.3** Characteristic equations
- **34.4** Stability concepts
- **34.5** Routh–Hurwitz criterion
- **34.6** Root-locus fundamentals
- **34.7** Steady-state error
- **34.8** Frequency-domain stability
- **34.9** Bode and Nyquist methods

</details>

### 35. [Control Design Fundamentals](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/part-7-control-system-fundamentals/35-control-design-fundamentals.md)

> How are "fast", "well damped" and "accurate" turned into numbers a controller can be designed to meet?
>
> How do the PID controller, loop shaping and state feedback meet those numbers, and what changes when the controller becomes a sampled digital program?

<details><summary>8 sections · 6 figures</summary>

- **35.1** Transient-response specifications
- **35.2** PID controllers
- **35.3** Controller tuning
- **35.4** Gain and phase margins
- **35.5** State-space introduction
- **35.6** Controllability
- **35.7** Observability
- **35.8** Digital control fundamentals

</details>
