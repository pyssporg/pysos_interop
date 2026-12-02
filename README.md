# pysos_interop

`pysos_interop` is the communication hub contract for system-of-systems simulation: one neutral `EntityState` plus working protocol interop, so engines and viewers exchange entity state without owning each other's schema. The core is standard-library only; DIS and Rerun export are optional extras. RPR traffic is consumed from a `pyfmi_rpr`-built communication FMU through its wire interface; this package neither owns RPR nor imports `pyfmi_rpr` or `pysos_rpr`.

## Install

Python 3.11 or newer is required. The core has no dependencies; the optional
adapters need their extra.

```bash
pip install pysos-interop
pip install "pysos-interop[dis]"   # IEEE 1278.1 Entity State PDU codec
pip install "pysos-interop[rerun]" # optional .rrd export, Python >= 3.11
pip install -e ".[dev]"            # this checkout, with tests and lint
pip install -e "repos/pysos_interop[dev]"  # from the workspace root
```

The core never imports any adapter. `pysos_interop.dis` imports `opendis` when
the module is imported; `pysos_interop.rerun_sink` imports `rerun` lazily when
a sink is constructed. The `dis` and `rerun` extras are independent.

## API

```python
from pysos_interop import EntityKey, EntityState, dead_reckon

key = EntityKey(1, 1, 7)
state = EntityState(key, 0.0, (0.0, 0.0, 1000.0), (50.0, 0.0, 0.0),
                    (0.0, 0.0, 0.0), (0.0, 0.0, 0.0), "AC-7")
next_state = dead_reckon(state, 1.0, algorithm=2)
```

## Transport

`Channel` is the IPv4 UDP edge, unicast or multicast. `UnixChannel` is the
single-host Unix-domain datagram edge with the same `send` and `recv(timeout)`
contract, one datagram per message. Pass `bind=True` to receive.

```python
from pysos_interop import Channel

with Channel.from_endpoint("unix:///tmp/peer.sock", bind=True) as receiver:
    payload = receiver.recv(1.0)

with Channel.from_endpoint("unix:///tmp/peer.sock") as sender:
    sender.send(payload)
```

Abstract names (`unix://@name`, or `UnixChannel("@name")`) need no filesystem
cleanup and are preferable for ephemeral runs. A pathname receiver unlinks a
stale socket before binding, but refuses to remove a non-socket path.

## Truth stream and measurement CSV

`TruthRecorder` writes one row per entity per sample together with a
`<run>.meta.json` sidecar: run id, local origin, model ids, the observed entity
catalogue, sample rates, format version and start time.

```python
from pysos_interop import TruthRecorder, export_measure_csv, read_truth_metadata

with TruthRecorder("run.jsonl", run_id="r-42", sample_rate_hz=10.0,
                   model_ids={"1_1_7": "aircraft"}) as recorder:
    recorder.write_sample([state_a, state_b])   # one sample, all entities

metadata = read_truth_metadata("run.jsonl")
export_measure_csv("run.jsonl", "run.csv")
```

The CSV has a leading `time` column in simulation seconds and one float column
per entity/channel named `<site>_<app>_<entity>.<channel>`. Strip the
`<slug>.` prefix and feed one entity's columns to
`pyssp_vv.measure.Trajectory`; the values need no translation. A missing sample
is `nan`, which the measurement layer reports as missing coverage.

## Sample fan-in

`SampleFanIn` aligns one sample per expected slug when each publisher owns its
own ordinal sequence. Ordinal-only wire samples have no time field, so
`sample_timestamp(n, sample_period_s)` defines sample `n` at
`n * sample_period_s`.

```python
from pysos_interop import SampleFanIn

fan_in = SampleFanIn(["1_1_7", "1_1_8"], write_sample, sample_period_s=0.1)
fan_in.observe("1_1_7", state_a)
fan_in.observe("1_1_8", state_b)   # flushes [state_a, state_b]
fan_in.poll()                      # applies the 2 s partial-sample watchdog
fan_in.flush()                     # drains the tail at end of stream
```

It is recorder-side assembly only: standard library, no socket, no file format,
no protocol import, and no run control or CLI.

## Rerun export (optional)

`pysos_interop.rerun_sink` turns a recorded JSONL stream, or live
`EntityState` values, into an `.rrd` file. It is synchronous, owns no
thread or socket, and imports `rerun` only when a sink is constructed, so the
core stays dependency-light and the module imports cleanly without the extra.

```python
from pysos_interop.rerun_sink import recordings_to_rrd

recordings_to_rrd(
    "run.jsonl",
    "run.rrd",
    app_id="pysos_interop",
    labels={"1_1_7": "ALPHA", "1_1_8": "BRAVO"},
    colors={"1_1_7": (0, 128, 255), "1_1_8": (255, 128, 0)},
)
```

Paths follow `world/entity/<site>_<app>_<entity>/{pose,trail,marker}` plus
`status/{airspeed_mps,altitude_m,climb_rate_mps}`. The Rerun world frame is
ENU and orientation is logged as a `(x, y, z, w)` quaternion.

`labels` and `colors` are optional and keyed by the documented wire slug
`<site>_<application>_<entity>`, not by marking. A supplied label becomes a
static `world/entity/<slug>/label` `TextDocument`; a supplied 0-255 RGB colour
tints that entity's `marker` and `trail`. Slugs without an entry keep the
previous output exactly; with neither mapping supplied the `.rrd` is unchanged.

## Development

```bash
python -m pytest                       # default suite
python -m pytest -m "not network"      # skip the opt-in multicast test
ruff check src tests
```

The multicast test is skipped unless `PYSOS_NETWORK_TESTS=1` is set. Ruff is
configured in `pyproject.toml` (line length 100, target `py311`). Read
[`AGENTS.md`](AGENTS.md) and the
[intent](docs/breakdown/00-intent/intent.md) before changing behaviour; the
module stack is in
[`docs/breakdown/02-architecture/layers.md`](docs/breakdown/02-architecture/layers.md).
