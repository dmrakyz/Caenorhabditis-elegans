# 🪱 C. elegans Neural Simulation

An interactive, connectome-driven simulation of *Caenorhabditis elegans* locomotion — emergent worm behaviour arising from a simplified but biologically-grounded neural circuit, rendered in real-time on an HTML5 canvas.

**[Live demo →](https://dmrakyz.github.io/Caenorhabditis-elegans/)**

-----

## What is this?

*C. elegans* is a 1mm nematode worm with exactly **302 neurons** — the only animal whose complete connectome (neural wiring diagram) has been fully mapped. This simulation models its core chemosensory and locomotion circuits to produce realistic emergent behaviours:

- **Forward crawl** — DB/VB motor neurons propagate a body wave via proprioceptive feedback
- **Reversal** — AVA command interneurons dominate and drive backward motion
- **Chemotaxis** — ASEL/ASER sensory neurons detect food gradients and steer via AIY→AVB
- **Omega turns & pirouettes** — deep body bends driven by SMB/RIA interneurons
- **Feeding** — pharyngeal pumping when the worm is on food

-----

## Neural circuit

|Neuron     |Type               |Role                                       |
|-----------|-------------------|-------------------------------------------|
|ASEL / ASER|Chemosensory       |Salt/chemical gradient detection           |
|AWC        |Chemosensory       |Odorant sensing                            |
|AIY        |Interneuron        |Forward drive, integrates ASEL signal      |
|AIZ        |Interneuron        |Reversal/turn drive, integrates ASER signal|
|AIB        |Interneuron        |Mediates reversals downstream of AWC       |
|RIA        |Interneuron        |Head steering coordination                 |
|AVB        |Command interneuron|Forward locomotion                         |
|AVA        |Command interneuron|Backward locomotion                        |
|SMB        |Motor interneuron  |Head turns, omega turns                    |
|RMD        |Motor interneuron  |Dorso-ventral head control                 |
|DB / VB    |Motor neurons      |Body-wall muscle (forward wave)            |
|DA / VA    |Motor neurons      |Body-wall muscle (reverse wave)            |

-----

## Features

- **48-segment body** with realistic tapered morphology
- **Proprioceptive feedback** — stretch-receptor signals propagate the undulatory wave
- **Chemical gradient field** — Gaussian concentration fields from food sources
- **Emergent state detection** — real-time classification of behavioural state
- **Interactive controls** — tap to place food, hold to prod the worm
- **Sliders** — timescale, viscosity, chemical concentration, proprioceptive feedback strength
- **Neural activity panel** — live activity bars for key neurons
- **Metrics panel** — speed (µm/s), undulation frequency (Hz), body curvature, displacement

-----

## Usage

No build step, no dependencies. Just open the file in a browser.

```bash
git clone https://github.com/your-username/celegans-sim.git
cd celegans-sim
open index.html   # or serve with any static server
```

Or serve locally:

```bash
npx serve .
# or
python3 -m http.server 8080
```

### Controls

|Input                |Action                                |
|---------------------|--------------------------------------|
|**Tap** canvas       |Place food (chemical attractant)      |
|**Hold** canvas      |Prod the worm (mechanical stimulus)   |
|**🍀 Food** button    |Spawn food at random position         |
|**⏸ Pause**          |Pause/resume simulation               |
|**↺ Reset**          |Reset worm position and neural state  |
|**⚡ Noise**          |Toggle stochastic neural noise        |
|**Timescale** slider |Speed up or slow down simulation      |
|**Viscosity** slider |Change medium resistance              |
|**Chem conc.** slider|Amplify/attenuate chemical gradient   |
|**Prop. fdbk** slider|Scale proprioceptive feedback strength|

-----

## Project structure

```
celegans-sim/
├── index.html          # Main simulation (self-contained)
├── README.md
└── LICENSE
```

The simulation is intentionally self-contained in a single HTML file — no bundler, no framework, no external dependencies.

-----

## Biology notes

- Undulation frequency (~0.5 Hz) and speed (~300 µm/s) are in the observed biological range for *C. elegans* on agar
- The AVB↔AVA mutual inhibition models the real bistable forward/reverse switch
- ASEL responds to increasing NaCl concentration; ASER to decreasing — this asymmetry is modelled via the dConc derivative term
- Proprioceptive feedback (stretch receptors → motor neurons ahead) is a key mechanism for wave propagation without a central pattern generator

-----

## References

- White et al. (1986) — *The structure of the nervous system of the nematode C. elegans*
- Kato et al. (2015) — *Global brain dynamics embed the motor command sequence of C. elegans*
- Bargmann (2006) — *Chemosensation in C. elegans*
- [WormAtlas](https://www.wormatlas.org) — neuroanatomy reference
- [OpenWorm project](https://openworm.org) — open-source C. elegans simulation

-----

## License

MIT