<div align="center">

# 🚗 Occupant Detection & Driver Monitoring System
### Autoliv India — Industry Project | NMAM Institute of Technology, Mangaluru

[![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-purple?style=flat-square)](https://ultralytics.com)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10-orange?style=flat-square)](https://mediapipe.dev)

An AI-powered automotive safety system for real-time occupant classification, driver behaviour monitoring, and contactless vital signs detection.

</div>

---

## Project Overview

This repository is a **research/demo prototype** for driver monitoring and basic
occupant presence detection. It is not an automotive-qualified safety system.

See [docs/WORK_COMPLETED_STATUS.md](docs/WORK_COMPLETED_STATUS.md) for the
consolidated inventory of repository modules, experiments, metrics, commits,
local-only artifacts, and remaining hardware validation.

## Normal RGB pipeline and separate thermal development

The single `main` branch contains the normal RGB driver-monitoring pipeline
and the separate MLX90640 thermal acquisition experiments under `src/thermal/`
and `tools/run_mlx90640_*`. The normal RGB reference state is documented in
[docs/normal_camera_baseline.md](docs/normal_camera_baseline.md); it is a
historical code snapshot, not a separate active branch. The MLX90640 55° target
is a 32×24 temperature array, so its initial ML task is coarse person presence,
not facial landmarks or drowsiness. See [docs/dual_camera_architecture.md](docs/dual_camera_architecture.md)
and [docs/mlx90640_model.md](docs/mlx90640_model.md).

## Implemented in the main branch

### Driver monitoring
- FaceAttribNet (ONNX Runtime) predicts eye openness, transparent eyeglasses,
  and sunglasses as separate attributes.
- Sunglasses scores are temporally smoothed. EAR/PERCLOS processing is blocked
  when the eye channel is classified as occluded or the model is unavailable.
- Sleeping uses consecutive closed-eye predictions, with EAR as a fallback
  when the learned eye state is uncertain.
- Drowsiness uses a 10-second rolling bilateral closed-eye ratio, with at least
  6 seconds of valid coverage, a 25% threshold, 0.5-second confirmation, and
  0.4-second open-eye recovery. This is a responsive prototype **PERCLOS
  proxy**, not a standards-calibrated measurement.
- Head-turn distraction uses a canonical face model and a short neutral
  forward-facing calibration at startup.
- Phone detection uses YOLOv8 COCO class 67. It detects a phone object near the
  visible driver; it does not prove that the driver is holding or using it.

### Occupant detection
- YOLOv8 COCO detects visible people and a limited set of animals (cat, dog,
  horse, sheep, cow).
- The output is a frame-level person/pet count, not seat assignment.

### Vital-sign estimates
- rPPG provides experimental pulse and breathing-rate estimates from forehead
  color changes.
- The displayed BPM band is only a heart-rate proxy. HRV-based stress detection
  is **not implemented**.

### Alerts
- Driver alerts: drowsy, sleeping, distracted, and phone-object detection.
- Vital alerts: high/low BPM and abnormal breathing, subject to the experimental
  signal-quality gate.
- Alerts remain visible in the demo for a short active period and are logged
  to JSON.

## Experimental thermal and webcam work

- SF-TL54 ResNet18 thermal landmark prototype: 54 landmarks + face box;
  augmented checkpoint performed better on the held-out SF-TL54 test set.
- Separate webcam/RGB landmark fine-tuning using MediaPipe pseudo-labels.
- Experimental EAR-based webcam closure monitor; not safety validated.
- MLX90640 32×24 temperature-array capture and a coarse person-presence CNN
  training/inference pipeline. It requires real sensor captures before weights
  can be trained.

Downloaded/trained model assets and captured datasets are intentionally
excluded from Git by `.gitignore`. The root `yolov8n.pt` is the deliberate
tracked model asset used by the RGB pipeline. See [the full work status](docs/WORK_COMPLETED_STATUS.md).

## Not implemented / not validated

- Actual MLX90640 trained weights (hardware data collection is pending).
- Reliable eye-closure/drowsiness detection from the MLX90640.
- Validated RGB + thermal fusion.
- Adult-versus-child-versus-infant classification.
- Infant-left-alone detection from live camera input.
- Seatbelt detection or per-seat occupancy mapping.
- Validated HRV-based stress estimation.
- A backend API or React dashboard in this repository.

See [the detection capability matrix](docs/detection_classes.md) and
[the sunglasses validation guide](docs/sunglasses_detection.md) for limitations
and required evaluation steps.

## Tech Stack

| Area | Implemented technology |
|---|---|
| Object detection | YOLOv8n pretrained on COCO |
| Face landmarks | MediaPipe Face Mesh |
| Eye / eyewear attributes | FaceAttribNet ONNX + ONNX Runtime |
| Image processing | OpenCV |
| Numerical processing | NumPy + SciPy |
| Pulse / breathing prototype | rPPG signal processing |
| Alerts | Python alert engine + JSON log |
| Camera demo | OpenCV VideoCapture / VideoWriter |

A FastAPI backend and React dashboard are not included in the current repository.

## Repository Structure

The complete demo has one canonical launcher: `python run_dms.py`.
See [docs/REPOSITORY_GUIDE.md](docs/REPOSITORY_GUIDE.md) for responsibilities
and preservation rules, and [tools/README.md](tools/README.md) for the
developer-tool index.

```text
occupant-dms-autoliv/
├── run_dms.py                    # Canonical full DMS launcher
├── yolov8n.pt                    # YOLOv8n weights used by the RGB pipeline
├── .github/workflows/            # Automated checks
├── config/                       # Driver and thermal runtime settings
├── data/                         # Local datasets (mostly gitignored)
├── demo/                         # Generated demo recordings (gitignored)
├── docs/                         # Architecture, setup, validation and status
├── logs/                         # Generated runtime logs (gitignored)
├── models/                       # Downloaded/trained weights (gitignored)
├── notebooks/                    # Research notes
├── src/
│   ├── alerts/                   # Alert rules and escalation
│   ├── communication/            # Optional safety-board output
│   ├── driver/                   # RGB face, eye and head-pose monitoring
│   ├── fusion/                   # RGB + thermal status coordination
│   ├── occupant/                 # Visible person/pet detection
│   ├── telemetry/                # Structured telemetry logging
│   ├── thermal/                  # MLX90640 and thermal interfaces
│   ├── ui/                       # Shared RGB / THERMAL / BOTH preview
│   ├── vitals/                   # Experimental rPPG estimates
│   ├── demo_recorder.py          # Full demo orchestration used by run_dms.py
│   └── main.py                   # Minimal RGB/telemetry entry point
├── tests/                        # Unit and contract tests
├── tools/                        # Capture, calibration, evaluation and research
│   └── README.md                 # Tool index and safe run commands
├── requirements.txt              # Python 3.11 runtime/research dependencies
├── requirements-yolo.txt         # Ultralytics package (installed without duplicate OpenCV deps)
├── requirements-pi.txt           # Optional Raspberry Pi serial dependency
├── requirements-mlx90640.txt     # Optional MLX90640 dependencies
├── THIRD_PARTY_NOTICES.md        # Third-party notices
└── README.md
```

Downloaded models, local datasets, recordings and generated logs are intentionally
kept out of normal source commits. Some folders appear only after setup or the
first run because their contents are local and gitignored.

## Installation (Windows)

Use Python 3.11 and run commands from the repository root.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install --no-deps -r requirements-yolo.txt
python tools/download_face_attribute_model.py
```

Ultralytics is installed with `--no-deps` intentionally: MediaPipe requires
`opencv-contrib-python`, while a normal Ultralytics install adds a second OpenCV
package that shares the `cv2` namespace. Its other runtime dependencies are
listed in `requirements.txt`. The FaceAttribNet ONNX weights are downloaded
separately and checksum-verified. Do not commit the downloaded model file to Git.

## Run the Complete DMS (single entry point)

Open Camo Studio first and confirm its live preview is visible. From the
repository root, activate the Python 3.11 environment and run:

```powershell
$env:DMS_CAMERA_INDEX = "1"
python run_dms.py
```

This single command starts the complete demo together: RGB driver monitoring,
occupant detection, rPPG estimates, alerts, recording, and the shared camera
preview selector. No separate terminal or Python process is needed for the
thermal preview.

Click **NORMAL RGB**, **THERMAL**, or **BOTH** at the top of the preview.
In **BOTH** mode, the RGB DMS view and raw 32×24 MLX90640 temperature map are
shown side by side. RGB analysis continues in every preview mode. The thermal
view initializes the MLX90640 only when selected; if the sensor or its
Raspberry Pi I²C dependencies are unavailable, an error is shown and RGB
monitoring continues. The thermal map is a temperature visualization, not
eye/yawn/drowsiness detection or validated RGB/thermal fusion. Press **Q** to
stop. The MP4 is saved under `demo/`.

## Run Tests

```powershell
python -m unittest discover -s tests -v
```

## Evaluate a Saved Driver-Monitoring Clip

Start each clip with the subject facing forward for about one second so neutral
head-pose calibration can complete. Use staged, parked footage only.

```powershell
python tools/evaluate_driver_conditions.py "path\to\test_video.mp4" --csv logs/driver_condition_eval.csv
python tools/evaluate_sunglasses_video.py "path\to\test_video.mp4" --csv logs/sunglasses_eval.csv
```

Review the CSV against manually labelled segments. Do not use adjacent frames
from the same recording as independent train/test samples.

## Current Alert Inputs

| Alert | Current trigger source |
|---|---|
| Sleeping | Both eyes must be classified closed continuously for 3 seconds; the timer resets on reopening, loss of face/eye visibility, or a long observation gap. |
| Drowsy | Time-weighted bilateral closed-eye ratio over 10 seconds; requires at least 6 seconds of valid observations and a 25% ratio, then 0.5 seconds of confirmation. It clears after 0.4 seconds of continuously open eyes. This is a prototype proxy, not standards-compliant PERCLOS. |
| Distracted | Head yaw relative to neutral startup baseline |
| Phone detected | YOLOv8 COCO phone object detection |
| High / low heart rate | Experimental rPPG BPM estimate |
| Abnormal breathing | Experimental rPPG breathing estimate |

Infant-alone, seatbelt-off, and physiological high-stress alerts have no live
detector in this repository and are not claimed as implemented.

## Validation Status

No automotive accuracy claim is made. Each condition must be evaluated on
separate recordings from multiple people, camera positions, lighting levels and
eyewear types. The model and thresholds in this repository are starting points for
research, not production safety limits.

## Drowsiness calibration and STM32 output

The vision thresholds and safety-board UART settings are in
`config/drowsiness.toml`. `ear_closed = 0.22` is provisional; calibrate it with
labelled OV9281 captures before a vehicle test. The service writes a vision CSV
to `logs/` for every run. Use `DMS_SESSION_LABEL=open` and
`DMS_SESSION_LABEL=closed` for calibration recordings, then run:

```sh
PYTHONPATH=src python tools/calibrate_ear.py logs/vision_open.csv logs/vision_closed.csv
```

The serial safety output is disabled by default. On the Pi, install
`requirements-pi.txt`, set `[output].enabled = true`, choose the STM32 UART
device, and run the service. It sends newline-delimited JSON at 10 Hz. See
[`docs/pi_validation_and_dataset.md`](docs/pi_validation_and_dataset.md) for the
hardware acceptance checklist, protocol, eyewear behavior, and dataset process.


## Sunglasses-aware eye monitoring

The current driver-monitoring branch uses FaceAttribNet (ONNX Runtime) to classify sunglasses separately from transparent eyeglasses. Install ONNX Runtime and download the model before starting the live monitor:

```powershell
python -m pip install onnxruntime
python tools/download_face_attribute_model.py
```

See [the sunglasses detection and validation guide](docs/sunglasses_detection.md) for details and limitations.


## MLX90640 quick start (Raspberry Pi)

Enable I²C first, connect the sensor using its verified breakout pinout, and
confirm its I²C address (normally 0x33):

```bash
sudo raspi-config
i2cdetect -y 1
python3 -m pip install -r requirements-mlx90640.txt
python tools/run_mlx90640_capture.py --split train
```

Use `P` for person-present and `N` for no-person samples. Repeat in a separate
validation session with `--split val`. Copy the captured
`data/mlx90640_presence/` folder to a PyTorch machine, train with:

```bash
python tools/train_mlx90640_presence.py --epochs 30
```

Copy the generated local `models/mlx90640_presence_v1.pt` checkpoint back to
the Pi and run:

```bash
python tools/run_mlx90640_presence.py
```

The MLX90640 model is not trained until real sensor samples have been
collected. It currently targets coarse person presence only, not eye closure
or drowsiness.
