# DESIGN OF DIGITAL BUTTERWORTH LOW PASS FILTER USING BILINEAR TRANSFORMATION
# Aim:

To design a digital Butterworth low pass filter using the bilinear transformation method in MATLAB satisfying the given constraints:

0.707≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.08;0.4π≤ω≤π

Assume sampling period T=1second.

# APPARATUS REQUIRED :
MATLAB software
Computer system

Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.4π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.707)=3" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.08)≈21.94" dB"

Sampling period:

T=1" second"

# THEORY :
The Butterworth filter is a maximally flat magnitude filter with no ripples in the passband and stopband.
The bilinear transformation converts an analog filter into a digital filter using the relation:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is done to compensate for frequency distortion introduced by bilinear transformation.
The steps involved are:

1)Prewarp digital frequencies to analog frequencies.  

2)Design analog Butterworth filter.
  
3)Convert analog filter into digital filter using bilinear transformation.
  
4)Plot magnitude and phase response.

# ALGORITHM :

1.	Specify passband and stopband edge frequencies.
2.	Convert digital frequencies to analog frequencies using pre-warping.
3.	Compute filter order and cutoff frequency using Butterworth approximation.
4.	Design analog Butterworth low pass filter.
5.	Convert analog filter into digital filter using bilinear transformation.
6.	Plot frequency response using freqz.
7.	Verify whether the filter satisfies the given constraints.

# MATLAB CODE :
<img width="1200" height="1600" alt="3279310a-7b4f-4686-b8ea-16a7d6b596c8" src="https://github.com/user-attachments/assets/05f928a6-2c39-4693-aa87-9e6f194e9ac4" />
<img width="1200" height="1600" alt="724238f7-a1a8-43ed-a2aa-af05b9736ceb" src="https://github.com/user-attachments/assets/eacbe6f4-fddf-46ee-a93f-1537984fdf48" />


# OUTPUT GRAPH :
<img width="1200" height="1600" alt="bc96c564-4400-480f-a239-3f4d257875dc" src="https://github.com/user-attachments/assets/779d3474-665e-4659-993d-9da854b3c69d" />

# RESULT:
<img width="1600" height="1200" alt="863469bb-3283-44fb-9029-31e417791c3b" src="https://github.com/user-attachments/assets/2bf51926-1f2f-4d21-b06c-f65e95abced1" />



