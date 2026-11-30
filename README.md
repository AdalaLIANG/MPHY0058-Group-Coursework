# MPHY0058 Group Coursework – Heart Rate Estimation from an Optical Sensor and a Finger Video

This project estimates heart rate from two recordings: a time series of reflected light intensity from an optical sensor (Problem 1) and a video of a finger placed over a camera lens (Problem 2). The analysis is in [heart_rate.ipynb](heart_rate.ipynb), and the group report is in [report.docx](report.docx).

## Setup and data files

1. Open the project folder in VS Code, then open `heart_rate.ipynb` and select a Python kernel.
2. The notebook uses NumPy, pandas, Matplotlib, OpenCV and SciPy. To install them in the selected kernel, run `%pip install numpy pandas matplotlib opencv-python scipy` in a notebook cell. Restart the kernel, then run **0. Setup**.
3. The repository includes `data/heart_beat_signal.csv`. The video exceeds GitHub's file size limit. After cloning, download `video_of_finger.MOV` from Moodle and copy it into the project's `data` folder alongside the CSV.

## Running the notebook

Run **0. Setup** first to load the imports and define the data paths.

### Problem 1 – Optical sensor signal

| Section | What to run or read | Expected output for the supplied CSV |
| --- | --- | --- |
| 1.0 | Load the timestamps and amplitudes from the CSV file and estimate the sampling rate. | 913 samples spanning 30.43 s, with an estimated sampling rate of 30.03 Hz. |
| 1.1 | Plot reflected-light amplitude against time. | A time-series plot saved to `figures/optical_signal.png`. |
| 1.2 | Subtract the mean, apply a Hann window and use the FFT to find the strongest peak between 0.7 and 3.0 Hz. | An FFT spectrum with a peak at **0.921 Hz**, corresponding to an estimated heart rate of **55.3 bpm**. |
| 1.3 | Read the discussion of the FFT result, possible sources of error and suggested improvements. | |

### Problem 2 – Finger video

| Section | What to run or read | Expected output for the supplied video |
| --- | --- | --- |
| 2.0 | Open the video and read its frame count and frame rate. | 1852 frames at approximately 29.98 frames/s, lasting 61.8 s. |
| 2.1 | Convert each frame to grayscale and plot its mean brightness against time. | A brightness trace with repeated oscillations and a drop near 15 s. |
| 2.2 | Remove the slow brightness trend and use the FFT to find the strongest frequency between 0.7 and 3 Hz. | A peak near 1.198 Hz, corresponding to **about 72 bpm**. |
| 2.3 | Read the discussion of the brightness trace, the frequency peak and the limits of the estimate. | |

### Part C – Validation

Run this section after Problems 1 and 2 so that both recordings and their FFT estimates are available.

| Section | What to run | Expected result |
| --- | --- | --- |
| 3.1 | Test the video FFT function on a synthetic signal with a known heart rate of 72 bpm. | The estimate is 72.00 bpm and the test passes. |
| 3.2 | Estimate heart rate from the intervals between detected peaks in each recording. | 55.53 bpm for the optical sensor and 71.91 bpm for the video. |
| 3.3 | Compare the FFT and peak detection estimates. | The methods differ by 0.27 bpm for the optical sensor and 0.04 bpm for the video. |

## Troubleshooting

- **`ModuleNotFoundError: No module named 'cv2'`** — The notebook imports OpenCV as `cv2`. Install it in the active notebook kernel with `%pip install opencv-python`, restart the kernel, then run **0. Setup** and **2.0** again.
- **`Cannot open the video. Check VIDEO_PATH.`** — Check that the file is named `video_of_finger.MOV` and is inside the `data` folder next to the notebook: `data/video_of_finger.MOV`. Once the file is in place, run **2.0** again.

## Contributors
| Name | GitHub username | Contribution |
| --- | --- | --- |
| Zhuolin Huang | Huangee111 | Optical sensor data loading and visualisation (1.0–1.1) |
| Han Zheng | HANZHENG0114 | Optical signal FFT and discussion (1.2–1.3) |
| Adala Liang | AdalaLIANG | Video loading and grayscale analysis (2.0–2.1), shared discussion (2.3) |
| Shuyan Ding | shuyanding0815 | Video heart rate estimation (2.2), shared discussion (2.3) |
| Clive Li | C1ive-LIII | Part C: validation, results comparison and notebook summary |

