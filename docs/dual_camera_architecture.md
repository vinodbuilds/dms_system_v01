# Dual RGB, MLX90640 Thermal Array, and Driver Monitoring Architecture

## Hardware target

The thermal hardware listed in the project sensor specification is the
**MLX90640 55° breakout**. This is a 32×24 array of calibrated temperature
measurements (768 pixels) read over I²C. It is not a conventional thermal
video camera and it does not contain enough spatial detail for facial
landmarks, eye contours, yawning geometry, or head pose.

The Raspberry Pi Global Shutter Camera (SC0715) remains the primary detailed
face/eye camera. The MLX90640 is a separate low-resolution thermal channel for
coarse person-presence and temperature-pattern experiments.

## Repository branch state

The RGB baseline documentation, thermal experiments, and integrated preview
code are all included in the single maintained branch, `main`. Earlier branch
names are historical development labels, not active remote branches.

The runtime integration refers to acquisition and preview coordination, not
validated RGB/thermal inference fusion. The thermal UI acquires/displays the
32×24 temperature array while RGB remains the detailed driver monitor.

## MLX90640-specific implementation

The MLX90640 path is separate from the previously prototyped SF-TL54 landmark
network. It does not resize a 32×24 map and pretend it contains facial detail.

- `src/thermal/mlx90640_source.py`: reads calibrated per-pixel Celsius
  temperatures from the MLX90640 over Raspberry Pi I²C using Adafruit's
  CircuitPython driver.
- `tools/run_mlx90640_capture.py`: live 32×24 thermal map preview and
  labelled data capture. Press P for person present, N for no person, Q to quit.
- `tools/mlx90640_presence_model.py`: small CNN expecting exactly
  `[N, 1, 24, 32]`.
- `tools/train_mlx90640_presence.py`: trains a binary person-presence model
  from MLX90640 Celsius frames and saves a local checkpoint.
- `tools/run_mlx90640_presence.py`: runs the trained model on the actual
  MLX90640 I²C sensor.
- `requirements-mlx90640.txt`: Raspberry Pi sensor dependencies.

The initial model task is coarse **person present / no person** classification
within the sensor's fixed field of view. It is not an eye-closure, drowsiness,
sleep, breathing, or facial-landmark model.

## Raspberry Pi sensor setup

1. Enable I²C using `sudo raspi-config` → Interface Options → I2C.
2. Wire the breakout's power, ground, SDA and SCL according to the exact
   breakout pinout. Use the correct logic voltage.
3. Install the sensor dependencies:
   `python3 -m pip install -r requirements-mlx90640.txt`.
4. Check the common MLX90640 address:
   `i2cdetect -y 1` (normally 0x33).
5. Capture the training session:
   `python tools/run_mlx90640_capture.py --split train`.
   Press P while a person is in the intended sensor field of view and N when
   it is empty. Collect balanced examples, with the sensor fixed in its final
   mounting position.
6. Stop and begin a separate validation session:
   `python tools/run_mlx90640_capture.py --split val`.
7. Copy the `data/mlx90640_presence/` folder to a PyTorch training machine.

## Train and deploy the MLX90640 model

Train on a PyTorch machine (the laptop GPU can be used):

`python tools/train_mlx90640_presence.py --epochs 30`

The checkpoint is saved locally at
`models/mlx90640_presence_v1.pt` (not committed to GitHub). Copy the trained
checkpoint back to the Raspberry Pi and run:

`python tools/run_mlx90640_presence.py`

The model uses CPU inference on Raspberry Pi and consumes the original
24×32 temperature array. Colour maps are display-only and must never be fed
into model inference.

## Dataset and validation requirements

Capture in the final physical mounting position. Collect both classes across
different cabin temperatures, driver positions, clothing, and lighting/HVAC
conditions. Keep validation recordings from a separate session. The current
trainer requires at least 40 train and 20 validation frames per class; this is
only a minimum software gate, not enough evidence for deployment.

This is an experimental presence model, not a safety-rated occupant or driver
monitor. Measure false positives and false negatives on additional sessions
and people before integration.

## Existing higher-resolution thermal prototype

The older `src/thermal/onnx_driver_model.py` and
`src/thermal/driver_monitor.py` expect a separate higher-resolution,
single-channel thermal model returning five face/eye/head-pose values. That
legacy interface is **not compatible with the MLX90640 model** and must not be
used for the MLX90640 path. No eye or head-pose capability is claimed for the
MLX90640.

## RGB camera integration

The Raspberry Pi Global Shutter camera remains the detailed visible-light
branch for face landmarks, eye closure, head pose and phone detection. The
RGB and MLX90640 branches should report their own confidence/status fields;
only fuse their outputs after independent validation on the installed hardware.

## Project qualification

This repository is a research prototype, not an automotive-qualified safety
system. Validate camera placement, sensor timing, dropped frames, changing
cabin temperature, sunlight, reflections, seat positions and multiple people.


## DMS interface camera selector

The existing OpenCV DMS preview in `src/demo_recorder.py` provides clickable
`NORMAL RGB`, `THERMAL`, and `BOTH` controls. The RGB driver-monitoring pipeline
continues to run in all three display modes. Thermal initialization is lazy:
it is attempted only when the user selects `THERMAL` or `BOTH`. In `BOTH` mode,
the RGB DMS preview and raw MLX90640 temperature map are displayed side by
side. If the sensor is missing or unavailable, the thermal panel shows the
error while RGB monitoring continues. The thermal panel is a raw 32×24
visualization; it does not claim to detect drowsiness, eyes, or yawning.

## Dual-camera runtime integration

The integrated runtime in `main` runs the existing RGB `DriverMonitor`
continuously and can poll the MLX90640 channel alongside it.
The thermal channel is opt-in in `config/drowsiness.toml`:

```toml
[thermal]
enabled = false
refresh_hz = 2
poll_seconds = 0.5
```

Keep `enabled = false` while only the RGB camera is installed. After the
MLX90640 is wired and its dependencies are installed, set it to `true`.
If the sensor cannot initialize or later fails, RGB monitoring continues and
the latest state reports the thermal channel as unavailable/error.

The current integration reports thermal sensor health, frame age, and measured
temperature range. It deliberately reports `thermal_presence_status =
"unclassified"`: the repository does not yet contain a trained, validated
MLX90640 presence checkpoint or collected dataset. Raw temperature values are
not treated as proof that a person is present. The RGB monitor remains the
source of eye, yawn, head-pose, and phone-related states.

This is an acquisition/integration scaffold, not completed sensor fusion.
Before enabling a thermal presence decision, collect the sensor dataset in the
final mounting position, train and validate the presence model on separate
sessions, then add confidence-aware fusion tests. The code is already in
`main`; that does not mean the thermal hardware or sensor-fusion behavior has
been validated.
