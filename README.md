# ACKflow

Phone-based machine health verification for lenders and insurers.

> **Status:** Round 1 concept. Prototype in development. Simulation-validated signal processing. Real motor validation pending.

---

## Overview

Lenders and insurers often cannot verify whether a factory machine (motor, loom, pump, compressor) is healthy before financing or insuring it. ACKflow uses an unrooted Android phone to run a 10-second contactless scan of a running motor. It combines magnetometer, microphone, and camera readings, checks that they agree physically, and signs the result using Android hardware key attestation (StrongBox where available, TEE fallback).

## What It Does

* **Magnetic flux analysis:** Mains-frequency cancellation and Lomb-Scargle spectral estimation for rotor-fault sidebands, using Android `TYPE_MAGNETIC_FIELD_UNCALIBRATED` timestamps.
* **Ultrasonic bearing analysis:** 10–19 kHz bandpass filter and Hilbert envelope on `UNPROCESSED` audio input.
* **Optical shaft speed:** High-frame-rate Camera2 luminance analysis.
* **Cross-sensor consistency check:** Rejects inputs where the three signals do not agree physically.
* **Hardware-attested output:** Signs a SHA-256 digest with Android Key Attestation (StrongBox where available, TEE fallback), bound to a verifier challenge nonce.

## What the Attestation Proves and Does Not Prove

It proves the record was signed by this device's hardware key. It does not by itself prove that the sensor data came from a real running machine. The cross-sensor checks reduce this risk but do not remove it.

## Architecture

Pipeline: capture → preprocessing → spectral/envelope analysis → consistency gate → feature digest → StrongBox / TEE signing → verifier.

```text
+-------------------------------------------------------------------+
|                     Unrooted Android Device                       |
|                                                                   |
|  [Magnetometer]      [Unprocessed Mic]      [Camera2 High-FPS]    |
|        |                     |                       |            |
|        v                     v                       v            |
|  [Mains Cancel +      [10-19 kHz Bandpass    [Luminance Shaft     |
|   Lomb-Scargle]        + Hilbert Envelope]    Speed Estimate]     |
|        \                     |                       /            |
|         \                    |                      /             |
|          +-------------------+---------------------+              |
|                              |                                    |
|                              v                                    |
|                  [Cross-Sensor Consistency Gate]                  |
|                              |                                    |
|                              v                                    |
|                       [SHA-256 Digest]                            |
|                              |                                    |
|                              v                                    |
|           [Android StrongBox / TEE Key Attestation]               |
+------------------------------|------------------------------------+
                               | (JSON + Certificate Chain)
                               v
                  [Lender / Insurer Verifier]
```

## Requirements

* Android device with a magnetometer, microphone, and Camera2 support. Target device: iQOO 16 *(specs pending confirmation)*. Reference device: iQOO 15.
* Android Studio, Kotlin, Android NDK (C++ for signal processing).
* Android 12 or later *(minimum supported API level TBD)*.

## Setup and Build

```bash
git clone https://github.com/ronakmsurana/AckFlow.git
cd AckFlow
# Open in Android Studio, sync Gradle, and run on device
```

## Usage

1. Open the app and place the phone 0.3–1.0 m from a running AC induction motor.
2. Tap **Scan**. The app records for 10 seconds.
3. View the health result and the signed record.
4. Export the record (JSON plus certificate chain).

## Verifier

**Planned:** The verifier will allow a lender or insurer to validate the exported JSON digest signature, confirm the challenge nonce, and verify the X.509 certificate chain back to Google's hardware root of trust.

## Evidence and Limitations

* Signal processing improvements (28.8 dB magnetic noise-floor reduction; 42.0 dB ultrasonic envelope gain) are **simulated** only. Real benchtop validation is pending.
* Scope: surface machines only. Deep borewell pumps are not scanned directly.
* Device sensor limits vary between phones; the app probes capabilities at runtime.
* Not a certified inspection. Not for use as the sole basis for a financial or insurance decision.

## Roadmap

* **Round 1 idea submission:** December 15, 2026
* **Prototype with benchtop motor validation:** December 16–20, 2026
* **Live finale demo on loaned device:** December 26–27, 2026
* **Post-hackathon:** Field pilot with a lender or insurer

## Team

* Harshit S Jain
* Ronak M Surana
* Aayushi Rahul Ramtheke

## Patents and Licensing

* **Provisional patent application:** Planned *(status TBD)*.
* **Code license:** TBD *(e.g., MIT or Apache 2.0)*.

## Acknowledgements

iQOO Builders Cup 2026 (Reskilll, iQOO / vivo Mobile India).

## Contributing

Please open an issue in the repository's [Issues](https://github.com/ronakmsurana/AckFlow/issues) tab.
