# Changelog

All notable changes to cndcam_calibration_tool are recorded in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Each version matches the `release_X.Y.Z` tag
it was built from.

<!--
How to write an entry:
- One line per change a user can notice, not one per commit.
- Sections in this order, and only the sections that have entries:
  Added, Changed, Deprecated, Removed, Fixed, Security.
- Put **BREAKING:** at the start of a line when existing code, configuration or usage has to change.
- Name the component or mode the change applies to (GUI, CLI, Capture, Calibrate, QC, Make golden,
  Rectify, EEPROM, Build, libcndcam, Docs).
- Under "Requires", list the versions of the separately shipped packages this release needs.
- Keep internal development notes and references to non-public material out of this file.
-->

## [0.9.2] - 2026-11-20

**Requires:** OpenCV 4.10 (with `aruco`), `libcndcam` SDK (0.9.2 or later recommended; with 0.9.2+,
Nexell SW ISP `libnexell-swisp` 0.9.x on Jetson).

### Added

- CLI: log level control with `--log-level <trace|debug|info|warn|error|off>` on every command
  (default `info`), or via `CALIB_STUDIO_LOG_LEVEL` and `CNDCAM_LOG_LEVEL` (in that order; the
  command-line option wins over the environment).

### Changed

- libcndcam: works with libcndcam 0.9.2. The CNS cameras' ISP settings now go through
  `StereoOpenParams::isp` (the Nexell SW ISP's `IspConfig`). The camera opens with the SDK's default
  ISP settings, with auto exposure as set in the GUI (off by default) and noise reduction and
  sharpening off. Lens shading, black level and colour come from the SW ISP module profile. SDKs
  before 0.9.2 still build.
- Build: building against libcndcam 0.9.2 or later needs the Nexell SW ISP headers, from the
  installed `libnexell-swisp` package or from `prebuilt/nexell_swisp/include` in an SDK source tree
  (added by CMake automatically).
- Capture: `--save-raw` requests the CFA planes through `IspConfig::want_raw` on libcndcam 0.9.2 or
  later.
- libcndcam: camera access goes through `openDevice()` and `grabFrame()` and reports `Status` codes
  (timeout, disconnected, invalid parameter, backend error) instead of a plain failure.
- CLI, GUI: calibration files are loaded and saved through `Status` / `Result` helpers; the existing
  interfaces keep working.
- CLI: terminal messages are written through the libcndcam log macros, so the log level applies to
  them.

### Fixed

- Capture (BOARD NOW): set the distance target by the board's share of the frame height
  (40-57 % at 2000x1500, about 0.90-1.29 m for L6 and 0.30-0.43 m for L2) instead of a fixed
  L2-only range.
- Rectify: keep the default recalibration storage format at fold into R2 (format 1) when switching
  from a calibration file to the module EEPROM via the EEPROM button.
- CLI: update the first line of `calib_studio --help` to state that it uses the `libcndcam` SDK
  instead of claiming to be SDK-independent.
- QC: guard against a null `outLeft` pointer in `ensureCached()`.

## [0.9.0] - 2026-11-06

**Requires:** OpenCV 4.10 (with `aruco`), `libcndcam` SDK.

First release.

### Added

- Capture (Calibration tab): live ChArUco detection on both cameras, a 3x3 capture plan
  (4/4/4, 4/8/4, 4/4/4 views), the windows of the lower resolution modes, and a QC verdict on every
  capture (PRECHECK / GOOD / WARN / REJECT); REJECT views are moved to `rejected/`.
- Capture (BOARD NOW): hints for the board's share of the frame height with a 40-57 % target at
  2000x1500, and after 8 views the matching distance for the board in use (about 0.90-1.29 m for the
  L6 board, 0.30-0.43 m for the L2 board), tilt, distance span and bands, sharpness against the capture
  QC limits, and the radius where the rational distortion model folds.
- Capture: continuing an earlier session with `--append-left` / `--append-right` loads its views
  before capturing; Calibrate and Make golden solve both together.
- Calibrate & QC: QC gates (`rms_stereo` ≤ 0.40 px, `rms_left/right` ≤ 0.33 px,
  `epipolar_dy_median` ≤ 0.27 px, `epipolar_dy_p95` ≤ 0.75 px, `epipolar_edge_rms` ≤ 0.60 px,
  `epipolar_edge_p95` ≤ 0.90 px, `depth_error_max_pct` ≤ 1.3 %, coverage ≥ 0.85, pose diversity ≥ 45°).
  Thresholds other than the defaults are recorded in the report and in the file's `qc_tool`.
- Make golden (GUI and `calib_studio golden`): solves the session, removes REJECT views (up to
  10 %, keeping at least 3 views per 3x3 cell), derives every sensor mode (1920x1440, 1920x1080,
  1280x960, 1280x720, 640x480, 1920x1440_wide, 1920x1080_wide) and runs QC on each, and writes
  `calib.yaml` and `calib_eeprom.yaml`.
- EEPROM: writes the left module's calibration (GUI after Make golden, `calib_studio eeprom write`,
  or `golden --write-eeprom`), checking the module serial, backing up the current content, writing
  and reading back. `calib_studio eeprom` also has `info`, `read`, `verify` and `erase`.
- Rectify tab: live rectification from a calibration file or the module EEPROM, the rectification
  gate, epipolar guide lines, SGBM depth, rectified and raw pair capture, and wide-read modes.
- Recalibration: measures the row offset on a textured scene on top of the stored calibration,
  corrects pitch, roll and vertical scale, checks the correction with a ChArUco board (board QC), and
  stores it in the EEPROM (folded into R2, format 1) or beside a file (correction block, format 2).
- CLI: `offline`, `qc`, `golden`, `mode-add`, `eeprom`; every command takes `--help`.
- Build: supports an installed libcndcam SDK (`CNDCAM_PREFIX`, default `/usr/local`) or an SDK source
  tree (`CNDCAM_SDK`), with OpenCV 4.10 and opencv_contrib's `aruco`. The QC judgement ships as a
  prebuilt library (`prebuilt/qc/<arch>/libcalib_qc.so`) for x86_64 and aarch64.
- Docs: `readme.md` (requirements, build, usage) and `doc/CALIBRATION_GUIDE.md`
  (recalibration, manual calibration, reading the QC report, Make golden, EEPROM).

<!--
Compare links. The repository is not public, so leave them out of a copy that goes to customers.

[0.9.2]: https://github.com/CoasiaNexell/cndcam_calibration_tool/compare/release_0.9.0...release_0.9.2
[0.9.0]: https://github.com/CoasiaNexell/cndcam_calibration_tool/releases/tag/release_0.9.0
-->
