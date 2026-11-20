# Calibration Guide

This guide explains how to correct the calibration of a CNS GMSL stereo camera (CNS100 / L6,
CNS101 / L2) in the field. For building and installing, see [readme.md](../readme.md) at the top of
the repository.

## 1. Starting point

Camera modules are calibrated at the factory and ship with the result stored in the **module
EEPROM**. When no separate file is given, the SDK and this tool rectify with the calibration in the
EEPROM.

Mounting, transport, shocks and temperature changes move the mechanics **slightly** away from the
factory state. Typically the right camera turns by a few hundredths to a few tenths of a degree
relative to the left. The rows of the rectified left and right images then stop lining up and the
depth quality drops, which is hard to see in the images themselves.

This guide corrects that in two stages.

```mermaid
flowchart TD
    A["Rectification with the EEPROM<br/>calibration is off"] --> B["Chapter 2: Recalibration<br/>no board, tens of seconds<br/>stores a small correction on top of the EEPROM calibration"]
    B --> C{"Correction accepted<br/>and board QC PASS?"}
    C -- yes --> D["Save, done"]
    C -- "no (conditions in chapter 3)" --> E["Chapter 4: Manual calibration<br/>ChArUco board"]
    E --> F["Capture → solve and QC → Make golden → EEPROM"]
```

**Always try recalibration first.** It needs no board, finishes quickly, and fixes only what moved:
the lens model measured at the factory (focal length, principal point, distortion) and the baseline
stay as they are.

---

## 2. Recalibration: correcting on top of the EEPROM calibration

### 2.1 How it works

Recalibration looks at an ordinary scene with texture and measures how many rows the same point is
off between the rectified left and right images. Depending on the shape of that offset, it corrects
the right camera's rectification in three ways.

| Correction | What it looks like in the image |
|---|---|
| pitch | the whole image is off up or down by the same amount |
| roll | the offset grows across the image (a tilt) |
| vscale | the offset grows down the image (a vertical scale difference) |

The calibration itself (lens model, baseline, the left/right pose as measured) is not changed. One
correction applies to every resolution mode.

```mermaid
flowchart LR
    subgraph EEPROM["EEPROM calibration (unchanged)"]
        K["Lens model<br/>focal length, principal point, distortion"]
        T["Baseline, left/right pose"]
    end
    M["Row offset<br/>measured in the scene"] --> C["Correction<br/>pitch · roll · vscale"]
    EEPROM --> R["Rectification"]
    C --> R
    R --> O["Rectified images<br/>of every resolution mode"]
```

### 2.2 Preparation

- Fix the camera so it **does not move**. If it shakes while measuring, the measurement is wrong.
- Point it at a **still scene with plenty of texture**.
  - Good: bookshelves, a workbench with tools, a wall with posters, an office view — varied texture at
    several distances.
  - Bad: a blank wall, the sky, repeating patterns (tiles, blinds, grid ceilings), moving objects.
- The texture should cover **the whole frame**. If the features do not span at least 30 % of the
  width and height, roll and vscale are not estimated and only pitch is corrected.

### 2.3 Running it

Open the Rectify tab with the module EEPROM calibration (without `--yaml`, the EEPROM is read).

```bash
./build/calib_studio rectify --cndcam-model cns100 --cndcam-sensor-mode 1440   # L6
./build/calib_studio rectify --cndcam-model cns101 --cndcam-sensor-mode 1440   # L2
```

In the GUI you can also choose **Module EEPROM** under **RECTIFY** in Settings, or press the
**EEPROM** button in the right-hand panel. **CALIBRATION** at the top of the panel shows what the
images are rectified with; check that it is the EEPROM.

1. **RECTIFICATION GATE** shows the current row offset (p95). Note it as the value before correction.
2. Press **Recalibrate [R]**.
   - **Measuring...**: measures the offset on 10 rectified pairs and computes a correction.
   - **Checking...**: applies the correction and measures 10 more pairs to confirm it.
   - The correction is kept **only if the offset (median |dy|) went down**. Otherwise rectification
     goes back to what it was.
   - If the scene is poor and the pairs are not collected within 40 seconds, it answers with what it has.
3. The result appears in the panel. Switch it on and off with **Correction: ON / OFF [T]** and compare
   the RECTIFICATION GATE figures and the **Epipolar guides [G]** lines.
4. (Recommended) Check with **board QC**; see 2.4.
5. Save with **Save to calibration**. A correction that is not saved is gone when the program closes.

```mermaid
flowchart TD
    S["Recalibrate [R]"] --> M["Measuring<br/>offset on 10 rectified pairs, compute correction"]
    M --> C["Checking<br/>apply it, measure 10 more pairs"]
    C --> D{"Did median |dy|<br/>go down?"}
    D -- no --> X["Drop the correction<br/>back to the original rectification"]
    D -- yes --> K["Keep the correction (ON)"]
    K --> T["Compare with Correction ON/OFF [T]"]
    T --> B["Board QC (recommended, 2.4)"]
    B --> V["Save to calibration"]
    T -. optional .-> V
```

![Rectify tab after Recalibrate](img/gui_recalibrate.jpg)

*The Rectify tab after **Recalibrate** on an L6 module. On the right, from the top: **CALIBRATION** (rectifying with
the module EEPROM: serial, fx, baseline), **RECTIFICATION GATE** (the row offset measured on the scene),
**RECALIBRATION** (the correction found: row error before → after, pitch, roll, vscale), **Correction: ON [T]**,
the board QC buttons, the storage choice and **Save to calibration**. The guide lines across both images are
rows that should meet the same scene points.*

