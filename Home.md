# Bm-Bcall-Detector

## Description

**What:** Automatic detector for blue whale B calls

**How:** Matches spectrograms of the sound recording in [Triton](https://github.com/MarineBioAcousticsRC/Triton.git) to a template spectrogram of a blue whale call, called the kernel. This template consists of the frequency at five time points (see figure below) from the third harmonic of a typical blue whale B call and must be updated within and between years.

![bcall](https://user-images.githubusercontent.com/54909460/178071999-75690e00-bebe-4101-ace7-da88ea99a222.jpg)

**Why:** Blue whale B calls are very stereotyped calls, making them ideally suited for spectrogram correlation. Automatic detection is much faster than manual logging and precision/recall rates above 80% can often be achieved with minimal verification of the data. 

**Output:** XML file with the start times of individual B calls

## Assumed knowledge

- Matlab basics
- Opening LTSAs and logging calls in [Triton](https://github.com/MarineBioAcousticsRC/Triton)

## The Bm-Bcall-Detector step-by-step

### Setting up Nilus

### Things we need
There a few things we need before we can jump in and run the Bm-Bcall-Detector:

1. [Groundtruth](https://github.com/alrice12/Bm-Bcall-Detector/wiki/Groundtruth)

   The groundtruth is a series of manually logged calls that we will use to optimize detector performance for a given dataset.

2. [Kernel](https://github.com/alrice12/Bm-Bcall-Detector/wiki/Kernel)

   The kernel is the template that the detector uses to identify B calls in a dataset

3. [Threshold](https://github.com/alrice12/Bm-Bcall-Detector/wiki/Threshold)

   The threshold is a parameter that the detector uses, which is based on groundtruth performance. You can't calculate a threshold without first making a groundtruth and a kernel

### Run the detector
Now that you have an appropriate groundtruth, kernel, and threshold for your dataset, you can start detecting blue whale B calls! 