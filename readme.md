# cndcam_calibration_tool

A calibration tool for CNS GMSL stereo cameras. One program, `calib_studio`, takes you from
capturing a ChArUco board with the camera, through solving the stereo calibration and judging it
against QC gates, to writing the result into the camera module's EEPROM.

| Product | Model | Baseline | Board |
|---|---|---|---|
| L6 | CNS100 | 6 cm | `--board l6` (9x12, 90 mm squares) |
| L2 | CNS101 | 2 cm | `--board l2` (9x12, 30 mm squares) |

The sensor is the S5K3LU; images are centred crops of the sensor frame.

## Features

- **Capture (Calibration tab)**: detects ChArUco corners in the live left and right images.
  The frame is split into a 3x3 grid that shows how many views each cell has, and the windows of the
  other resolution modes are drawn over it. Every capture is checked on the spot, so bad views are
  filtered out as you go.
- **Calibration and QC**: solves the stereo calibration from the collected views and judges it
  PASS/FAIL against the QC gates: reprojection RMS, epipolar dy, measured depth error, coverage and
  pose diversity.
- **Make golden** does the following in one go:
  1. Solves the calibration from the whole capture session.
  2. Removes only the views judged REJECT and solves again.
  3. Derives every lower resolution mode and runs QC on each.
  4. Produces the file to be written to the EEPROM.
- **EEPROM write**: after you confirm, writes the calibration to the left module's EEPROM.
  It checks the module serial and backs up the current content first, then reads back what it wrote
  and compares.
- **Rectification check (Rectify tab)**: shows live rectification with a calibration file or with the
  module's EEPROM, and judges the rectification gate. SGBM depth can also be shown.
- **Command line**: the `offline`, `qc`, `golden`, `mode-add` and `eeprom` subcommands do the same
  work without a display.

### Sensor modes

The calibration is captured and solved at 2000x1500 (mode 1). The other modes are derived from that
solve and stored in the same calibration file.

| No. | Resolution | fps |
|---|---|---|
| 1 | 2000x1500 | 30 |
| 2 | 1920x1440 | 30 |
| 3 | 1920x1080 | 30 |
| 4 | 1280x960 | 60 |
| 5 | 1280x720 | 60 |
| 6 | 640x480 | 120 |

There are also two wide-read modes, `1920x1440_wide` and `1920x1080_wide`. The sensor delivers
2000x1500 and only the rectified output is produced at the smaller size.

## Documentation

| Document | Contents |
|---|---|
| [doc/CALIBRATION_GUIDE.md](doc/CALIBRATION_GUIDE.md) | Calibration guide: recalibration and manual calibration (capturing, reading the results, Make golden, writing to the EEPROM) |

## Requirements

