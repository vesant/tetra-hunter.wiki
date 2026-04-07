## What is This Tool?

TETRA Signal Hunter is a spectrum analysis tool that identifies potential TETRA signals based on their unique spectral characteristics. It does **not** decode, demodulate, or intercept any data; it simply looks for the visual "fingerprint" of a TETRA control channel to help you map out active frequencies.

## How It Works

The script uses a heuristic-based approach to signal detection:

1.  **Read Samples:** It tunes an RTL-SDR to a specific frequency and reads a block of raw RF data.
2.  **Calculate PSD:** It computes the Power Spectral Density (PSD) of the samples to view the signal strength across the frequency range.
3.  **Find Peaks:** It identifies signal peaks that rise significantly above the calculated noise floor.
4.  **Measure Bandwidth:** For each peak, it measures the signal's width.
5.  **Identify TETRA:** If a signal's width is approximately **18-24 kHz**, it is flagged as a potential TETRA signal. This is because TETRA's pi/4-DQPSK modulation creates a very distinct, flat-topped signal shape within this bandwidth range.

## Core Features

The application has two primary modes of operation:

#### 1. Manual Mode (`-m`)
This mode opens a live, real-time plot of the radio spectrum centered on a frequency you specify. It's perfect for visually confirming a signal.
- **Live Graph:** See the spectrum activity as it happens.
- **Automatic Highlighting:** Any signal that matches the TETRA bandwidth profile is automatically marked with a green overlay and a label, making it easy to spot.

#### 2. Scan Mode (`-s`)
This mode performs a "blind" sweep across a wide frequency range that you define. It runs without a graphical interface for maximum speed.
- **Automated Sweeping:** Steps through the spectrum in chunks.
- **Logging:** Automatically saves the exact frequency, power, and bandwidth of every detected TETRA signal to a tetra_log.txt file.