The terminal logs it in this form (the tool's terminal messages are in Korean; numbers are examples):

```
[calib_studio rectify] 리캘리브레이션 측정: 1834/2210 매칭, |dy| 중앙값 0.912 px, rms 1.150 px
  찾은 보정: pitch +0.512 px (+0.0234 deg)  roll ...
[calib_studio rectify] 리캘리브레이션 적용: |dy| 중앙값 0.912 -> 0.270 px
[calib_studio rectify] 리캘리브레이션 저장 (R2, format 1): module EEPROM (left); previous content in ...
```

| Line | Meaning |
|---|---|
| `리캘리브레이션 측정` | measurement: matches used / found, median and rms of \|dy\|, and the correction found |
| `리캘리브레이션 적용` | applied: median \|dy\| before → after |
| `리캘리브레이션 저장` | saved: storage format and where it went |

The row-offset verdict on screen is indicative, measured on **scene features**. It is not the factory
QC, which measures on board corners.

### 2.4 Board QC (recommended)

Recalibration only looks at row offsets. A turn of the right camera **about the vertical axis (yaw)**
shows not in the rows but **in depth (distance)** only, so recalibration can neither see nor fix it.
Board QC checks the depth with a ChArUco board before the correction is saved.

```mermaid
flowchart LR
    P["pitch · roll · vscale<br/>drift"] --> RW["left/right rows<br/>stop lining up"] --> RC["recalibration<br/>sees and fixes it"]
    Y["yaw drift<br/>baseline change"] --> DS["disparity grows or shrinks<br/>(rows still line up)"] --> BQ["shows only as depth error<br/>→ check with board QC"]
```

1. With the correction **ON**, put the board in view and press **Board pair [B]**.
   Move the board over several places in the frame (edges included) and several distances, **10 pairs
   or more**. Handle the board as described in 4.1.
2. Press **Run board QC**. It judges the rectification items and the depth error
   (`depth_error_max_pct`) with the same gates as the factory QC.
3. On PASS, save. The mode's QC record (`qc`) is then replaced by this verdict.
   Saved without board QC, the QC record stays as it was before the correction.

### 2.5 How it is stored

| Destination | Default | What happens |
|---|---|---|
| Module EEPROM | **fold into R2 (format 1)** | The correction is multiplied into the calibration's rotation. Any SDK version can read it |
| Calibration file | **correction block (format 2)** | The original values stay and a correction block is added; removing the block restores them. Written next to the original as `<original name>_recal_<time>.yaml` |

```mermaid
flowchart TD
    A["Save to calibration"] --> B{"Where did the calibration<br/>being rectified come from?"}
    B -- module EEPROM --> C["Read the EEPROM, check it holds<br/>the calibration being rectified"]
    C --> D["Back up current content<br/>eeprom_backup_time.yaml"]
    D --> E["Write with the correction folded into R2 (format 1)"]
    E --> F["Read back and compare"]
    B -- calibration file --> G["Add a correction block, write<br/>name_recal_time.yaml (format 2)"]
    F --> H["Reload what was saved and rectify with it"]
    G --> H
```

- **Check the storage choice above Save to calibration before saving.** For the module EEPROM choose
  **fold into R2 (format 1)**: a reader with an older libcndcam rejects a format 2 document entirely.
- Before writing the EEPROM, its current content is saved as `eeprom_backup_<time>.yaml` in the save
  folder; after writing, it is read back and compared.
- If the EEPROM holds a different calibration from the one being rectified with, the save is refused.
- After saving, the tool reloads what it saved. A further recalibration is measured against that.

---

## 3. When recalibration is not enough

In the cases below recalibration cannot fix the camera. Go on to **manual calibration in chapter 4**.

| Condition | How you can tell | Why |
|---|---|---|
| Correction too large | On save: *"the change is too large to be drift (limit 3 deg, 5 %)"* | A change over 3° of pitch or roll, or 5 % of vertical scale, is treated as a changed rig, not drift |
| Row offset too large | The measurement fails or finds almost no matches | Matches are searched about 12 px up and down; a larger offset is not found |
| Correction does not help, repeatedly, while the gate fails | *"the correction did not help"* every time, and RECTIFICATION GATE above its limit | The message means only that the row offset (median \|dy\|) did not go down with the correction applied; any decrease, however small, keeps it. It also appears when there is nothing to correct (the rig is already aligned and the two measurements differ by noise) or when the scene is poor, so on its own it is not a reason to recalibrate. If the gate is within its limit, keep using the calibration. If the gate fails and the message repeats on a good scene, the offset is not a pitch, roll or vertical-scale drift |
| Depth is wrong | Board QC fails `depth_error_max_pct` | Yaw or the baseline has changed; recalibration cannot fix that |
| Gate still fails after correction | Board QC fails `epipolar_*` | What is left is not a shape the correction can fix |
| Optics changed | Lens replaced, focus adjusted, module replaced, bracket reassembled, heavy shock | Focal length, principal point or distortion may have changed; recalibration does not touch them |
| EEPROM empty or damaged | The Rectify tab cannot read the EEPROM | There is nothing to correct against |

---

## 4. Manual calibration

Capture the ChArUco board at many places, poses and distances, and solve the calibration from
scratch. The overall flow:

```mermaid
flowchart TD
    A["Preparation (4.0)<br/>board, environment, launch"] --> B["Capture about 40 pairs (4.1)"]
    B --> C["Calibrate & run QC"]
    C --> D["Read the terminal log (4.2)"]
    D -- "PASS or FAIL" --> E["Make golden (4.3)"]
    E -- PASS --> F["Write to EEPROM"]
    F --> G["Check in the Rectify tab"]
    E -- FAIL --> H["Recapture as the message says"]
    H --> B
```

### 4.0 Preparation

**Board specification**

Each product has its own ChArUco board. The two boards differ only in square size.

| Product | Squares (X x Y) | Square side | Marker side | ArUco dictionary | Board size | Paper |
|---|---|---|---|---|---|---|
| L6 (CNS100, 6 cm) | 9 x 12 | 90 mm | 67 mm | DICT_5X5_250 | 810 x 1080 mm | A0 |
| L2 (CNS101, 2 cm) | 9 x 12 | 30 mm | 22.233 mm | DICT_5X5_250 | 270 x 360 mm | A3 |

- Marker IDs start at 0 (ID offset 0).
- The pattern is the OpenCV 4.6+ layout (the tool's default, `--modern-pattern`).

**Files to print**

| Product | File |
|---|---|
| L6 | `resources/boards/baseline_6cm_A0/charuco_board_offset_00_600dpi.pdf` |
| L2 | `resources/boards/baseline_2cm_A3/charuco_board_offset_00.pdf` |

<p>
<img src="img/board_l6.png" width="300" alt="L6 board, 9x12, 90 mm squares">
<img src="img/board_l2.png" width="300" alt="L2 board, 9x12, 30 mm squares">
</p>

*Left: the L6 board (A0). Right: the L2 board (A3). The layout is the same; only the size differs.*

- The `offset_54` and `offset_108` files in the same folders are boards whose marker IDs start at 54
  and 108. This tool does not use them.
- `charuco_board_offset_*.png`, `charuco_board.pdf` and `noise_A0_from_A3/` directly under
  `resources/boards/` are not product boards.

**Generating a board**

`tools/gen_charuco_boards.py` reproduces the same boards. It needs python3, opencv-contrib-python,
numpy and Pillow.

```bash
# L6
python3 tools/gen_charuco_boards.py --squares-x 9 --squares-y 12 \
    --square-mm 90 --marker-mm 67 --dict DICT_5X5_250 --paper A0 --offsets 0
# L2
python3 tools/gen_charuco_boards.py --squares-x 9 --squares-y 12 \
    --square-mm 30 --marker-mm 22.233 --dict DICT_5X5_250 --paper A3 --offsets 0
```

- The output goes to `resources/boards/charuco_board_offset_00.pdf` and
  `resources/boards/charuco_board.pdf`, overwriting files of the same name.
- `--dpi` (default 600) sets the resolution, and `--formats pdf png` also writes a PNG.
- The paper must be large enough for the board (choose from A0 to A4).

**Printing and mounting**

- Print at **100 % (actual size)**. "Fit to page" changes the square size.
- The board must be **flat**. Mount it on foam board or an aluminium plate with no bends or bubbles.
- Gloss reflects the lights and breaks corner detection. Use matte paper.
- After printing, **measure the square size**. Measuring several squares (for example all 9 across)
  and dividing by their number is more accurate than measuring one.

**Giving the board size to the tool**

If the board size is wrong, the calibration still solves and may even pass QC, but **the baseline and
the depth are wrong by the same ratio**: a square printed 1 % large but given as nominal makes
distances 1 % off. If the measured size differs from the specification, **give the tool the measured
size**.

On the command line, `--board` sets the specification in one go; size options given **after** it
override it. Sizes are in **metres**.

```bash
# nominal size
./run_cap_l6.sh L6-006                       # the script passes --board l6

# measured square 89.8 mm: scale the marker by the same ratio (67 x 89.8 / 90 = 66.85 mm)
./run_cap_l6.sh L6-006 --square-length 0.0898 --marker-length 0.06685
```

| Option | Meaning |
|---|---|
| `--board l6\|l2` | product board specification (squares, square and marker size, dictionary) |
| `--squares-x`, `--squares-y` | number of squares across and down |
| `--square-length <m>` | square side, metres |
| `--marker-length <m>` | marker side, metres |
| `--dict <name>` | ArUco dictionary |

In the GUI, set it under **BOARD** in **Settings**.

![Settings tab, MODULE and BOARD](img/gui_settings_board.jpg)

- **Use the L6 board (90 mm)** / **Use the L2 board (30 mm)**: fills in the specification for the camera model.
- **Square (mm)**, **Marker (mm)**: the measured sizes, in **millimetres**.
- **Squares X / Y**, **Dictionary**: number of squares and dictionary.

The board settings cannot be changed while views are collected. Set them before you start capturing.

The `offline`, `qc` and `golden` commands take the same board options. If you captured with measured
sizes, give these commands the same values, for example
`golden --board l6 --square-length 0.0898 --marker-length 0.06685 ...`.

**Check the baseline after solving.** QC cannot tell a wrong board size: every distance it measures
uses the same board, so all items can PASS with the baseline off by the board's ratio. Compare the
baseline in the result (`기선` in the terminal, `baseline` in the Rectify tab) with the product:
about **60 mm for L6** and **20 mm for L2**. A baseline three times too large, for example, means the
L2 board (30 mm squares) was used while the tool was told the L6 board (90 mm).

**Using the other product's board.** Any ChArUco board works as long as the tool is given its real
size. The L2 board calibrates an L6 module correctly with `--board l2` (or Square 30 mm in Settings):
the lens model and the left/right pose come out the same, and the baseline comes out right. The
recommended distance then follows the smaller board (about 0.30–0.43 m), so the depth check covers
only that range, not the farther distances an L6 module is used at.

**Environment**

- Even, bright lighting with no shadows or reflections on the board.
- Either move the board in front of a fixed camera, or fix the board (for example on a wall or a monitor)
  and move the camera. Both give the same result; what matters is where the board lands in the frame and
  at what angle and distance. The example frames below were taken with the board fixed and the camera moved.
- Keep the board still at the moment of capture. **sharpness** on screen is shown relative to the
  median of the views captured so far, with the same limits the capture verdict uses: green at 0.55
  or more, yellow with "blurred - it will be a WARN" below 0.55, red with "too blurred - it will be
  rejected" below 0.35.

**Launching**

```bash
./run_cap_l6.sh <module serial>     # e.g. ./run_cap_l6.sh L6-006
./run_cap_l2.sh <module serial>     # e.g. ./run_cap_l2.sh L2F50-007
```

The camera opens at 2000x1500 (sensor mode 1). The other resolution modes are derived from this
result, so **capture at 2000x1500**. The module serial is written into the calibration file and the
EEPROM; without it, nothing is saved.

### 4.1 Capturing

#### Reading the screen

![Calibration tab, annotated](img/gui_calibration.jpg)

| No. | Display | Meaning |
|---|---|---|
| 1 | **Tabs** | Calibration (F1), Rectify (F2), Settings (F3) |
| 2 | **Resolution** | Sensor mode the camera is opened in. Capture at 2000x1500 (mode 1) |
| 3 | **Previews** | Left and right images with detected corners (green). **Mode windows** draws where 1920x1440, 1920x1080, 1280x960 and 640x480 read the sensor; **3x3 grid** draws the nine cells of the capture plan, and the cell holding the most corners right now is outlined |
| 4 | **MODULE** | The module serial. Nothing is saved without it |
| 5 | **CAPTURE PROGRESS** | Views captured and the session folder |
| 6 | **Mode windows / 3x3 grid** | Turn the overlays in 3 on and off |
| 7 | **IMAGE COVERAGE** | Coverage of the frame by corners (left, right) and the plan per cell: `GOOD / captured / target` |
| 8 | **Corner map** | Where the corners collected so far lie in the left image |
| 9 | **BOARD NOW** | The board you are holding: share of the frame height, distance and tilt (after 8 views), sharpness. distance span, evenness and bands appear here too |
| 10 | **STATUS** | The verdict of the last capture (PRECHECK / GOOD / WARN / REJECT) and other messages |

On the image, an **ellipse (r x.xxx)** marks the radius where the distortion model folds; see "Corner views
and distortion folding" below.

Distance, tilt and the fold ellipse appear **after 8 views**: the first 8 are used to solve a
reference calibration that these are computed from.

#### Target per cell: 40 views

| | Left | Centre | Right |
|---|:---:|:---:|:---:|
| **Top** | 4 | 4 | 4 |
| **Middle** | 4 | **8** | 4 |
| **Bottom** | 4 | 4 | 4 |

![Capture order on the 3x3 grid](img/capture_grid.jpg)

*Real frames from one session, one per cell. The yellow box is the cell the board centre falls in; the number is
the recommended order.*

**Capture in this order:**

1. **Centre** (1). Start here: the first 8 views solve the reference calibration that the later verdicts use.
2. **Top, right, bottom, left** (2–5). Move the board centre into each edge cell.
3. **Corners** (6–9). Push the board into each corner of the frame (see "Corner views and distortion folding").
4. **Repeat the round** with a different tilt direction and distance each time, until every cell reaches its
   target (GOOD views) in IMAGE COVERAGE.

- A view counts for the cell its board centre is in. Only views judged **GOOD** count toward the target.
- The centre cell gets twice as many because small modes such as 640x480 read almost only the centre
  cell; the pose diversity of those modes rests on the centre views alone.
- Turn on **Mode windows** and check that each mode's window also receives the board at several
  places and poses.

#### Pose (angle) diversity

- Tilt the board **20–50°** to the camera. **tilt** turns green in that range.
  - With only near-frontal views (0°), the focal length is poorly determined.
  - Beyond 50° the board foreshortens and corner detection breaks down.
![Tilt directions](img/tilt_directions.jpg)

- **Change the tilt direction** between views: left, right, up, down and the four diagonals. With 4
  views in a cell, give each a different direction.
- Mix in views with the board rotated about the optical axis (landscape, portrait, slanted).
- QC's `pose_diversity_deg` must be **45° or more** to pass.

#### Distance diversity

- Centre on the distance where the board's corners span **40–57 %** of the frame height, and capture
  both nearer and farther. **BOARD NOW** shows the share as `fills N% of height` and, after 8 views,
  the matching distance for your board: about 0.9–1.3 m for the L6 board and 0.30–0.43 m for the L2
  board.
  - The target is a share of the frame, not a distance, because corner precision depends on how many
    pixels the board covers. Views where the board looked small measured worse (rows mismatched
    more), so the distance follows the board size and the focal length.
- Make **distance span** (farthest ÷ nearest) **1.5 or more**.
![Far and near views](img/distance_far_near.jpg)

*The same cell captured far (left) and near (right). Capture both in every round.*

- **distance bands** splits the captured distance range into five bands of equal ratio and shows the
  views in each. Fill bands that are empty or thin (yellow). Disparity is inversely proportional to
  distance, so distances should be spread by equal **ratio**, not equal steps.
- **distance evenness** is more even the closer it is to 0; below 0.25 is good.
- With a narrow distance range, the depth check (`depth_error_max_pct`) is less trustworthy and the
  depth scale is less well determined.

#### Corner distribution

- Left and right **IMAGE COVERAGE** must both be **85 % or more** to pass (`coverage_left/right`).
- Filling the edge cells means pushing the board partly out of the frame. **A board clipped at the
  frame edge is fine**: as long as its corners spread widely over the frame, a view is not dropped for
  having fewer corners.
- Views with very few corners (under 25 % of the board's corners) are dropped.
- The board must be detected in both eyes to be captured. On a long-baseline product such as L6, near
  the frame edge the board may be visible in one eye only; watch both previews.

#### Corner views and distortion folding

The tool uses the **rational** distortion model. Where there are no corners, this model's distortion
curve can **fold** (curl back). Outside the fold the image is rectified inside out, and depth there
cannot be used.

- The **ellipse** drawn on screen is the radius where the current reference calibration folds. The
  frame outside the ellipse is a region the model does not describe.
- Folding happens **where there are no corners**. Without data up to the frame corners, the fold moves
  inside the frame.

```mermaid
flowchart LR
    A["No corners in<br/>the frame corners"] --> B["The model only guesses<br/>the distortion there"]
    B --> C["The fold radius<br/>moves inside the frame"]
    C --> D["Corners rectified inside out<br/>dist_monotonic ≤ 0 → FAIL"]
    E["Capture a set of<br/>corner views"] --> F["Corner data reaches<br/>the frame corners"]
    F --> G["The fold radius is<br/>pushed outside the frame"]
```

![Corner views push the fold outward](img/corner_views.jpg)

*Left: without corner views the fold ellipse (yellow) lies inside the frame and the corners (red) are not
described by the model. Right: with the board pushed into each corner, clipped by the frame, the ellipse moves
outside the frame corners.*

- So **capture a dedicated set of views with the board pushed into the four corners.**
  - In each corner, push the board until its corner touches the frame corner and it is clipped by the frame.
  - Capture at least 2 views per corner, with different tilt directions.
  - Check that the ellipse moves outward as you capture. It is enough when it lies outside the frame corners.
- QC's `left_dist_monotonic` and `right_dist_monotonic` are this margin. **0 or less means the curve
  folds inside the frame**, which is a FAIL; the closer to 1, the more margin.

#### The verdict on every capture

| Verdict | Meaning | What to do |
|---|---|---|
| **PRECHECK** | The first 8 views. There is no reference calibration yet, so only detection and sharpness are checked | Keep capturing |
| **GOOD** | Against the reference calibration, this view is within every threshold | Keep capturing |
| **WARN** | Some thresholds exceeded, but usable | Usually keep it. If in doubt, discard with **X** and recapture |
| **REJECT** | This view would harm the calibration | Moved to `rejected/` automatically. Recapture **the same pose** |

```mermaid
flowchart TD
    A["Capture pair [Space]"] --> B{"Board detected<br/>in both eyes?"}
    B -- no --> X["Not captured"]
    B -- yes --> C{"Before the 8th view?"}
    C -- yes --> P["PRECHECK<br/>detection and sharpness only"]
    C -- no --> Q["Judge this view against<br/>the reference calibration"]
    Q --> G["GOOD"]
    Q --> W["WARN<br/>can be discarded with X"]
    Q --> R["REJECT<br/>moved to rejected/, recapture the same pose"]
    P --> N["At the 8th view the reference calibration<br/>is solved and judging starts"]
```

`near-duplicate of view NNNN` means the pose is almost the same as an earlier view. Change the pose or distance.

#### Keys

<img src="img/gui_actions.jpg" width="330" alt="ACTIONS panel">


| Key | Action |
|---|---|
| Space | Capture a pair |
| A | Auto-capture on/off (captures by itself when coverage grows) |
| X | Discard the last view |
| R | Clear all views |
| S | Save the raw pair separately (raw_pairs/) |
| Enter | Calibrate & run QC |

#### Continuing an earlier session

A session does not have to be captured in one sitting. Start the tool with the views of an earlier
session loaded, then add views only where the earlier session fell short:

```bash
D=result/result_<date>_<time>/captured_calib_img
./run_cap_l6.sh L6-006 --append-left "$D/left_*.png" --append-right "$D/right_*.png"
```

- Quote the globs so the shell does not expand them. Left and right must give the same number of
  files, in the same order; otherwise the Calibration tab shows an error and loads nothing.
- Use only accepted views: the `left_*.png` / `right_*.png` files directly in `captured_calib_img/`,
  not those in `rejected/`.
- Give the **same board, board size, resolution (2000x1500) and left/right order** as the earlier
  session. If the new frames come in with left and right the other way round, the terminal warns that
  they do not match the earlier views.
- Loading detects the corners of every view once (about a minute for 40 pairs on the board). The
  terminal prints `기존 뷰 N개 반영` (N views carried over) and `캐시 N쌍`.
- CAPTURE PROGRESS shows `N carried over + M new this session`. IMAGE COVERAGE, the 3x3 plan, the
  reference calibration and the duplicate check all count the earlier views, so the empty cells are
  the ones still to capture.
- **Calibrate & run QC** and **Make golden** solve the earlier and the new views together. The new
  views are saved in the new session folder; the earlier session's files are left where they are and
  are never moved, even by **R** (Reset views).
- The same works without capturing anything: load a complete earlier session and press **Make golden**
  to make its golden in the GUI, or to reach **Write to EEPROM**.

### 4.2 Calibrate & run QC, and reading the terminal log

When the 40 views are in, press **Calibrate & run QC [Enter]**. Solving and QC run in the background
(the preview keeps running); when they finish, the status line shows the result and the terminal
prints the report. The tool's terminal output is in Korean; the tables below give the meaning of
each part.

```
[calib_studio] 40개 뷰로 스테레오 캘리브레이션 연산 실행 중...
[calib_studio] 캘리브레이션 YAML 저장 완료: result/result_<stamp>/calib_result/calib_rst_<stamp>.yaml
```

("solving the stereo calibration from 40 views", "calibration YAML saved")

The file made at this step holds **only the resolution captured**. The all-mode file for the EEPROM
is made by Make golden in 4.3. The same report is saved to `qc_result/qc_report_<stamp>.txt`.

#### ① Header and measurement summary

```
  Framing        : fx_rect 790.79 | 원본 사용 L 90.93 % / R 91.69 % | 검은 화소 L 0.000 % / R 0.000 % | crop 배율 1.0151 (화각 97.05 %)
  Epipolar (RECT): mean 0.263 | median 0.224 | max 1.776 | rms 0.330 px  (corners 3488, pairs 41)
  Epi Center     : mean 0.259 | median 0.221 | max 1.776 | rms 0.325 px  (corners 3303)
  Epi Edge       : mean 0.324 | median 0.269 | p95 0.720 | max 1.425 | rms 0.408 px  (corners 185)
  Reproj L (RAW) : mean 0.265 | median 0.245 | max 1.037 | rms 0.301 px  (corners 3608, views 41)
  Reproj R (RAW) : mean 0.249 | median 0.236 | max 0.925 | rms 0.281 px  (corners 3600, views 41)
```

| Line | Meaning |
|---|---|
| Framing | Focal length of the rectified output; share of the source image used (`원본 사용`); share of black pixels (`검은 화소`); the zoom applied to remove black borders (`crop 배율`) and the field of view kept (`화각`) |
| Epipolar (RECT) | The **row difference (dy)** of the same corner between the rectified left and right images. The closer to 0, the more accurate the rectification |
| Epi Center / Edge | The same dy split into the centre and the left/right edges (10 % of the width each). The edges show the quality of the distortion model |
| Reproj L / R | The difference between detected corners and corners reprojected through the lens model (reprojection error) |

#### ② View Audit: per-view verdicts

```
  View Audit      : GOOD 19 | WARN 21 | REJECT 1
  idx  result  corners(L/R/C) sharp reproj(L/R) epi(med/p95/max) reasons
  0002  REJECT  88/88/79  1.01  0.354/0.294  0.153/1.233/1.776  epipolar P95 1.233 > 1.000; ...
```

| Column | Meaning |
|---|---|
| corners(L/R/C) | Corners detected left, right, and found in both |
| sharp | Sharpness (relative to the session median) |
| reproj(L/R) | Reprojection RMS of the view |
| epi(med/p95/max) | Median, 95th percentile and maximum dy of the view |
| reasons | Thresholds exceeded; `meets all thresholds` if none |

The per-view thresholds are in Appendix B. **Make golden in 4.3 removes REJECT views and solves again.**

#### ③ Verdict tables

The verdict comes in three groups. Each line is `item  value  threshold  result`.

**[품질] (quality)** — the quality of the rectification and depth delivered

| Item | Threshold | Meaning |
|---|---|---|
| `rms_stereo` | ≤ 0.40 px | Reprojection RMS of the whole stereo solve |
| `rms_left` / `rms_right` | ≤ 0.33 px | Reprojection RMS of each eye |
| `left/right_dist_monotonic` | > 0 | Margin before the distortion curve folds inside the frame (see 4.1) |
| `epipolar_dy_median` | ≤ 0.27 px | Median row difference after rectification |
| `epipolar_dy_p95` | ≤ 0.75 px | 95th percentile of the row difference; the main rectification verdict |
| `epipolar_edge_rms` | ≤ 0.60 px | RMS of the row difference at the edges |
| `epipolar_edge_p95` | ≤ 0.90 px | 95th percentile of the row difference at the edges |
| `depth_error_max_pct` | ≤ 1.3 % | Difference between the board's true distance and the distance from disparity; the largest over the distance bands |

**[게이트] (gate)** — whether the captured views are enough to determine the calibration

| Item | Threshold | Meaning |
|---|---|---|
| `coverage_left/right` | ≥ 0.85 | Share of the frame covered by corners |
| `pose_diversity_deg` | ≥ 45° | Diversity of board poses |
| `*_fx_fy_diff_pct` | ≤ 5 % | Difference between horizontal and vertical focal length (square pixels) |
| `*_cx_offset`, `*_cy_offset` | 15 % of the frame size | How far the principal point is from the frame centre |
| `resolution_match` | 1 | Whether the calibration file and the images have the same resolution |
| `view_reject_count` | reported only | Number of REJECT views |

**[보고 전용] (reported only)** — reference values not used in the verdict

| Item | Meaning |
|---|---|
| `dist_ratio_z` | Distance span (farthest ÷ nearest); 1.5 or more is desirable |
| `z_log_ks`, `z_band_min` | Evenness of the distance distribution; views in the thinnest distance band |
| `epipolar_dy_max`, `epipolar_edge_max` | Maximum row difference |
| `rect_black_pct`, `src_lost_pct_*`, `crop_zoom`, `fov_kept_pct` | Rectification framing: black pixels, source lost, zoom, field of view kept |
| `right_pitch/yaw/roll_deg`, `right_rot_deg` | Pose of the right camera relative to the left |
| `right_offset_y/z_mm` | Vertical and fore-aft offset of the right camera |
| `rect_hfov/vfov_deg`, `fov_loss_*` | Field of view after rectification, and what was lost |
| `depth_scale_pct`, `depth_bias_px` | The depth error split into scale and disparity bias |

If the verdict used thresholds other than the defaults, the report header says so.

#### ④ Depth check

```
  Depth check   보드 기준 거리 vs 시차 거리  (표본 3261, 이상치 16 제외)
    스케일 오차    -0.614 %     fx x baseline 이 틀린 만큼 (거리에 비례)
    시차 편향      +0.748 px    정류 시차의 치우침 (깊이 오차가 Z^2 로 자람)
    거리(m) 오차(mm)  오차(%)   표본
        1.01       -1.7      -0.17      543
        ...
    영상 반경대별 오차(%)   중앙 r<0.6 +0.07   중간 0.6~1.0 +0.11   주변 r>=1.0 -0.41
```

| Line | Meaning |
|---|---|
| `보드 기준 거리 vs 시차 거리` | board distance vs disparity distance (samples, outliers excluded) |
| `스케일 오차` | scale error: how far fx × baseline is off (grows with distance) |
| `시차 편향` | disparity bias of the rectification (its depth error grows with Z²) |
| `거리(m) 오차(mm) 오차(%) 표본` | per distance band: distance, error in mm, error in %, samples |
| `영상 반경대별 오차(%)` | error by image radius: centre, middle, periphery |

- The board's size is known, so one eye alone can measure its distance. That distance is compared with
  the distance computed from left/right disparity.
- The largest absolute value in the **per-distance error (%)** table is `depth_error_max_pct`, which
  decides the verdict.
- Scale error and disparity bias are there to tell causes apart. With a narrow distance range the two
  inflate in opposite directions, so they are not used in the verdict.
- The check is valid only **within the captured distance range**. Beyond it, accuracy can degrade with
  the square of the distance because of the disparity bias.

#### ⑤ Final verdict

```
═══════════════════════════════════════════════════
  VERDICT: PASS   (or FAIL)
═══════════════════════════════════════════════════
```

It is PASS only when every item in [품질] and [게이트] passes. The status line shows
`[CALIB SUCCESS & QC PASS]` or `[CALIB SUCCESS but QC FAIL]`.

`qc_result/` also keeps these images for checking problems by eye:

- `rectified_epipolar_preview.png`: the rectified left and right images with horizontal guide lines

  ![Rectified preview with epipolar lines](img/qc_epipolar_preview.jpg)

  In a good calibration, every guide line meets the same board corners in both images.
- `reprojection_preview_*.png`: detected and reprojected corners

### 4.3 Make golden: putting the result into the EEPROM

**Run Make golden whether the result was PASS or FAIL.** The file from Calibrate & run QC holds only
the resolution captured, but the camera is used in several resolution modes. Make golden builds, from
the same views, a file with every mode and the file to be written to the EEPROM.

#### What it does

1. Solves the calibration from every view of the session and runs QC.
2. **If there are REJECT views, removes them and solves again**, repeating until none are left.
   - WARN and GOOD views are not removed. Picking views to make the numbers look good can pass the gates
     while making the depth worse.
3. It stops without removing anything (FAIL) when:
   - REJECT views are more than **10 %** of all views: the session itself is the problem;
   - removing them would leave a 3x3 cell with **fewer than 3 views**: that cell needs more captures;
   - the gates still fail after every REJECT view is removed.
4. On PASS it derives every lower resolution mode (1920x1440, 1920x1080, 1280x960, 1280x720, 640x480,
   1920x1440_wide, 1920x1080_wide) and runs QC on each.

```mermaid
flowchart TD
    A["Solve from every view of the session"] --> B["QC"]
    B --> C{"Any REJECT views?"}
    C -- none --> J{"Gates PASS?"}
    C -- yes --> D{"REJECT views in total<br/>at most 10 %?"}
    D -- no --> F1["FAIL: recapture"]
    D -- yes --> E{"Every cell keeps<br/>3 views or more?"}
    E -- no --> F2["FAIL: capture more in that cell"]
    E -- yes --> G["Remove the REJECT views and solve again"]
    G --> B
    J -- no --> F3["FAIL: recapture"]
    J -- yes --> K["Save calib.yaml and calib_eeprom.yaml"]
    K --> L["Derive the 7 lower modes, QC each"]
```

On the board (Jetson) it takes about 2 to 3 minutes for 40 views. The verdict for the base mode comes
first; the lower modes' QC continues in the background.

#### From the GUI

1. Check that the serial is entered and the resolution is the one you captured with.
2. Press **Make golden**. The current stage and elapsed time are shown.
3. The result appears under **GOLDEN**. Removed views are listed with their file names and reasons.

#### From the command line

It also runs on a session captured earlier.

```bash
./build/calib_studio golden \
    --left  'result/<session>/captured_calib_img/left_*.png' \
    --right 'result/<session>/captured_calib_img/right_*.png' \
    --board l6 --serial L6-006 --sensor-mode 1 \
    --out result/<session>/golden
```

| Option | Meaning |
|---|---|
| `--board l6\|l2` | Product board |
| `--serial` | Module serial |
| `--sensor-mode 1` | The images are 2000x1500 (sensor mode 1) |
| `--out` | Output directory |
| `--max-remove-pct 10` | Largest share of views that may be removed as REJECT |
| `--min-per-cell 3` | Fewest views each cell must keep after removal |
| `--write-eeprom` | On PASS, write the left module EEPROM right away (refused for a module with another serial) |

The exit code is 0 = PASS, 1 = FAIL.

#### Output

These files are created in `result/<session>/golden/`:

| File | Contents |
|---|---|
| `calib.yaml` | Calibration file with every mode (including the lower modes' QC results) |
| `calib_eeprom.yaml` | The file to write to the EEPROM |
| `qc_report.txt` | QC report of the base mode (2000x1500) |
| `qc_report_all.txt` | QC reports of every mode |
| `mode_qc_rational.csv` | Per-mode verdict summary |
| `view_audit.csv` | Per-view verdicts |
| `adopted_left.txt`, `adopted_right.txt` | The views adopted |
| `SOURCE.txt` | Which views of which session it was made from |

The terminal ends with the verdict per mode:

```
[calib_studio golden] PASS -- 40 쌍, 기선 178.91 mm, 12 초. 하위 모드 7 개 QC 남음
  2000x1500        PASS
  1920x1440        PASS
  ...
```

("PASS -- 40 pairs, baseline 178.91 mm, 12 s; QC of 7 lower modes remaining")

#### On FAIL

| Message | Meaning | What to do |
|---|---|---|
| `REJECT 뷰가 N 쌍으로 한도(...)를 넘습니다 -- 다시 찍어야 합니다` | N REJECT pairs exceed the limit | Recapture the whole session. First check board flatness, print scale, lighting and shake |
| `REJECT 뷰를 빼면 칸이 모자랍니다(...) -- 그 칸을 더 찍어야 합니다` | Removing the REJECT views leaves a cell short | Capture more in the cell named and run Make golden again. Keep the views collected |
| `REJECT 뷰를 빼고도 FAIL 입니다(...) -- 다시 찍어야 합니다` | Still FAIL after removing the REJECT views | Find the failing items in the report and recapture as in the table in chapter 5 |

#### Writing the EEPROM

**GUI**: when Make golden passes, a **Write to EEPROM (left)...** button appears.

1. Pressing it reads the module and shows the calibration and serial it currently holds.
2. If the module's serial differs from the golden's, nothing is written; this prevents writing to the
   wrong module.
3. Pressing **Write** saves the current content to `result/<session>/eeprom_backup/`, writes, then
   reads back and compares.

```mermaid
sequenceDiagram
    actor U as Operator
    participant T as calib_studio
    participant E as Module EEPROM (left)
    U->>T: Write to EEPROM (left)...
    T->>E: Read current content
    E-->>T: Current calibration, serial
    T->>U: Show current content and serial
    alt Serial differs from the golden
        T-->>U: Refuse to write
    else Serial matches
        U->>T: Write
        T->>T: Save current content to eeprom_backup/
        T->>E: Write calib_eeprom.yaml
        T->>E: Read back
        E-->>T: Content written
        T-->>U: [EEPROM WRITTEN] if it matches
    end
```

**Command line**:

```bash
./build/calib_studio eeprom info -l                                              # what it holds now
./build/calib_studio eeprom write -l --yaml result/<session>/golden/calib_eeprom.yaml --force
./build/calib_studio eeprom verify -l --yaml result/<session>/golden/calib_eeprom.yaml
```

`write` always reads first and saves the current content to `./eeprom_backup`. If a calibration is
already stored, it is overwritten only with `--force`.

#### Checking the result

After writing, reopen the camera and open the Rectify tab with the **EEPROM**.

```bash
./build/calib_studio rectify --cndcam-model cns100 --cndcam-sensor-mode 1440
```

- Check that **CALIBRATION** shows the EEPROM with the new serial and date.
- Turn on the guide lines and check that the same scene point lies at the same height in both images.
- Open each resolution mode you use (1440, 1080, 720, …) once.

#### Rolling back

The EEPROM can be restored from a backup file:

```bash
./build/calib_studio eeprom write -l --yaml <backup file> --force
```

---

## 5. Troubleshooting

| Failing item | Common cause | What to do |
|---|---|---|
| `rms_stereo`, `rms_left/right` | Blurred views, bent board, reflections, wrong print scale | Check board flatness and printed size. Recapture without shake |
| `left/right_dist_monotonic` | No corners in the frame corners | Capture the four corners as in 4.1, "Corner views and distortion folding" |
| `epipolar_dy_median`, `epipolar_dy_p95` | A few bad views; camera moved during capture | Check the REJECT views in the View Audit, then Make golden. Make sure the camera is fixed |
| `epipolar_edge_*` | Too little data at the edges | Add views in the left/right edge cells and the corners |
| `depth_error_max_pct` | Narrow distance range, wrong board square size, bent board | Capture nearer and farther (distance span ≥ 1.5). Measure the square size |
| `coverage_left/right` | Edges and corners empty | Fill the gaps shown in IMAGE COVERAGE. Push the board out of the frame |
| `pose_diversity_deg` | Mostly frontal views | Tilt 20–50° and vary the direction |
| `*_cx/cy_offset`, `*_fx_fy_diff_pct` | The solve converged wrongly (monotonous poses and distances) | Recapture with wider poses and distances |
| `resolution_match` | The captured resolution differs from the file's | Make sure you captured at 2000x1500 |
| (all PASS, baseline far from 60 mm / 20 mm) | The board size given to the tool differs from the board used | Give the real board size (`--board`, `--square-length`, Settings) and solve again |

Also:

- **Left and right swapped**: depth comes out negative, or the row offset is large and constant. Use
  `--swap-lr` or turn on **Swap left / right** in Settings.
- **Board not detected**: check that `--board` matches the product, the lighting is even, and the board
  is not too small in the frame.
- **"metres and tilt appear after 8 views"**: normal. Distance and tilt appear after 8 views.

---

## Appendix A. Capture checklist

- [ ] The board is printed at 100 % and its square size measured
- [ ] The board is flat and free of reflections
- [ ] The camera is opened at 2000x1500 and the serial entered
- [ ] The 3x3 targets (4/4/4, 4/8/4, 4/4/4) are filled with GOOD views
- [ ] Tilted 20–50°, in varying directions
- [ ] distance span ≥ 1.5, no empty distance band
- [ ] Views with the board pushed into all four corners; the fold ellipse lies outside the frame
- [ ] Left and right coverage ≥ 85 %
- [ ] REJECT views recaptured with the same pose

## Appendix B. Per-view thresholds

The thresholds that judge a single view, both at capture and in the report's View Audit.

| Item | WARN | REJECT |
|---|---|---|
| Epipolar dy median | > 0.25 px | > 0.675 px |
| Epipolar dy p95 | > 0.60 px | > 1.50 px |
| Epipolar dy max | > 0.80 px | > 2.25 px |
| Reprojection RMS | > 0.45 px | > 0.75 px |
| Corner ratio (detected ÷ board total) | < 0.75 | < 0.50 |
| Sharpness (relative to the session median) | < 0.55 | < 0.35 |

- A low corner ratio is lowered from REJECT to WARN when the corners spread over 25 % or more of the
  frame. Below 0.25 it is always REJECT.
- When the board centre is in an outer cell and the board fills 55 % or more of the frame height, the
  corner ratio WARN threshold is lowered to 0.50.
