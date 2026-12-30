# Repository Work Summary and Current Status

Last consolidated: 2026-12-30
Repository: `vinodbuilds/dms_system_v01`
Active branch: `main` (single-branch repository)

## 1. What is in the VS Code project / repository

The repository is the Occupant Detection & Driver Monitoring System (DMS). The
tracked project contains the following major areas:

- `src/driver/`: normal RGB driver monitor, FaceAttribNet adapter, temporal
  eye-closure and head-turn logic, and camera-mode monitor factory.
- `src/occupant/`: YOLO-based visible person/pet detection.
- `src/vitals/`: experimental RGB rPPG pulse/breathing estimation.
- `src/alerts/`: driver, vital and occupant alert processing.
- `src/communication/`: optional safety-board sender; output is disabled by
  default in the configuration.
- `src/fusion/`: RGB + thermal status coordination; no validated model-level fusion.
- `src/ui/`: shared NORMAL RGB / THERMAL / BOTH preview selector.
- `src/thermal/`: thermal frame contracts, fixed-range preprocessing,
  single-channel UVC adapter, legacy ONNX driver-model interface, and the
  new MLX90640 I²C temperature-array source.
- `tools/`: camera launchers, dataset capture, training, evaluation, export,
  visual-audit and sensor-run scripts.
- `config/`: driver/drowsiness thresholds and thermal sensor configuration.
- `tests/`: tests for eye/alert timing, head pose, sunglasses gating,
  thermal frame handling, thermal preprocessing and the MLX90640 model
  input shape.
- `docs/`: baseline, architecture, sensor setup, data collection and
  limitations.
- `requirements.txt`, `requirements-pi.txt` and
  `requirements-yolo.txt`, `requirements-pi.txt` and
  `requirements-mlx90640.txt`: YOLO, Raspberry Pi and MLX90640-specific
  dependencies.

## 2. Normal RGB camera work

The normal camera pipeline is preserved as the reference implementation.
It includes:

- OpenCV camera capture and DMS demo recording.
- MediaPipe Face Mesh.
- FaceAttribNet ONNX for eye openness and eyewear attributes.
- Eye-closure state filtering, a continuous 3-second sleep-closure timer,
  and a rolling closed-eye-ratio drowsiness proxy.
- Head yaw/pitch distraction estimation and temporal filtering.
- YOLOv8 COCO phone-object and visible person/pet detection.
- Experimental rPPG pulse and breathing estimates.
- Alert handling and optional serial safety output.

The complete application is launched from the repository root with `python run_dms.py`. The root launcher delegates to `src/demo_recorder.py`, which starts the RGB driver monitor, occupant detector, rPPG estimates, alerts, recording and shared preview selector. The recorder reads `DMS_CAMERA_INDEX` and `DMS_CAMERA_BACKEND` and writes timestamped MP4 files under `demo/`.
Camo Studio can be used as a virtual camera source, but the latest observed
Camo index-0 attempt returned blank frames. Camo-to-Python capture is therefore
not marked verified. A live camera index must be confirmed by visible frames,
not by `VideoCapture.isOpened()` alone.

The historical RGB reference state is documented in
`docs/normal_camera_baseline.md` and identified by its source commit. It is a
documentation snapshot, not a separate active Git branch.

## 3. Earlier high-resolution thermal landmark prototype (SF-TL54)

A separate thermal-landmark experiment was trained using the SF-TL54 grayscale
split. This model predicts a face box and 54 facial landmarks (112 outputs).
The augmented ResNet18 checkpoint improved the held-out test metrics over the
baseline checkpoint:

| Metric | Baseline | Augmented |
|---|---:|---:|
| Mean landmark error | 5.740 px | 5.339 px |
| Median landmark error | 5.113 px | 4.789 px |
| P95 landmark error | 12.247 px | 11.367 px |
| PCK <= 5 px | 48.52% | 52.72% |
| PCK <= 10 px | 88.97% | 91.61% |
| PCK <= 15 px | 98.04% | 98.94% |
| Mean face-box IoU | 0.9296 | 0.9105 |

The augmented model was also visually audited on the same 576-image / 32-person
held-out split. This is a face-landmark experiment, not an eye-open/closed,
drowsiness, sleep or head-pose classifier. SF-TL54 does not provide the
temporal eye-state labels needed to claim those features.

Committed supporting scripts include:

- `tools/train_sftl_landmarks_aug.py`: augmentation fine-tuning from the
  baseline checkpoint.
- `tools/compare_sftl_checkpoints.py`: same-test-split comparison.
- `tools/visualize_sftl_test.py`: overlays and image-level error export.
- `tools/export_sftl_landmarks_onnx.py`: export of the 112-output model.
- `tools/run_thermal_landmarks_pt.py`: direct PyTorch single-channel
  thermal-frame inference runner.
- `tools/run_thermal_landmarks.py`: ONNX inference demo.
- `tools/run_thermal_landmarks_webcam.py`: RGB webcam smoke test for the
  high-resolution landmark model.

This prototype was trained/evaluated on a laptop RTX 4050. A normal RGB
webcam or Camo video is not thermal imagery; grayscale conversion or a
pseudo-thermal colour map does not validate thermal-domain accuracy.

## 4. Separate webcam RGB adaptation experiment

A separate RGB webcam dataset path was added to see whether the landmark model
could better fit visible-light webcam footage:

- `tools/collect_webcam_rgb_pseudolabels.py`: captures grayscale webcam
  frames with 54 approximate MediaPipe pseudo-labels.
