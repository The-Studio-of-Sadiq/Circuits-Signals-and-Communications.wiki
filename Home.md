![Circuits, Signals and Communications](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/main/docs/social-preview.png)

# Circuits, Signals and Communications

**Book 3 — The Circuits, Signals & Communications Core.** The theory of electrical networks, continuous- and discrete-time signals, system behaviour, information transmission and communication channels: the core that connects mathematical methods with almost every other EEE discipline.

## At a glance

| | |
|---|---|
| **Parts** | 7: Circuit Fundamentals → Transient and AC Analysis → Advanced Network Theory → Signals and Systems → Digital Signal Processing → Communication Theory → Control-System Fundamentals |
| **Chapters** | 35, about 269k words, each starting from an engineering problem |
| **Figures** | 201, each computed from the chapter's own numbers by a reproducible Python script |
| **Formats** | Markdown with LaTeX math (reads on GitHub and in Obsidian) and a typeset [PDF](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/pdf/Circuits-Signals-and-Communications.pdf) (780 pages) |
| **Tooling** | One-command PDF build, book checks in CI, and an MCP server for reading and searching the book with an AI client |
| **License** | MIT |

## Where to start

- **New reader:** read on, then open the [[Chapter Guide]] and begin at Chapter 1.
- **Looking for a topic:** the [[Chapter Guide]] lists every chapter's opening questions and sections.
- **Want the PDF:** download it [here](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/pdf/Circuits-Signals-and-Communications.pdf) or from the [latest release](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/releases/latest), or build your own ([[Tooling]]).
- **Using Claude or another AI client:** the book ships an MCP server ([[Tooling]]).
- **Found an error or want to help:** see [[Contributing and House Style]].

## The backbone

**circuit laws → network analysis → transients and AC → network theory → signals and systems → DSP → communication → control.**

Every later part treats circuits and signals as the same mathematics seen from a different engineering destination: the impedance of Part II becomes the transfer function of Part III, the frequency response of Part IV, the digital filter of Part V, the channel of Part VI and the loop gain of Part VII.

## The method

Each chapter starts from an **engineering problem** (a power-factor penalty, a probe that rings, a cable that reflects a fast edge, an aliased recording, a modem that falls back to a lower rate, a drone that oscillates when its gain is raised), builds a **model with stated assumptions**, solves it, and takes it to a **measurable consequence**. Real numbers come in tables with units and in worked examples recomputed in full; each chapter closes with a *What remains open* table. There are no exercises.

After every important law, theorem or rule a box states what kind of truth it is:

| Label | Meaning | Examples |
|---|---|---|
| **Fundamental** | Follows from physical law | KCL from charge conservation, KVL in lumped circuits, the telegrapher's equations from Maxwell's equations |
| **Derived** | A mathematical consequence of more basic results | Thévenin's theorem from linearity, convolution from LTI, the sampling theorem, Shannon capacity |
| **Approximate** | Valid under stated assumptions | Lumped elements, small-signal models, narrowband and high-SNR approximations, dominant poles |
| **Empirical** | Fitted to observation | Hata path loss, Ziegler–Nichols tuning, fibre attenuation curves, Carson's rule |

## Boundaries with the other books

| Topic | Where it lives |

## FAQ

**What do I need to know first?** Calculus, complex numbers, linear algebra, differential equations and basic probability. Transforms and random processes are recapped where they are used.

**Can I read it in Obsidian?** Yes: open the repository folder as a vault; math and links work.

**Can I reuse it?** Yes, under the MIT License. Please credit the book; [`CITATION.cff`](https://github.com/The-Studio-of-Sadiq/Circuits-Signals-and-Communications/blob/main/CITATION.cff) gives a citation.
