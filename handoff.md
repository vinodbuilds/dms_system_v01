# Handoff

## Goal

Maintain the Occupant Detection and Driver Monitoring System as a research/demo
prototype. The complete application starts from the repository-root
`run_dms.py` launcher. It runs the RGB driver monitor, occupant detection,
experimental rPPG estimates, alerts, recording, and the optional NORMAL RGB /
THERMAL / BOTH preview. Do not claim validated RGB/thermal model fusion or
automotive safety qualification.

## Current Repository State

- Repository: `vinodbuilds/dms_system_v01`.
- Active/default branch: `main` only.
- Latest known commit before this handoff update: `fb5f8b47f9193c55f500ac031ca4ebae4440118f` (`Add complete DMS project`).
- The project was copied into this repository while preserving the destination repository's original README/.gitignore history through a two-parent merge commit.
- Root `run_dms.py` is the canonical full-application entry point.
- `tools/run_dms.py` is a compatibility wrapper that delegates to the root launcher.
- `src/demo_recorder.py` orchestrates the full demo. `src/main.py` is a smaller RGB/telemetry entry point, not the canonical full demo.
- GitHub Actions test workflows are configured to run on pushes and pull requests targeting `main`.

## Architecture and Limits

- `src/driver/`: RGB driver monitoring, MediaPipe Face Mesh, face-attribute inference, eye-state and head-pose temporal logic.
- `src/occupant/`: visible person/pet detection with YOLO; no seat assignment or age classification.
- `src/vitals/`: experimental RGB rPPG pulse/breathing estimates; not medical measurements.
- `src/alerts/`: driver and vital alert processing.
- `src/communication/`: optional safety-board output; disabled by default.
- `src/thermal/`: thermal acquisition, frame contracts and experimental inference interfaces.
- `src/fusion/`: RGB and thermal status coordination; it does not establish trained or validated modality fusion.
- `src/ui/`: NORMAL RGB / THERMAL / BOTH preview selector. RGB analysis continues in every display mode; the thermal pane is a raw 32×24 MLX90640 visualization.
- `tools/`: capture, calibration, training, evaluation and hardware utilities.
- `tests/`: unit and contract tests.

The MLX90640 is a 32×24 temperature array. The current implementation does
not use it to detect eyes, yawns, sleep or drowsiness. Raw temperature extrema
are not proof of person presence. Sensor capture, trained presence weights,
and hardware validation remain separate tasks.

## Run and Setup

Use Python 3.11. From the repository root:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install --no-deps -r requirements-yolo.txt
python tools/download_face_attribute_model.py
python run_dms.py
```

The FaceAttribNet ONNX model is downloaded separately and checksum-verified.
Do not add downloaded model assets, recordings, raw datasets, environment
folders, secrets or generated reports to Git.

## Dependency Constraints

- Python target: 3.11.
- MediaPipe is pinned to 0.10.21 because the RGB driver implementation uses
  the legacy `mp.solutions.FaceMesh` API. Do not upgrade MediaPipe without
  migrating and testing the code against the newer Tasks API.
- MediaPipe 0.10.21 requires NumPy below 2 and Protobuf 4.25.3 or later but
  below 5. The main dependency file pins NumPy 1.26.4 and Protobuf 4.25.9.
- Use `opencv-contrib-python` as the single OpenCV distribution. Ultralytics
  is installed with `--no-deps` from `requirements-yolo.txt` to avoid
  installing a second OpenCV package into the shared `cv2` namespace.
- Install Raspberry Pi serial and MLX90640 dependencies from their separate
  requirements files only when the corresponding hardware path is needed.

## Verification and Remaining Work

1. Run the Python unit suite: `python -m unittest discover -s tests -v`.
2. Inspect GitHub Actions on the exact `main` commit and record actual pass/fail results.
3. Test the RGB camera on the intended Windows/Raspberry Pi hardware and confirm visible frames, not just `VideoCapture.isOpened()`.
4. For MLX90640 work, verify the exact breakout pinout, logic voltage, Raspberry Pi model and I²C address before wiring. Capture separate train and validation sessions.
5. Keep the thermal path labelled experimental until a real sensor dataset, independent validation, and measured false-positive/false-negative results exist.
6. Do not make safety-qualified or medical claims from prototype metrics or unit tests.

## Safe Change Rules

- This repository is maintained on `main` only. Do not refer contributors to deleted feature/baseline branches.
- Review `git status`, `git diff --check`, and `git diff --stat` before committing.
- Do not force-push or rewrite shared history.
- Preserve local-only datasets, model weights, recordings and credentials.
- Do not change detector thresholds or algorithm behavior as part of documentation/dependency cleanup without separate tests and explicit review.