- `tools/train_webcam_rgb_adaptation.py`: fine-tunes a separate checkpoint.
- `tools/run_webcam_rgb_ear_monitor.py`: experimental EAR/closure prototype.
- `tools/run_thermal_webcam_demo.py`: pseudo-thermal display using the
  webcam-adapted model.

The local webcam adaptation training completed 15 epochs and reached a best
pseudo-label validation error of 11.792 px. This only measures agreement with
MediaPipe-generated labels. It is not human-annotated accuracy and the
experimental EAR monitor is not safety validated.

## 5. Current target hardware: MLX90640 55-degree sensor

The uploaded hardware list specifies an MLX90640 55-degree thermal array.
This sensor returns 32×24 calibrated temperature values (768 pixels) over
I²C. It is a low-resolution temperature array, not a high-resolution thermal
video camera. It cannot support face landmarks or eye contours at this
resolution.

A sensor-specific MLX90640 person-presence pipeline has now been committed:

- `src/thermal/mlx90640_source.py`: Raspberry Pi I²C acquisition with
  Celsius temperature frames.
- `tools/run_mlx90640_capture.py`: heatmap preview and labelled capture.
  Press P for person present, N for no person, Q to quit.
- `tools/mlx90640_presence_model.py`: CNN input contract
  `[N,1,24,32]`.
- `tools/train_mlx90640_presence.py`: trains a coarse binary presence model.
- `tools/run_mlx90640_presence.py`: Raspberry Pi inference.
- `requirements-mlx90640.txt`: I²C/MLX90640 Python dependencies.
- `docs/mlx90640_model.md`: wiring, capture, train and deployment procedure.
- `tests/test_mlx90640_presence_model.py`: input/output shape checks.

**The MLX90640 model is an architecture and pipeline, not a trained model yet.**
The physical sensor has not been connected in this work session, so no
MLX90640 dataset, trained weights or hardware accuracy result exists. First
capture actual sensor frames in the final mounting position, using separate
train and validation sessions. The initial task is coarse person-present /
no-person classification only.

The Raspberry Pi Global Shutter RGB camera remains the primary detailed eye
and face sensor. Do not use the old five-output thermal ONNX interface as if
it were compatible with the MLX90640 CNN.

## 6. Main branch and integration state

The repository is maintained on one branch: `main`. It contains the normal
RGB driver-monitoring pipeline, occupant detection, experimental rPPG and
alerts, thermal acquisition and preview code, tests, tools, and documentation.
The repository has no active feature or baseline branches; branch names from
earlier development are historical provenance only.

The full application is launched from the repository root with
`python run_dms.py`. That launcher delegates to `src/demo_recorder.py`.
The optional thermal view reports raw MLX90640 sensor information; validated
RGB/thermal model-level inference fusion is not present.

The repository-organization changes do not alter driver thresholds, detection
logic, model weights, camera acquisition settings or thermal sensor behavior.

## 7. Files intentionally not committed

The repository's `.gitignore` intentionally excludes downloaded/trained model
weights and local datasets. The root `yolov8n.pt` is intentionally tracked; the
following additional assets remain local unless explicitly published separately:

- `models/thermal_landmarks_resnet18_best.pt`
- `models/thermal_landmarks_resnet18_aug_best.pt`
- `models/webcam_rgb_landmarks_resnet18.pt`
- `models/thermal_landmarks_resnet18_aug_best.onnx`, if exported
- `models/face_attrib_net.onnx`
- SF-TL54 images and source archives stored under `C:\Datasets`
- `data/processed/sftl_gray_manifest.jsonl`
- `data/webcam_rgb_adaptation/` frames and manifest
- `data/mlx90640_presence/` sensor captures and labels
- Recorded `demo/*.mp4` footage and generated evaluation reports/visuals.

Do not blindly use `git add -f` on these files. Keep private footage and
multi-gigabyte datasets out of the source repository. If model weights need
to be shared, publish versioned release assets or a dataset/model-storage
location with the appropriate permissions and licenses.

Two local preparation/training helpers used during the original SF-TL54
training (`tools/prepare_sftl_manifest.py` and
`tools/train_sftl_landmarks.py`) were not found in the current GitHub
main-branch tree during this audit. If these files still exist in the local
VS Code workspace and are needed to reproduce the original training from
scratch, review and commit them separately.

## 8. Validation and remaining work

Completed evidence:
- The baseline SF-TL54 checkpoint was trained and evaluated.
- The augmented SF-TL54 checkpoint was compared against the baseline on the
  held-out test set; augmented landmark metrics improved.
- The webcam pseudo-label adaptation completed training and produced a local
  checkpoint.
- The normal DMS previously passed 27 focused eye/alert tests at the baseline
  freeze point.

Not yet verified:
- Camo virtual-camera capture is not currently verified; one selected index
  returned blank frames.
- The new webcam EAR monitor has not been established as reliable.
- The MLX90640 source/capture/model have not been tested on the actual sensor.
- The MLX90640 model has no trained weights until sensor data is collected.
- No combined RGB + MLX90640 fusion has been implemented or validated.
- No automotive safety qualification is claimed.

Next hardware steps:
1. Connect the MLX90640 to the Raspberry Pi I²C bus and confirm address 0x33.
2. Run the sensor capture tool and collect balanced person-present / no-person
   frames in train and separate validation sessions.
3. Train the MLX90640 model on the RTX 4050 and copy the checkpoint to Pi.
4. Test presence false positives/false negatives in the installed cabin
   position.
5. Keep detailed eye/face monitoring on the SC0715 RGB camera and evaluate
   each modality independently before fusion.
