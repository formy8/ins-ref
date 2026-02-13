Below is a build plan that’s realistically “end-to-end” for a **single-axis rotary modulation INS** first (the fastest path to a working system), plus an upgrade path to **dual-axis** once you’ve validated the fundamentals. I’m assuming you want something you can **build in a lab/workshop** (not a certified aviation-grade carousel).

---

## 0) Define success criteria (so you don’t overbuild)

Write these down first; they drive every design choice:

1. **Use case**: attitude-only vs full navigation (position/velocity).
2. **GNSS aiding**: none / intermittent / continuous.
3. **IMU grade**: cheap MEMS vs “tactical” MEMS/FOG.
4. **Target performance**: e.g., “< X°/hr attitude drift over Y minutes” or “< Z m position drift over Y minutes” with no aiding.
5. **Size/weight/power** and allowable complexity (slip ring? battery on rotor?).

Rotation modulation is most effective when the errors you’re trying to suppress are **slowly varying** compared to the rotation period (bias-like behavior). Classic discussions of IMU rotation effects and error behavior are in the ION literature (carouseling/indexing effects). ([ResearchGate][1])

---

## 1) Architecture choice (recommended MVP)

### MVP: **Single-axis continuous rotation**

* Put the IMU on a rotor and rotate at a constant rate about one axis (most commonly **vertical**).
* Measure rotor angle with an **absolute encoder**.

This is the simplest hardware while still giving you real modulation of constant/slow biases (the “rotary INS” idea). ([MDPI][2])

### Upgrade: **Indexing (step-and-dwell)** or **dual-axis**

* Indexing simplifies cabling and can be mechanically easier, but the modulation math differs.
* Dual-axis improves which bias components get modulated, but adds alignment/coupling complexity and a lot more calibration burden. (There’s active research on dual-axis schemes.) ([MDPI][3])

---

## 2) Mechanical build plan (single-axis rotor)

### 2.1 Mechanical layout

**Goal:** rotate the IMU about a well-defined axis with minimal wobble/runout, and with low vibration coupling.

Recommended layout:

* **Base frame** (rigid plate)
* **Bearing stack** (cross-roller bearing if budget allows; otherwise a good angular-contact pair)
* **Rotor plate** (balanced disc carrying IMU + electronics)
* **Drive**: direct-drive (best) or belt (often a good DIY compromise)
* **Angle encoder**: absolute (preferred), mounted coaxial with rotor axis

A good open reference for building a precise *motorized rotation stage* (in optics, but mechanically relevant) is the HardwareX “Open-Photonics” rotation stage concept (3D-printed + motorized stage). ([hardware-x.com][4])

### 2.2 Rotor balancing & vibration

* Balance the rotor statically (knife-edge method) and then dynamically if you can.
* Keep cables symmetric; if you use a slip ring, mount it coaxially and secure leads to prevent “cable whip.”
* Put the IMU as close to the rotation axis as possible to reduce lever-arm effects.

### 2.3 Cabling strategy (pick one)

1. **No slip ring**: rotate ±180° and reverse (good for early experiments).
2. **Slip ring**: continuous rotation, but introduces noise and mechanical eccentricity.
3. **Battery + wireless on rotor**: best signal integrity, more electronics complexity.

---

## 3) Electronics & timing (this is where many builds fail)

### 3.1 Encoder selection

Use an **absolute encoder** unless you have a strong reason not to (you want angle immediately after power-up; also easier to time-align in logs). A solid engineering overview of absolute vs incremental tradeoffs is from DigiKey. ([DigiKey][5])

If you’re building your own compact absolute encoder electronics, Texas Instruments has reference designs for magnetic absolute angle encoders (useful for a DIY approach). ([Texas Instruments][6])

**Rule of thumb:** for modulation you care about *angle accuracy and time alignment* more than headline “counts per revolution.”

### 3.2 Motor + controller

You need stable speed and low torque ripple.

* Stepper can work (especially at low speeds) if you close the loop on position/angle.
* A practical open controller base: **StepperServoCAN** (closed-loop stepper controller project). ([GitHub][7])

