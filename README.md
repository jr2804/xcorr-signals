# xcorr-signals

> Fast cross-correlation for estimating and compensating time delay between
> audio signal channels. A Rust DSP core exposed through a Python API and CLI.

<!-- BANNER: 21:9 hero image, centered, width=100% -->

<!-- markdownlint-disable MD033 -->
<p align="center">
  <a href="https://pypi.org/project/xcorr-signals/"><img alt="PyPI" src="https://img.shields.io/pypi/v/xcorr-signals"></a>
  <a href="#"><img alt="Python 3.13+" src="https://img.shields.io/badge/python-3.13%2B-3776ab?logo=python"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-green.svg"></a>
  <a href="https://github.com/jr2804/xcorr-signals/actions"><img alt="CI" src="https://github.com/jr2804/xcorr-signals/actions/workflows/ci.yml/badge.svg"></a>
</p>
<!-- markdownlint-enable MD033 -->

---

## What problem does this solve?

If two recordings of the same event are a few samples apart, aligning them by
hand is slow and unreliable. `xcorr-signals` measures that offset directly:

- **Constant offset** — one delay per channel from
  `determine_delay_from_average_py`.
- **Changing offset** — a per-frame delay track from
  `determine_delay_vs_time_py`.
- **Cleanup** — zero-pad both files into alignment with the CLI's
  `compensate-delay` command.

The measurement runs in a Rust DSP core (FFT cross-correlation, real Hilbert
envelope, scaling) exposed through PyO3/NumPy, with a Typer CLI and a
NumPy-compatible Python API.

## Contents

