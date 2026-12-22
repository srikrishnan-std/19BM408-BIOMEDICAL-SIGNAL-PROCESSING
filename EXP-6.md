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

<img width="1200" height="1600" alt="3279310a-7b4f-4686-b8ea-16a7d6b596c8" src="https://github.com/user-attachments/assets/59a0c98b-9cc2-44b5-952c-516f8240cb9e" />
<img width="1200" height="1600" alt="724238f7-a1a8-43ed-a2aa-af05b9736ceb" src="https://github.com/user-attachments/assets/acec98bd-43f1-478a-ab55-94b01ab52ee8" />

# OUTPUT GRAPH :

<img width="1200" height="1600" alt="bc96c564-4400-480f-a239-3f4d257875dc" src="https://github.com/user-attachments/assets/68906d23-0ead-43a1-b944-3046815d0ca5" />


# RESULT:
<img width="1600" height="1200" alt="863469bb-3283-44fb-9029-31e417791c3b" src="https://github.com/user-attachments/assets/e8146482-ccc0-4668-8e60-d663a6411d42" />

