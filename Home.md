# Bm-Bcall-Detector

## Description

**What:** Automatic detector for blue whale B calls

**How:** Matches spectrograms of the sound recording in [Triton](https://github.com/MarineBioAcousticsRC/Triton.git) to a template spectrogram of a blue whale call, called the kernel. This template matches the third harmonic of a typical blue whale B call and must be updated within and between years.

![bcall](https://user-images.githubusercontent.com/54909460/178071999-75690e00-bebe-4101-ace7-da88ea99a222.jpg)

**Why:** Blue whale B calls are very stereotyped calls, making them ideally suited for spectrogram correlation. Automatic detection is much faster than manual logging and precision/recall rates above 80% can often be achieved with minimal verification of the data. 

**Output:** XML file with the start times of individual B calls

## Assumed knowledge

- Matlab basics
- Opening LTSAs and logging calls in [Triton](https://github.com/MarineBioAcousticsRC/Triton)

## The Bm-Bcall-Detector step-by-step

### Setting up Nilus

###