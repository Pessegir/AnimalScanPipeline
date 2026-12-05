# AnimalScanPipeline

A step-by-step operating guide for **preclinical (rat) MRI scanning**: from
checking the scanner to exporting NIfTI images. It is written for new users of
the scanner's console software (*Preclinical Scan* and *Power Scan*) and
summarises the flowchart in
[`AnimalScan_Pipeline.pdf`](AnimalScan_Pipeline.pdf).

For what to do with the images afterwards, see
[ratbrainpreprocessing](https://github.com/Pessegir/ratbrainpreprocessing).

![Scanning flowchart](flowchart.png)

## Overview

```
check cables → open software → create subject → select coil → Power Scan
  → RF calibration → bed position → shimming → central frequency
  → scout scan → choose sequence → set parameters → run → export NIfTI
```

Steps marked ⚠️ are the ones that most often go wrong.

## 1. Before you start

- ⚠️ **Double-check the cables** and the MRI machine settings/configuration.
- On the console computer, **open the software in this order**:
  1. PET Capture
  2. PET Recon
  3. Preclinical Scan

## 2. Create the subject (Preclinical Scan)

1. Click **Create new subject**.
2. Name it using the convention **`Region_AnimalID_StudyDate`**, for example
   `Ratbrain_R1b05_20_Feb_2024`.
3. Enter the date, weight and sex of the animal, then click **Create**.
4. Set the **subject position**. Head first means reverse imaging. Check it and
   click **Apply**.

To reuse an existing subject, click **Search subject**. To open an existing
image, click **Image** (the rat icon, top right) and select the subject.

## 3. Coil selection ⚠️

Choose the coil that is **physically in the scanner**. For example, for a rat
brain with the rat head coil installed, select the rat head coil.

## 4. Power Scan

Power Scan controls the scanner itself.

1. Open **Power Scan**.
2. Click the **magnet icon** (Scan Control) to open the scan controller.

## 5. RF calibration ⚠️

RF calibration sets the coil signal level, that is, how much the coil signal is
attenuated.

1. Open `RF_Coil_Manual` (*File → Recent*, or under `smis/calib/PPR/`). Once it
   appears at the top left, it is loaded and ready.
2. Check the **attenuation level** and the **coil head**. The manual gives a
   range of −30 to −20. Start around **−22**.
3. Click the **rerun** icon at the top to start. You will see the signals. Adjust
   the level until their peaks are equal.
4. ⚠️ **Do not use the mouse** to change the level. Click the blue bar and use the
   arrow keys.
5. When the peaks are equal, note the value (e.g. −23.4) and **immediately** enter
   it as the **Tx attenuation** in the coil configuration in Preclinical Scan.
   **Do not change anything else** in the coil configuration.

## 6. Bed position

Open positioning (the rat icon, bottom left) and select **No Position Allowed**
in movement control.

## 7. Shimming

Shimming centres and sharpens the signal peak.

1. In the scan controller, open the shimming file (*File → Recent*; shimming
   files are in `smis/calib/`).
2. Click the second magnet icon (the shimming controller).
3. Set *Current group* to **All channels**.
4. Click the **loop** icon to run and watch the signal.
5. Adjust **x, y, z, x², y², z²** with Page Up/Page Down or the arrow keys until
   you get the best peak.
6. ⚠️ **Stop the loop** (the hand icon) when you are done.
7. Save the shimming as a backup, then **overwrite `clinical.shm`**. Preclinical
   Scan only reads `clinical.shm`.

## 8. Central frequency

1. Check your settings again.
2. Add a sequence, starting with an **FID**. On the *General* tab, select the FID
   and press **Start scan**, then check the settings in the control window that
   opens.
3. Look at the yellow lines. If the central frequency is off, they will not line
   up with the lines on the image.
4. In the spectrum view, drag the red line onto the peak (double-click, then
   drag), right-click to **set the central frequency**, and run again.

## 9. Scanning

1. **Scout scan.** Run a quick pilot (scout) scan and check it in the image
   window.
2. **Choose a sequence** on the *Protocol* tab. Sequences are grouped in folders.
3. **Set position parameters** on the *Position* tab. Example values:
   - **FOV** (the yellow square: where you are looking), e.g. 18. Powers of two
     work best.
   - **Slice thickness**, e.g. 1.
   - **Slices in the group**, e.g. 12.
   - **Batch size** (`bs`) is how many slices are acquired in each TR; the
     number of slices should be a multiple of it. `bs = 0` means all slices
     (e.g. 12 slices, `bs = 0`).
   - Resolution = FOV / matrix size.
4. **Set sequence parameters** on the *Sequence* tab: TR, TE, and check the
   expected SNR.
5. **Run** the scan.

## 10. Export to NIfTI

**Image → Load →** choose the scan/subject **→ Export Scan to NIfTI**.

## Where the data are

| what | where |
|---|---|
| DICOM / NIfTI | `smis/dev/Data/<subject>` |
| Raw data | `smis/dev/MRD/<subject>` |
| Shimming details | `clinical.shm` |
| Raw image data | `<id>.MRD`. Keep the other files next to it, because they are dependencies. |
| Scan metadata | open `<id>.MRD` in a text editor and scroll to the bottom |

## Troubleshooting

- **The image opened but nothing shows:** double-click on an empty area of the
  window.
- **You see a spectrum instead of an image (or the reverse):** toggle
  **Display Spectrum**.