- [What problem does this solve?](#what-problem-does-this-solve)
- [What it does](#what-it-does)
- [Installation](#installation)
- [Quick start](#quick-start)
  - [Single delay from Python](#single-delay-from-python)
  - [Delay over time](#delay-over-time)
  - [Multi-channel pairing](#multi-channel-pairing)
  - [CLI](#cli)
- [Limitations](#limitations)
- [Environment variables](#environment-variables)
- [Documentation](#documentation)
- [Development](#development)
- [CI/CD](#cicd)
- [Contributing](#contributing)
- [License](#license)

## What it does

`xcorr-signals` measures the time delay between a test audio signal and a
reference — a common task in acoustics, speech quality assessment, and
multi-channel recording alignment. It supports:

- **Single-delay** estimation (constant delay across the whole recording)
- **Delay-vs-time** tracking (per-frame delay for drifting channels)
- **Delay compensation** (zero-pad both signals to align them)
- **Multi-channel** pairing: 1×1, N×1, or M×M pairwise (1-indexed)

The heavy lifting (FFT cross-correlation, Hilbert envelope, scaling) is done
in Rust via PyO3/NumPy bindings; the Python layer provides a CLI and
NumPy-compatible API.

## Installation

```bash
# From PyPI (recommended)
pip install xcorr-signals

# Or with uv
uv add xcorr-signals

# Or from source
uv sync
uv run maturin develop
```

Requires **Python 3.13+** and a Rust toolchain (for source builds).

## Quick start

The examples generate a known delay, then measure it. They use a noise burst
with leading silence; a periodic tone would make the correlation peak
ambiguous (see [Limitations](#limitations)).

### Single delay from Python

`determine_delay_from_average_py` averages the correlation over frames and
returns one delay per signal channel:

```python
import numpy as np
from xcorr_signals import determine_delay_from_average_py

fs = 48_000
n = fs  # 1 second of audio

rng = np.random.default_rng(42)
reference = np.zeros(n)
reference[64:] = rng.standard_normal(n - 64)  # noise burst, leading silence
test = np.zeros(n)
test[240:] = reference[:-240]  # delay test by 240 samples = 5 ms

delay = determine_delay_from_average_py(
    test.reshape(-1, 1),  # (samples, channels)
    reference,
    frame_size=n,         # one frame over the whole signal
    hop_size=n,
    n_lags=1000,          # search ±1000 samples
    scaling="normalized",
)
print(delay)
print(f"{delay[0]} samples = {delay[0] / fs * 1000:.3f} ms")
```

Output:

```text
[240.]
240.0 samples = 5.000 ms
```

### Delay over time

When the delay can drift, `determine_delay_vs_time_py` correlates each frame
and exposes the peak lag per frame in `result.frames[channel]`:

```python
from xcorr_signals import determine_delay_vs_time_py

track = determine_delay_vs_time_py(
    test.reshape(-1, 1),
    reference,
    frame_size=9600,       # 200 ms @ 48 kHz
    hop_size=9600,
    n_lags=1000,
    scaling="normalized",
    reliability_threshold=0.3,
)
print([int(frame.lags[frame.peak_index]) for frame in track.frames[0]])
```

Output:

```text
[240, 240, 240, 240, 240]
```

### Multi-channel pairing

`determine_delay_multi_channel` returns the dominant pair as
`(best_delay, best_channel, peak)`, where the channel index is 0-based. With
one reference channel, every test channel is paired against it:

```python
from xcorr_signals import determine_delay_multi_channel

noise = np.random.default_rng(3).standard_normal(n)

best_delay, best_channel, peak = determine_delay_multi_channel(
    np.column_stack([noise, test]),  # 2 test channels
    reference,                        # 1 reference channel
    frame_size=n,
    hop_size=n,
    n_lags=1000,
    scaling="normalized",
)
print(best_delay, best_channel, round(peak, 3))
```

Output:

```text
240.0 1 0.998
```

For M×M pairing, pass an `(samples, M)` reference with the same channel count
as the test signal; the helper pairs `(1,1), (2,2), …` and returns the
strongest pair. Other channel-count combinations raise `ValueError`.

### CLI

```bash
xcorr-signals delay-from-average test.wav reference.wav
```

```text
delay,test_channel,reference_channel
240,1,1
```

The CLI uses 1-indexed channels. Other commands:

```bash
# Track delay over time (per-frame)
xcorr-signals delay-vs-time test.wav reference.wav -f 4096 -H 2048 -o delays.csv

# Cross-correlation values for every lag
xcorr-signals xcorr test.wav reference.wav -o xcorr.csv

# Compensate (align) both signals
xcorr-signals compensate-delay test.wav reference.wav -o aligned_
# → aligned_test_compensated.wav
# → aligned_reference_compensated.wav
```

All commands accept multi-channel WAV files. Channel pairing rules:

| Channels | Pairing |
|----------|---------|
| 1 test + 1 ref | single pair `(1, 1)` |
| N test + 1 ref | all combinations `(1,1), (2,1), … (N,1)` |
| M test + M ref | pairwise `(1,1), (2,2), … (M,M)` |

## Limitations

- The test and reference must share related, non-periodic content with a
  distinct correlation peak. Periodic tones can produce multiple equally
  strong peaks; independent noise or silence gives no meaningful delay. Use
  noise bursts with silence margins (as above) for a clean result.
- `n_lags` bounds the search to `[-n_lags, +n_lags]` samples. Delays outside
  that window are not visible to the estimator.
- Results are whole-sample lags; there is no sub-sample interpolation.
- CLI inputs must have the same sample rate. Unequal signal lengths are
  zero-padded to the longer side. Multi-channel pairing accepts one reference
  channel or equal test/reference channel counts; other combinations raise
  `ValueError`.

## Environment variables

| Variable | Description |
|----------|-------------|
| `XCORR_SIGNALS_OUTPUT_FILE` | Default output file for CSV commands |

## Documentation

- **User guide**: [Delay estimation guide](https://jr2804.github.io/xcorr-signals/guides/delay-estimation/)
- **Concepts**: [Cross-correlation](https://jr2804.github.io/xcorr-signals/concepts/cross-correlation/), [Convolution](https://jr2804.github.io/xcorr-signals/concepts/convolution/), [Hilbert transform](https://jr2804.github.io/xcorr-signals/concepts/hilbert-transform/)
- **API reference**: [Python API](https://jr2804.github.io/xcorr-signals/reference/api/) · [CLI reference](https://jr2804.github.io/xcorr-signals/reference/cli/)
- **Full docs**: [https://jr2804.github.io/xcorr-signals/](https://jr2804.github.io/xcorr-signals/)

## Development

```bash
# Clone and set up
git clone https://github.com/jr2804/xcorr-signals.git
cd xcorr-signals
mise dev          # install Python dependencies

# Build Rust extension
mise run build-rust

# Run tests + quality checks
mise test         # pytest with coverage
mise lint         # ruff
mise spell        # codespell
mise format       # pyreorder + ruff
mise all          # test + lint + spell + format + docs

# Documentation
mise docs         # build static site
```

## CI/CD

| Workflow | Triggers | Jobs |
|----------|----------|------|
| **CI** (`ci.yml`) | push, PR to `main` | test matrix (3 OS × 3 Python versions) + lint + docs |
| **Release** (`release.yml`) | push to `main` (unless HEAD contains `[skip release]`) | CalVer tag + abi3 wheel/sdist, PyPI publish, GitHub release |

Releases are automatic. Each push to `main` creates the next `YYYY.M.N`
CalVer tag, builds one `manylinux_2_34` CPython 3.13+ abi3 wheel plus an
sdist, publishes them to PyPI via trusted publishing, and creates a GitHub
release. Include `[skip release]` anywhere in the HEAD commit message to
suppress a release; the post-release version-stamp commit does this
automatically.

## Contributing

See [Contributing](https://jr2804.github.io/xcorr-signals/contributing/) and
[Code of Conduct](https://jr2804.github.io/xcorr-signals/code_of_conduct/).

## License

MIT — see [LICENSE](LICENSE).
