# audio-frequency-analysis-hackgenisis-2026
1st Prize winning project at HACKGENISIS 2026 – 24-Hour National-Level Hackathon | Audio Frequency Analysis using Analog Circuits
# 🎧 Audio Frequency Analysis Using Analog Circuits

## 🥇 1st Prize — HACKGENISIS 2026

**24-Hour National-Level Hackathon**

**Team:** CIRCUIT CRAFTERS  
---
<img width="1600" height="898" alt="winning" src="https://github.com/user-attachments/assets/fb5e1eb7-3528-4dda-93d7-ada10a18ac54" />

## 📌 Project Overview

The project focuses on designing a low-noise analog front-end for microphone signals and processing the conditioned audio signal for frequency analysis.

The system captures audio through a microphone, amplifies the weak signal, removes unwanted frequency components using active filters, adjusts the signal level, shifts it to a suitable DC bias level, and feeds the conditioned signal to the ESP32 ADC for digital processing.


## 🎯 Objectives
images
- Capture real-world audio signals using a microphone.
- Amplify weak microphone signals using a low-noise amplifier.
- Remove unwanted low-frequency noise using an active high-pass filter.
- Remove unwanted high-frequency noise using an active low-pass filter.
- Adjust the signal amplitude using a variable gain stage.
- Shift the signal to a suitable DC bias level for the ADC.
- Convert the conditioned analog signal into digital data using the ESP32 ADC.
- Perform digital audio frequency analysis.

images

## 🏗️ System Architecture

<img width="480" height="494" alt="flowchart" src="https://github.com/user-attachments/assets/d7cb46ca-7e75-408e-9906-3af3d0d68d4c" />


### Signal Flow

Microphone → Preamplifier → High-Pass Filter → Low-Pass Filter → Gain/Level Adjustment → DC Level Shifter → ESP32 ADC → Digital Frequency Analysis

## 🔧 Circuit Design

### 1. Microphone Interface

The electret microphone captures the real-world audio signal and provides the initial electrical representation of the sound.

### 2. Low-Noise Amplifier

The weak microphone signal is amplified to a suitable level while maintaining signal quality.

### 3. High-Pass Filter

The high-pass filter removes unwanted low-frequency components and helps condition the audio signal.

### 4. Low-Pass Filter

The low-pass filter suppresses unwanted high-frequency components and limits the required signal bandwidth.

### 5. Variable Gain Stage

The gain/level adjustment stage allows the amplitude of the conditioned signal to be controlled.

### 6. DC Level Shifter

The level shifter adds a suitable DC bias so that the signal remains within the allowable input range of the ESP32 ADC.

### 7. ESP32 ADC

The conditioned analog signal is converted into digital samples for further frequency analysis.


## 📐 Design Constraints

| Parameter | Requirement |
|---|---|
| Bandwidth | Adjustable within 20 Hz – 20 kHz |
| Gain | Variable gain control |
| Input | Microphone signal |
| Output | Clean amplified and conditioned signal |
| ADC | ESP32 ADC |


## ⚙️ Working Principle

1. The microphone captures the incoming audio signal.
2. The weak microphone signal is amplified using the preamplifier.
3. The amplified signal passes through the high-pass filter to suppress unwanted low-frequency components.
4. The signal then passes through the low-pass filter to suppress unwanted high-frequency components.
5. The signal amplitude is adjusted using the variable gain stage.
6. A DC bias is added to shift the signal into the suitable range for the ESP32 ADC.
7. The ESP32 ADC converts the conditioned analog signal into digital samples.
8. The digital samples are processed for frequency analysis.

simulation


<img width="480" height="195" alt="ckt_daigram" src="https://github.com/user-attachments/assets/aa5be197-2b70-449a-94e7-fcb61b9a8d95" />


## oscilloscope Output graph

<img width="719" height="400" alt="output" src="https://github.com/user-attachments/assets/e835c0a8-6c4c-43e3-b459-d9bbfb3e601d" />

## 👥 Team — CIRCUIT CRAFTERS

| Team Member |
|---|
| Shridhar Angadi |
| Shrinivas M |
| Vaibhav Revankar |
| Vanishree Kulakarni |

documentation:

[Circuit Crafter_Grand Finale.pptx](https://github.com/user-attachments/files/31010165/Circuit.Crafter_Grand.Finale.pptx)