### 3.3 Time synchronization (critical)

Your estimator needs **IMU samples** and **encoder angle** referenced to the **same clock**.

* Hardware timestamping is ideal.
* If not, enforce deterministic sampling and record precise MCU timestamps for *both* streams.

---

## 4) Software stack (what you actually need to implement)

You can build this in MATLAB/Octave first (fast iteration), then port to C++/Rust for real-time.

### 4.1 Start from an open strapdown INS core

Two solid open toolboxes:

* **PSINS** (MATLAB) ([GitHub][8])
* **NaveGo** (MATLAB/GNU Octave) ([GitHub][9])

### 4.2 Add the “rotary modulation” layer

At each IMU sample time (t_k):

1. Read raw IMU: (\omega_{imu}(t_k)), (f_{imu}(t_k))
2. Read rotor angle: (\theta(t_k)) (from encoder; possibly interpolated)
3. Apply known rotation:

   * Define (R_{b\leftarrow r}(t_k)): body-from-rotor (or vehicle-from-rotor) rotation from the encoder angle
   * Convert measurements to body frame:
     [
     \omega_b = R_{b\leftarrow r},\omega_{imu},\quad f_b = R_{b\leftarrow r},f_{imu}
     ]
4. Strapdown mechanization proceeds normally using (\omega_b, f_b).

### 4.3 Estimation approach (pick one)

* **EKF/IEKF** (fast, classic) for bias/scale/misalignment states.
* **Fixed-lag smoother / factor graph** (better with delayed sensors like LiDAR/vision, more compute).

If you also plan GNSS-denied navigation, add visual aiding later using **OpenVINS** as a reference-quality open visual–inertial EKF. ([GitHub][10])

---

## 5) Calibration plan (do this in stages)

### Stage A: Characterize IMU noise & bias stability (before rotating)

Use Allan variance/deviation to fit noise parameters and understand bias stability time scales.

* MathWorks has a clear Allan-variance workflow example. ([MathWorks][11])
* A classic PDF reference from University of Calgary is widely cited for Allan variance interpretation. ([University of Calgary in Alberta][12])

### Stage B: Calibrate IMU deterministic errors (scale, misalignment) with a simple turntable

A practical method uses FFT features from turntable data (and can be done on a simple rotating fixture). ([MDPI][13])

### Stage C: Calibrate “rotation-specific” errors

You must identify/estimate:

* encoder scale/offset (angle bias, nonlinearity)
* encoder–IMU axis misalignment (rotation axis not perfectly aligned to IMU axes)
* time offset between encoder and IMU timestamps
* rotor wobble (introduces periodic apparent accelerations)

A common strategy is to extend the filter state with:

* gyro/accel biases
* scale factors
* misalignment angles
* encoder offset + time delay (optional)

---

## 6) Validation & test campaign (what to run, in order)

### 6.1 Bench tests (no motion except rotation)

1. **Static IMU baseline**: drift vs time (no rotation)
2. **Rotate at constant rate**: compare attitude drift vs baseline
3. **Vary rotation rate**: find where performance improves then degrades (vibration/encoder noise)

### 6.2 Controlled motion tests

* Mount the whole system on a cart/turntable and compare:

  * non-rotating INS vs rotating INS
  * with and without aiding (GNSS / vision)

### 6.3 Metrics to report

* attitude drift (deg/hr or deg over X minutes)
* velocity drift
* position drift (if you have truth)
* spectral content: look for bias components being shifted to the rotation frequency (sanity check)

---

## 7) Bill of materials (BOM) checklist

Here’s a practical “shopping list” you can turn into a BOM:

**Core**

* IMU (your choice)
* Absolute encoder (or encoder electronics per TI reference)
* Motor (stepper/BLDC) + driver/controller (StepperServoCAN is a starting point)
* Bearings + shaft + coupler/belt
* Rigid plates (base + rotor) + fasteners

**Signal integrity**

