# Muscle-controlled cursor

A forearm electromyography (EMG) system that will recognize five hand and wrist gestures and use them to move a computer cursor.

**Status: early development.** The acquisition interface and the gesture schedule for simulated data are written. Signal generation, filtering, classification, and the hardware reader are not written yet.

## How it will work

```mermaid
flowchart LR
    A[Simulated EMG] --> C[Source interface]
    B[ESP32 and amplifier] --> C
    C --> D[Buffer]
    D --> E[Filtering]
    E --> F[Gesture classifier]
    F --> G[Cursor control]
```

Both the simulated signal and the real hardware provide data through the same interface, so the rest of the code can be built and tested before the hardware is ready.

| Gesture | Role |
|---|---|
| Rest | No movement |
| Fist, open hand, wrist flexion, wrist extension | One cursor direction each |

## Design choices

- **One array shape.** Data is `(channels, samples)` everywhere and is transposed once, just before the classifier.
- **Reproducible test data.** The simulated source shuffles its gesture schedule from a fixed seed, so every run has the same known answers.
- **Custom hardware reader.** BrainFlow does not support the BioAmp EXG Pill, so the ESP32 needs its own serial reader.
- **Electrodes on the palm side and back of the forearm.** This placement was chosen because it should separate the gestures better.

## Progress

- [x] Package layout and `Source` interface
- [x] Seeded gesture schedule for simulated EMG
- [x] BrainFlow synthetic board check
- [ ] Simulated signal generation
- [ ] Buffer and filtering
- [ ] Gesture classifier
- [ ] ESP32 serial reader
- [ ] Live cursor control
- [ ] Evaluation: confusion matrix, information transfer rate, and Fitts' law throughput

## Run it

Requires [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/maxenwoehrman-cell/BCI.git
cd BCI
uv sync
uv run python tests/test_smoke.py
```

The last command streams five seconds of data from BrainFlow's synthetic board and prints its sampling rate and timing.

## Layout

```
src/bci/acquisition/   data sources: interface, simulated EMG, ESP32 reader
src/bci/buffer.py      sample buffer (planned)
src/bci/dsp/           filtering (planned)
src/bci/decoding/      gesture classification (planned)
tests/                 smoke test
NOTES.md               decision log
```
