# 32id-procedures

Executable Python procedures for the APS 32-ID imaging beamline:
alignments, baselines, recoveries, calibrations, and other episodic
operational tasks.

**Current release: [v0.0.1](CHANGELOG.md)** — `nv200_trigger_step`
loads the per-axis coded-aperture position list into the two
Piezosystem Jena NV200D/NET controllers and arms them for
FPGA-triggered stepping during tomography fly-scans. See
[CHANGELOG.md](CHANGELOG.md) for details.

Each procedure is **one file** in [`procedures/`](procedures/), named
to match the corresponding [cora](https://github.com/xray-imaging/cora)
`Procedure` slug. The human specification for each procedure lives in
the 32-ID docs under `source/procedures/`; this repo carries the
executable implementation.

## Relationship to 2bm-procedures

The coded-aperture controllers and actuator were relocated from 2-BM
to 32-ID and re-addressed on the 32-ID private subnet. The
`nv200_trigger_step` procedure is ported from
[`2bm-procedures`](https://github.com/xray-imaging/2bm-procedures);
the only beamline-specific change is the two controller IPs
(`10.54.102.8` / `10.54.102.46`).

## Why this lives outside `tomoscan`

`tomoscan` is shared across many beamlines and is intentionally
beamline-agnostic. 32-ID-specific operational procedures don't belong
upstream there — they belong here.

## Layout

```
32id-procedures/
├── procedures/
│   ├── __init__.py
│   └── nv200_trigger_step.py             # NV200D triggered-step buffer programming
├── CHANGELOG.md
└── tests/
```

## Invocation

The coded-aperture procedure is runnable both as a module and as a
plain script:

```bash
python -m procedures.nv200_trigger_step [--n N] [--random]
```

Operator-facing parameters are surfaced via `argparse`; defaults match
the values documented on the corresponding 32-ID docs procedure page.

Requires the vendor Python library:

```bash
pip install nv200 numpy
```

## Relationship to cora

Each procedure here corresponds to one entry in cora's 32-ID
deployment procedures. The Python implementation is the executable
body; cora is the *audit spine*.

## License

See [`LICENSE`](LICENSE).