* Slip ring *or* battery/wireless approach
* Shielded cabling, strain relief, ferrites if needed

**Compute & logging**

* MCU for encoder + motor control (hard timestamps)
* Companion computer for logging/estimation (or all on MCU if you’re ambitious)

**Metrology (strongly recommended)**

* Dial indicator to measure runout/wobble
* Simple accelerometer on the frame to quantify vibration

---

## 8) “Known gotchas” (so you don’t waste weeks)

1. **Angle/IMU time misalignment** produces errors that can look like “INS math is wrong.”
2. **Rotor wobble** often dominates unless the mechanics are decent.
3. **Cable forces** (without slip ring) can introduce periodic torque and wobble.
4. **Too fast rotation** can inject vibration/torque ripple that swamps the benefit.
5. **Magnetics**: magnetic encoders can be sensitive to nearby ferrous parts and motor fields—plan shielding/spacing.

---

## 9) Concrete next steps (do these in this exact order)

1. Pick the MVP: **single-axis continuous rotation**, no slip ring (limited rotation + reverse).
2. Build rotor + bearing + encoder; validate **runout** mechanically before coding.
3. Log synchronized **IMU + encoder** data for:

   * static (no rotation)
   * rotation-only
4. Implement rotary transform + strapdown in **PSINS or NaveGo** and show drift improvement. ([GitHub][8])
5. Add calibration stages (Allan variance → FFT turntable calibration → rotation-specific alignment). ([MathWorks][11])
6. Only after that: consider continuous rotation (slip ring or onboard power/data).

---

### If you give me just 4 parameters, I can tailor this into a *specific* build spec (rotation rate targets, encoder class, motor choice, and filter state design):

1. IMU model (or at least “cheap MEMS / tactical MEMS / FOG”)
2. Single-axis or dual-axis goal
3. Do you need *continuous* rotation? (yes/no)
4. Target: attitude-only or full navigation (position/velocity)

[1]: https://www.researchgate.net/publication/388132752_Analysis_of_IMU_Rotation_Effects_on_Inertial_Navigation_System_Errors "Analysis of IMU Rotation Effects on Inertial Navigation ..."
[2]: https://www.mdpi.com/1424-8220/16/12/2017 "MEMS IMU Error Mitigation Using Rotation Modulation ..."
[3]: https://www.mdpi.com/2226-4310/12/1/47 "Inertial Isolation Rotation Modulation of Dual-Axis"
[4]: https://www.hardware-x.com/article/S2468-0672%2824%2900071-3/fulltext "Open Photonics: An integrated approach for building a 3D ..."
[5]: https://www.digikey.pl/pl/articles/rotary-encoder-options-absolute-or-incremental?srsltid=AfmBOoq8EAN-ybnGMFMiVwW7zkvwS8ThCd7wTeVJBD_vNTsp3EMu79Ug&utm_source=chatgpt.com "Rotary Encoder Options: Absolute or Incremental?"
[6]: https://www.ti.com/lit/pdf/tiduf97 "High Resolution Low Latency Compact Absolute Angle ..."
[7]: https://github.com/dzid26/StepperServoCAN/ "dzid26/StepperServoCAN: Closed loop stepper motor ..."
[8]: https://github.com/WangShanpeng/PSINS "Precise Strapdown Inertial Navigation System (PSINS ..."
[9]: https://github.com/rodralez/NaveGo "NaveGo: MATLAB/GNU Octave toolbox for navigation systems"
[10]: https://github.com/rpng/open_vins "rpng/open_vins: An open source platform for visual-inertial ..."
[11]: https://www.mathworks.com/help/fusion/ug/inertial-sensor-noise-analysis-using-allan-variance.html "Inertial Sensor Noise Analysis Using Allan Variance"
[12]: https://www.ucalgary.ca/engo_webdocs/NES/04.20201.HaiyingHou.pdf "Modeling Inertial Sensors Errors Using Allan Variance"
[13]: https://www.mdpi.com/1424-8220/23/2/1045 "Turntable IMU Calibration Algorithm Based on the Fourier ..."