| Item | Version / notes |
|---|---|
| OS | Ubuntu on x86_64 (host PC) or aarch64 (NVIDIA Jetson). The QC library is shipped prebuilt for these two architectures only |
| Compiler | GCC or Clang with C++17 |
| CMake | 3.16 or later |
| **OpenCV** | **4.10**, including the `aruco` module from opencv_contrib |
| **libcndcam SDK** | The CNS camera SDK, 0.9.2 or later recommended (earlier ones still build). Its headers and `libcndcam_rectify.so` are needed to build |
| **Nexell SW ISP** | With libcndcam 0.9.2 or later: the `libnexell-swisp` package (shipped with the SDK in `prebuilt/nexell_swisp/`). Needed on the Jetson for CNS cameras, and its headers to build |
| zlib | EEPROM write (when building against an SDK source tree) |
| OpenGL, GLFW | GUI. GLFW is downloaded at build time if it is not installed |
| Network | The first configure fetches Dear ImGui (v1.91.8) and GLFW (3.3.8) from GitHub. Without access, see [Building without network access](#building-without-network-access) |

### OpenCV must be 4.10

The SDK's `libcndcam_rectify.so` is linked against `libopencv_*.so.410`. Building this tool with any
other version (for example Ubuntu's 4.2 or JetPack's 4.8) loads two copies of OpenCV into one
process, so CMake stops unless it finds 4.10.

An example of building OpenCV 4.10 from source with `opencv_contrib`:

```bash
git clone -b 4.10.0 --depth 1 https://github.com/opencv/opencv.git
git clone -b 4.10.0 --depth 1 https://github.com/opencv/opencv_contrib.git
cmake -S opencv -B opencv/build -DCMAKE_BUILD_TYPE=Release \
      -DOPENCV_EXTRA_MODULES_PATH=$PWD/opencv_contrib/modules \
      -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build opencv/build -j$(nproc)
sudo cmake --install opencv/build
```

If OpenCV is installed somewhere other than `/usr/local`, tell CMake where when you configure this tool:

```bash
-DOpenCV_DIR=<opencv install prefix>/lib/cmake/opencv4
```

### libcndcam SDK

Camera access, rectification, the calibration file format and the EEPROM container all come from the
SDK's implementation. The headers and the `.so` files **must come from the same SDK**: if two versions
are mixed, the structure layouts disagree and the linker does not tell you.

| SDK component | Used for | Needed |
|---|---|---|
| Headers (`cndcam/*.hpp`) | everything | to build |
| `libcndcam_rectify.so` | rectification, reading and writing calibration files | to build and to run |
| `libcndcam_depthcam.so` | camera capture | to run (only when using a camera) |
| `libcndcam_calibstore.so` | EEPROM write | to build and to run (when building against an installed SDK) |
| Nexell SW ISP headers (`nexell/swisp/*.hpp`) | libcndcam 0.9.2 or later includes them from its headers | to build |

**With libcndcam 0.9.2 or later** the CNS cameras' ISP is the Nexell SW ISP:

- Install its package on the Jetson before building or running (`sudo apt install
  ./libnexell-swisp_<version>_arm64.deb` from the SDK's `prebuilt/nexell_swisp/`). It puts its
  headers in `/usr/include`, which an installed-SDK build finds by itself. Against an SDK source tree,
  CMake takes them from `<SDK>/prebuilt/nexell_swisp/include`.
- For calibration the tool opens the camera with the SDK's default ISP settings and changes only
  these: the auto exposure follows the GUI (off by default), luma and chroma noise reduction are off
  and sharpening is off, because they move the ChArUco corners. Lens shading, black level and colour
  come from the SW ISP's module profile.
- The configure output says which kind of SDK it found
  (`-- libcndcam: ISP 가 Nexell SW ISP 의 IspConfig 인 판 (0.9.2~)` for 0.9.2 or later).

`libcndcam_depthcam.so` is not linked; it is opened with `dlopen` at run time. Offline work such as
`offline` and `qc` therefore runs on a PC with no camera. It is looked for in this order:

1. The environment variable `CALIB_STUDIO_CNDCAM=<full path to the .so>`
2. `LD_LIBRARY_PATH` and the ldconfig cache
3. The directory of the executable, and `../lib` next to it
4. The directory found in the SDK at build time

## Building

There are two ways to point the build at the SDK. If both are given, `CNDCAM_SDK` wins.

### 1) Against an installed SDK (the default on the target board)

If the SDK is installed under `/usr/local`, nothing needs to be given. Headers are taken from
`/usr/local/include` and libraries from `/usr/local/lib`.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

If it is installed under another prefix, give it with `CNDCAM_PREFIX`:

```bash
cmake -S . -B build -DCNDCAM_PREFIX=/opt/cndcam
```

### 2) Against an SDK source tree

Point directly at a built libcndcam source tree. Headers are taken from `<SDK>/src/*/include` and the
`.so` files from `<SDK>/build`. In this case the EEPROM container is compiled from the SDK source, so
zlib is needed.

```bash
cmake -S . -B build -DCNDCAM_SDK=/path/to/libcndcam
# if the SDK build directory is not <SDK>/build
cmake -S . -B build -DCNDCAM_SDK=/path/to/libcndcam -DCNDCAM_SDK_BUILD=/path/to/libcndcam/build-release
```

### Build options

| Option | Default | Meaning |
|---|---|---|
| `CNDCAM_SDK` | (none) | Root of a built libcndcam source tree |
| `CNDCAM_SDK_BUILD` | `<CNDCAM_SDK>/build` | Build directory of that SDK |
| `CNDCAM_PREFIX` | `/usr/local` | Prefix of an installed SDK |
| `OpenCV_DIR` | (automatic) | `lib/cmake/opencv4` of OpenCV 4.10 |
| `CALIB_STUDIO_WITH_IMGUI` | `ON` | GUI. Turn it off for a command-line-only tool |
| `CALIB_STUDIO_WITH_CNDCAM` | `ON` | CNS camera capture |
| `CALIB_STUDIO_WITH_EEPROM` | `ON` | EEPROM write |

The configure output says which SDK and which features were picked up
(`-- libcndcam: ...`, `-- calib_studio: EEPROM ...`).

### Installing (optional)

```bash
sudo cmake --install build            # /usr/local by default
```

This installs `bin/calib_studio`, `lib/libcalirect.so`, `lib/libcalib_qc.so`, the libcalirect headers
and the CMake package files. Running straight from the build directory works as well.

The installed `calib_studio` finds its own libraries through `../lib`, and OpenCV and libcndcam in the
directories it was linked against (they are recorded in its RUNPATH). If you later move OpenCV 4.10 or
the SDK, add their `lib` directories to `/etc/ld.so.conf.d/` and run `sudo ldconfig`, or set
`LD_LIBRARY_PATH`.

### Building without network access

The GUI fetches Dear ImGui and, when it is not installed, GLFW at the first configure. On a machine
that cannot reach GitHub (for example a board whose clock is wrong, which makes TLS fail), point CMake
at local copies:

```bash
git clone -b v1.91.8 --depth 1 https://github.com/ocornut/imgui.git        # on a machine with access
cmake -S . -B build -DFETCHCONTENT_SOURCE_DIR_IMGUI=/path/to/imgui \
      -DFETCHCONTENT_SOURCE_DIR_GLFW=/path/to/glfw                          # only if GLFW is not installed
```

### Checking the build

```bash
./build/calib_studio --help
```

## Usage

### Calibrating with the GUI (recommended)

From the top of the repository, run the script for your product. The argument is the module serial.

```bash
./run_cap_l6.sh L6-006        # CNS100 (L6, 6 cm)
./run_cap_l2.sh L2F50-007     # CNS101 (L2, 2 cm)
```

The scripts open left `/dev/video101` and right `/dev/video100` at 2000x1500 and use the rational
distortion model. If left and right are swapped, add `--swap-lr`.

```mermaid
flowchart LR
    A["Capture<br/>about 40 pairs"] --> B["Make golden"]
    B -- PASS --> C["Write to EEPROM"]
    B -- FAIL --> A
```

1. Move the board evenly over the 3x3 cells of the frame while capturing.
   The target is 8 views in the centre cell and 4 in each other cell (40 in total).
   Vary the tilt and the distance; otherwise the pose diversity gate fails.
2. Each capture shows its QC result as GOOD / WARN / REJECT. REJECT views are taken out automatically.
3. Press **Make golden**. It solves, runs QC, removes REJECT views, derives the lower modes and runs QC
   on each. On the board this takes about 2 to 3 minutes.
4. On PASS, write the module EEPROM with **Write to EEPROM (left)...**. The confirmation dialog shows
   the module serial and the current content before anything is written.

A FAIL is one of the cases below; recapture as the message says.

- REJECT views are more than 10 % of all views.
- Removing the REJECT views would leave a cell with fewer than 3 views.

To continue an earlier session, add its views with
`--append-left '<dir>/left_*.png' --append-right '<dir>/right_*.png'`; see the calibration guide, 4.1.

### Checking rectification

```bash
UNIT=L6-006 YAML=result/<session>/golden/calib.yaml ./run_rect_l6.sh 1440
./run_rect_l6.sh 1440w        # capture at 2000x1500, rectify to 1920x1440
./build/calib_studio rectify --cndcam-model cns100   # no --yaml: the module EEPROM
```

### Command line

| Command | What it does |
|---|---|
| `calib_studio gui` | The GUI (the default with no arguments). `live` opens it on the Calibration tab, `rectify` on the Rectify tab |
| `calib_studio offline` | Solves a calibration from saved left/right image pairs |
| `calib_studio qc` | Runs QC on a calibration file. Exit code 0 = PASS, 1 = FAIL, 2 = error |
| `calib_studio golden` | Makes a golden from one capture session. Same as Make golden in the GUI |
| `calib_studio mode-add` | Derives another resolution mode from a solve and adds it to the same file |
| `calib_studio eeprom` | Module EEPROM: info, read, write, verify, erase |

Run a command with `--help`, or without its required arguments, to see its options. Examples:

```bash
# make a golden from a saved session
./build/calib_studio golden \
    --left 'result/<session>/captured_calib_img/left_*.png' \
    --right 'result/<session>/captured_calib_img/right_*.png' \
    --board l6 --serial L6-006 --sensor-mode 1 --out result/<session>/golden

# QC a calibration file (with images, epipolar and depth are checked as well)
./build/calib_studio qc --yaml result/<session>/golden/calib.yaml --board l6 \
    --left 'result/<session>/captured_calib_img/left_*.png' \
    --right 'result/<session>/captured_calib_img/right_*.png'

# EEPROM
./build/calib_studio eeprom info -l
./build/calib_studio eeprom write -l --yaml result/<session>/golden/calib_eeprom.yaml --force
./build/calib_studio eeprom verify -l --yaml result/<session>/golden/calib_eeprom.yaml
```

### Default QC gates

| Item | Threshold |
|---|---|
| `rms_stereo` | ≤ 0.40 px |
| `rms_left`, `rms_right` | ≤ 0.33 px |
| `epipolar_dy_median` | ≤ 0.27 px |
| `epipolar_dy_p95` | ≤ 0.75 px |
| `epipolar_edge_rms` | ≤ 0.60 px |
| `epipolar_edge_p95` | ≤ 0.90 px |
| `depth_error_max_pct` | ≤ 1.3 % |
| `coverage_left`, `coverage_right` | ≥ 0.85 |
| `pose_diversity_deg` | ≥ 45° |

The thresholds can be changed with options of the `qc` command. A verdict reached with thresholds other
than the defaults says so in the QC report and in the calibration file's `qc_tool`.

## Result directory

When capturing starts, the GUI creates `result/result_<date>_<time>/` with the following inside.

| Path | Contents |
|---|---|
| `captured_calib_img/` | Captured left/right images, per-capture QC log (`capture_qc_log.csv`) |
| `captured_calib_img/rejected/` | Views that were filtered out and why (`reject_log.csv`) |
| `calib_result/` | The calibration file solved by Calibrate |
| `qc_result/` | QC report, per-view audit (`view_audit_report.csv`), preview images |
| `golden/` | Make golden output: `calib.yaml` (all modes), `calib_eeprom.yaml` (for the EEPROM), `qc_report.txt`, `qc_report_all.txt`, `view_audit.csv`, `adopted_left.txt` / `adopted_right.txt` |
| `eeprom_backup/` | EEPROM content from before a write |

## Other files

| Path | Contents |
|---|---|
| `resources/boards/baseline_6cm_A0/` | ChArUco board for L6 (A0, PDF) |
| `resources/boards/baseline_2cm_A3/` | ChArUco board for L2 (A3, PDF) |
| `tools/gen_charuco_boards.py` | Generates ChArUco board PDF/PNG (python3, opencv-contrib-python, numpy, Pillow) |
| `tools/calibfile.py` | Python module that reads a calibration file and expands its modes |
| `src/libcalirect/` | ChArUco detection and stereo calibration library (`libcalirect.so`) |
| `prebuilt/qc/<arch>/libcalib_qc.so` | QC library, prebuilt for `x86_64` and `aarch64`. Its API is `src/calib_qc.hpp` and `src/depth_check.hpp` |

Settings are kept in `~/.config/cndcam_calibration_tool/calib_studio.ini` (the module serial is not kept).

## License

Proprietary. See [LICENSE](LICENSE).
