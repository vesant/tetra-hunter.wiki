# Developer Documentation

This document provides a technical overview of the TETRA Signal Hunter's codebase, intended for developers who wish to understand, modify, or contribute to the project.

## Codebase Structure

The project is organized into four main Python files:

*   main.py: The entry point of the application. It handles command-line argument parsing (`argparse`) and calls the appropriate function from scanner.py.
*   scanner.py: Contains the core application logic for the two operational modes (`mode_manual` and `mode_scan`). It interfaces with the SDR and uses the DSP module to process data.
*   dsp.py: The digital signal processing heart of the project. This module is responsible for analyzing the raw signal data to find potential TETRA signals.
*   config.py: A centralized location for all key constants and parameters, allowing for easy tuning of the application's behavior.

## Digital Signal Processing (dsp.py)

The detection logic relies on a simple but effective DSP chain.

### 1. `get_psd(sdr)`
This function acquires samples from the SDR and prepares them for analysis.
*   **Sample Acquisition:** It reads `256 * 1024` samples from the RTL-SDR. An initial small read is discarded to allow the SDR's automatic gain control (AGC) to stabilize.
*   **PSD Calculation:** It uses `scipy.signal.welch` to calculate the Power Spectral Density. Welch's method is chosen over a standard FFT because it averages multiple overlapping FFTs, resulting in a much cleaner spectrum with a more stable noise floor.
*   **FFT Shift & dB Conversion:** The frequency bins are shifted using `np.fft.fftshift` to place the 0 Hz (center frequency) in the middle of the array, which is more intuitive for analysis. The resulting power values are then converted to a logarithmic dB scale.

### 2. `detect_tetra(freqs, psd_db, center_freq)`
This function analyzes the calculated PSD to find signals matching the TETRA profile.
*   **Noise Floor Estimation:** The median of the entire PSD is used as a robust estimate of the average noise floor.
*   **Peak Finding:** `scipy.signal.find_peaks` is used to locate all signal peaks that are at least `SIGNAL_THRESHOLD_DB` above the calculated noise floor.
*   **Bandwidth Heuristic:** The crucial step is analyzing the `width` property returned by `find_peaks`. This property, measured in FFT bins, represents the signal's width at half its peak height. This bin width is converted to Hz (`width_bins * BIN_HZ`).
*   **Filtering:** If the calculated `width_hz` falls within the `TETRA_MIN_BW_HZ` and `TETRA_MAX_BW_HZ` range defined in config.py, the signal is flagged as a potential TETRA carrier. Its actual frequency, power, and bandwidth are then returned.

## Application Logic (scanner.py)

### `mode_manual()`
This function provides the real-time GUI.
*   It uses `matplotlib.animation.FuncAnimation` to repeatedly call an `update` function.
*   In each frame, the `update` function clears the plot, calls `get_psd()` to get fresh spectrum data, and then calls `detect_tetra()` to find signals.
*   Detected signals are drawn on the plot using `ax.axvspan` to create the green highlighted region and `ax.text` to label the frequency.

### `mode_scan()`
This function performs the blind sweep.
*   It calculates a `step_hz` based on the sample rate (with an overlap to avoid missing signals on the edges of a sample window).
*   It iterates from the start to the stop frequency, re-tuning the SDR's center frequency at each step.
*   At each step, it calls `get_psd()` and `detect_tetra()` and writes any findings to the tetra_log.txt file. A short `time.sleep()` is included in the loop to allow the SDR's hardware tuner to settle after changing frequency.

## Configuration (config.py)

This file allows for easy tweaking of the core parameters:
*   `SAMPLE_RATE`: The rate at which the SDR samples the spectrum (e.g., 2.048 MHz). This directly impacts the visible bandwidth at any given time.
*   `NFFT`: The number of points for the Fast Fourier Transform. A larger value provides higher frequency resolution but is slower to compute.
*   `BIN_HZ`: Pre-calculated frequency resolution (`SAMPLE_RATE / NFFT`).
*   `TETRA_MIN_BW_HZ` / `TETRA_MAX_BW_HZ`: The core heuristic values. Defines the bandwidth range for a valid TETRA signal.
*   `SIGNAL_THRESHOLD_DB`: How many dB above the noise floor a signal must be to be considered a peak. This helps filter out noise.