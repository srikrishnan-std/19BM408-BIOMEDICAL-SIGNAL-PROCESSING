# DESIGN OF DIGITAL CHEBYSHEV LOW PASS FILTER USING BILINEAR TRANSFORMATION

# AIM:
To design a digital Chebyshev low pass filter using the bilinear transformation method in MATLAB satisfying the following constraints:

0.8≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.2;0.32π≤ω≤π
Assume sampling period T=1second.

# APPARATUS REQUIRED :

MATLAB software
  
Computer system
  
Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.32π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.8)≈1.94" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.2)≈13.98" dB"

Sampling period:

T=1" second"

# Theory:

Chebyshev filters provide a sharper transition between passband and stopband compared to Butterworth filters but allow ripples in the passband (Type-I).
The bilinear transformation converts an analog filter into a digital filter using:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is required to compensate for frequency warping introduced by bilinear transformation.
Steps involved:
Prewarp the digital frequencies.
Design an analog Chebyshev filter.
Convert it into a digital filter using bilinear transformation.
Plot magnitude and phase response.

# ALGORITHM :

1)Specify passband and stopband edge frequencies.

2)Convert digital frequencies into analog frequencies using pre-warping.

3)Calculate filter order using Chebyshev approximation.

4)Design analog Chebyshev low pass filter.

5)Convert analog filter to digital filter using bilinear transformation.

6)Plot frequency response using freqz.

7)Verify that the designed filter meets the given constraints.

# MATLAB CODE :
<img width="1600" height="1200" alt="7664fea7-8b07-4bf5-9c5d-ba26ba0c921b" src="https://github.com/user-attachments/assets/69386cf8-7dad-4949-9ef0-f79a7c5e1e1d" />
<img width="1600" height="1200" alt="5affcae2-b9f5-43e7-87a5-85cce7f40232" src="https://github.com/user-attachments/assets/58d7b396-82a2-4637-b5b2-17554e75eb96" />
<img width="1600" height="1200" alt="1165dc8b-5acb-4b50-8832-a2f49b8235bd" src="https://github.com/user-attachments/assets/051c5be9-3806-4a75-9957-e5bd8710b1a1" />

# OUTPUT GRAPH :
<img width="1600" height="1200" alt="ae18e5c0-b484-4fc6-8917-88ef59addf84" src="https://github.com/user-attachments/assets/2393ce54-ae37-4978-a6eb-a95a63e5f37e" />



# RESULT:
<img width="1600" height="1200" alt="61f91ab4-5130-4f68-976f-5cebefed10bc" src="https://github.com/user-attachments/assets/9b79b5bd-68da-428a-adc0-6b21b3f7756e" />


