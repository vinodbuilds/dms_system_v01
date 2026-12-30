# Repository Guide

## Project purpose and run path

This repository contains a research/demo Occupant Detection and Driver
Monitoring System. It is not an automotive-qualified or production safety
system.

Run the complete application from the repository root:

```powershell
python run_dms.py
```

The root launcher delegates to `src/demo_recorder.py`. That one process
starts the RGB driver monitor, visible occupant detector, experimental rPPG
estimates, alert engine, recording, and shared preview selector. Select
`NORMAL RGB`, `THERMAL`, or `BOTH` in the OpenCV window. RGB analysis
continues in every preview mode.

The thermal pane currently displays/acquires the raw MLX90640 32×24
temperature array. It is not a validated eye, yawn, sleep, or drowsiness
detector, and the project does not claim validated RGB/thermal inference
fusion.

### Other launch and utility scripts

- `tools/run_dms.py` is a compatibility path that delegates to the root
  `run_dms.py`. It is not a second application.
- `src/main.py` is a smaller RGB/telemetry service entry point. It does not
  start the full occupant + rPPG + alert + recording demo.
- `tools/run_thermal_demo.py` and the other `tools/run_*` scripts are
  stand-alone research or hardware diagnostics. They are not required for
  the standard full DMS run.
- Use `tools/README.md` as the index for capture, calibration, evaluation,
  training, export, and experimental scripts.

## Directory map

| Path | Responsibility | Notes |
|---|---|---|
| `run_dms.py` | Canonical application launcher | The single supported entry point for the complete integrated demo. |
| `.github/workflows/` | Automated checks | Test workflows run on pushes and pull requests targeting `main`. |
| `config/` | Runtime settings | Driver thresholds and optional thermal settings. |
| `data/` | Dataset workspace | Local/raw datasets are normally gitignored. |
| `demo/` | Generated recordings | Keep private video out of public Git history. |
| `docs/` | Project documentation | Architecture, capabilities, validation procedures and status. |
| `logs/` | Runtime output | Generated logs and state snapshots; do not commit sensitive recordings. |
| `models/` | Model assets | Downloaded/trained weights are local and generally gitignored. |
| `notebooks/` | Research notes | Reproducible command-line scripts belong in `tools/`. |
| `src/alerts/` | Alert processing | Driver, vital and occupant alert handling. |
| `src/communication/` | Hardware communication | Optional safety-board sender; disabled unless configured. |
| `src/driver/` | RGB driver monitoring | Face attributes, eye state, temporal conditions and head pose. |
| `src/fusion/` | Modality coordination | Reports RGB/thermal channel status; does not imply validated inference fusion. |
| `src/occupant/` | Visible occupant detection | YOLO person/pet detection; no seat assignment or age classification. |
| `src/telemetry/` | Telemetry logging | Structured runtime records. |
| `src/thermal/` | Thermal interfaces | Sensor acquisition, frame contracts and experimental inference. |
| `src/ui/` | Preview selection | NORMAL RGB / THERMAL / BOTH display and lazy thermal acquisition. |
| `src/vitals/` | Vital estimates | Experimental rPPG, not medical measurements. |
| `src/demo_recorder.py` | Full demo orchestration | Called by the root launcher. |
| `src/main.py` | Minimal RGB/telemetry entry | Kept for the separate service use case; not the full demo. |
| `tests/` | Automated tests | Unit/contract coverage; passing tests do not replace hardware validation. |
| `tools/` | Developer utilities | See `tools/README.md`; paths remain stable for existing commands. |

## Branch policy

This repository is maintained on a single shared branch: `main`. The RGB
pipeline, thermal experiments, runtime preview integration, tests and
repository documentation are all present in that branch. Historical branch
labels from earlier development are not active remote branches and should not
be used as checkout or deployment instructions.

Commit approved work directly to `main` for this shared repository. Keep the
original project repository separate; do not change its remotes or push there
when the intended destination is this repository.

## Data and model preservation

1. Do not delete or force-add ignored files as part of routine cleanup.
2. Keep raw datasets, private video, generated logs and large model weights
   out of normal source commits unless there is a reviewed storage plan.
3. Keep model provenance, expected file names and checksums documented.
4. Back up local-only data before changing ignore rules, moving files or
   switching branches.
5. A Git branch preserves tracked Git history; it does not back up ignored,
   untracked or local-only files.

## Safe change workflow

1. Start from `main`; this repository is maintained on a single branch.
2. Keep structural/documentation changes separate from detector behavior
   changes.
3. When a path must change, update imports, scripts, tests and documentation
   together.
4. Run targeted tests and compile checks after the change.
5. Review `git diff --stat`, `git diff --check` and the complete diff before committing to `main`.

## Validation language

Use precise evidence labels:

- **Implemented**: source code exists.
- **Unit-tested**: automated tests cover the behavior.
- **Hardware-tested**: tested on the named physical hardware.
- **Dataset-evaluated**: evaluated on a documented, separated dataset.
- **Safety-qualified**: use only when applicable formal qualification evidence
  exists.

A module importing or a demo window opening does not establish detection
accuracy or safety validation.
