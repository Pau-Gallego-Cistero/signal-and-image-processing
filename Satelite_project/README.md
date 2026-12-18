# 🛰️ Weather Satellite Reception at 137 MHz

Feasibility study carried out for the **Signal and Image Processing** course (Physics degree, Universidad Europea de Valencia, Fall 2026) in collaboration with **Diego Lopez**. The study explored how to receive and decode images transmitted by the Russian **Meteor-M2 series** polar-orbiting weather satellites, which broadcast digital LRPT imagery in the VHF band at around **137.9 MHz**, and how to process the recorded signal in Python.

> **Project status: concluded at the preliminary phase.** Due to time and budget constraints, the project was not taken beyond this stage. The antenna was designed but not built, and no reception of our own was carried out. This directory documents the work that was completed: the design of the receiving antenna holder and a first processing test on a sample recording.

---

## 📡 Reception Chain

```mermaid
flowchart TB
    subgraph RX["Reception"]
        direction LR
        A["🛰️ <b>Meteor-M2 satellite</b><br/>VHF, 137.9 MHz"] --> B["📡 <b>Half-wave dipole</b><br/>137.9 MHz"] --> C["📻 <b>RTL-SDR receiver</b><br/>USB"]
    end
    subgraph PR["Processing"]
        direction LR
        D["💾 <b>I/Q recording</b><br/>Computer"] --> E["⚙️ <b>Demodulation and decoding</b><br/>Python / SatDump"] --> G["🖼️ <b>Reconstructed image</b>"]
    end
    RX --> PR
```

**Antenna sizing.** For f = 137.9 MHz, the wavelength is λ = c/f ≈ 2.17 m. A half-wave dipole therefore has a total length of λ/2 ≈ 1.09 m, i.e. about 0.54 m per arm (≈ 52 cm with telescopic metal rods, applying a shortening factor of ~0.95).

---

## 📂 Contents

| Item | Description |
| :--- | :--- |
| **[🔧 Antenna_holder](./Antenna_holder/)** | Own design of the 3D-printed holder that joins the two dipole arms, the coaxial cable and the mast. |
| **[📊 Signal_test](./Signal_test/)** | Jupyter notebook with a first signal processing test on a sample recording, similar to the one the antenna is expected to capture. |
| **[🎤 Project pitch](./project_pitch_meteor_m2x.pptx)** | Presentation used to pitch the project in class (in Spanish). |

### 🔧 Antenna holder (`Antenna_holder/`)

The holder is an original design, modelled in **OpenSCAD**, exported to STL and DXF and checked in AutoCAD. It is meant to be printed in **PETG** for outdoor resistance and fixed to a 25 mm PVC mast with cable ties.

| File | Content |
| :--- | :--- |
| `antenna_holder_v3.stl` | 3D model ready for printing |
| `antenna_holder_v3.dxf` | CAD drawing of the part |
| `antenna_holder_v3.jpeg` | Render of the final design |
| `antenna_holder_original_design.jpeg` | Reference design that inspired the holder |
| `dipole_antenna_137MHz_build_guide.pdf` | Bill of materials (≈ €110), assembly steps and receiver setup (in Spanish) |

### 📊 Signal processing test (`Signal_test/`)

Before building the antenna, the processing pipeline was tested on a **sample recording** of a Meteor pass: an audio file (`.ogg`, mono, 48 kHz, ≈ 10.5 min) together with the product metadata (`dataset.json`, `product.cbor`, `telemetry.json`) describing an MSU-MR image (the Meteor imaging radiometer).

The notebook `signal_test_analysis.ipynb` (in Spanish) covers:

1. **File inspection:** structure and contents of the JSON, CBOR and OGG files.
2. **Time-domain analysis:** full signal and a 20 ms detail.
3. **Spectrogram:** first minute, Hann window, 4096-point segments with 75 % overlap, power in dB/Hz.
4. **Statistical characterisation:** mean, standard deviation, skewness, kurtosis and amplitude histogram compared with a normal distribution.

**Result:** the sample behaves like broadband noise, with an almost flat spectrum up to ≈ 22 kHz. At a 48 kHz sampling rate the file cannot contain a full LRPT signal (which occupies more than 100 kHz), so it is most likely a demodulated audio product rather than a wideband I/Q recording. Reconstructing an image would therefore require a wideband I/Q recording, such as the ones the antenna was designed to capture.

**Sample data source:** SatNOGS Network observation `15159849` (8 October 2026), found through the [OARC VHF satellite wiki](https://wiki.oarc.uk/vhfsatellite-general). Because of its size, the audio file is not stored in this repository: download it from [SatNOGS Network](https://network.satnogs.org/observations/15159849/) and place it in `Signal_test/` to run the notebook.

**Requirements:** `numpy`, `scipy`, `matplotlib`, `soundfile`, `cbor2`.

---

## Possible Future Work

The study leaves a clear path for anyone who wants to continue it:

- Print the holder, assemble the dipole and check the arm lengths.
- Make a first reception of a Meteor-M2 pass with the RTL-SDR and SatDump.
- Extend the Python processing to wideband I/Q recordings and compare the result with SatDump.

---

## Authors

- **Pau Gallego Cisteró**
- **Diego Lopez**

---

## 🛠️ Tools

[SatDump](https://github.com/SatDump/SatDump) · [RTL-SDR Blog](https://www.rtl-sdr.com/) · [N2YO](https://www.n2yo.com/) (pass prediction) · Python (NumPy, SciPy, Matplotlib) · OpenSCAD · AutoCAD
