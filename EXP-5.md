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
<img width="1600" height="1200" alt="522d2ea7-252f-4e79-b89c-981508f29c3d" src="https://github.com/user-attachments/assets/748d3896-d42e-4370-bca4-9feb4ae8f7b3" />
<img width="1600" height="1200" alt="7d8da301-b2b5-4ca9-abed-7c9ccfb2e2c6" src="https://github.com/user-attachments/assets/6831343c-a39d-4c3b-bb70-da865effcbdb" />
<img width="1600" height="1200" alt="7d9585b7-a52c-4b80-bbdc-aebc6f581a04" src="https://github.com/user-attachments/assets/e5b0dcaa-30e8-45bd-b2a7-98dcbf63f169" />

# OUTPUT GRAPH :
<img width="1200" height="1600" alt="e96926de-ec8b-4bc7-b446-563400a043d9" src="https://github.com/user-attachments/assets/2b8f2171-282e-407f-88bc-62071983398b" />
# RESULT:
<img width="1600" height="1200" alt="7e41315c-f96d-4db9-b7aa-319bcaed54ea" src="https://github.com/user-attachments/assets/edc766f1-983d-418d-b2a0-2d7715fba31a" />



