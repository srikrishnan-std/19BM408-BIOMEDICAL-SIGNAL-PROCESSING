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
clc;
clear;
close all;
% Input sequence
x = [1 2 3 4 5 6 7 8];
N = length(x);
% Check if N is power of 2
if mod(log2(N),1) ~= 0
 error('Length of input must be a power of 2');
end
% Bit reversal
n = 0:N-1;
bin_index = bitrevorder(n+1);
x = x(bin_index);
% FFT computation (Radix-2 DIT)
stages = log2(N);
X = x;
for stage = 1:stages
 m = 2^stage; 
 half_m = m/2;
 Wm = exp(-1j*2*pi/m);
 for k = 0:(N/m - 1)
 for j = 0:half_m-1
 t = Wm^j * X(k*m + j + half_m + 1);
 u = X(k*m + j + 1);
 X(k*m + j + 1) = u + t;
 X(k*m + j + half_m + 1) = u - t;
end
end
end
end
% Magnitude and phase
magX = abs(X);
phaseX = angle(X);
% Plot input, magnitude, and phase
subplot(3,1,1);
stem(0:N-1, x, 'filled');
xlabel('n'); ylabel('Amplitude');
title('Input Sequence (Time Domain)');
grid on;
subplot(3,1,2);
stem(0:N-1, magX, 'filled');
xlabel('k'); ylabel('|X(k)|');
title('Magnitude Spectrum');
grid on;
subplot(3,1,3);
stem(0:N-1, phaseX, 'filled');
xlabel('k'); ylabel('Phase (radians)');
title('Phase Spectrum')
grid on;
# OUTPUT GRAPH :
<img width="811" height="426" alt="image" src="https://github.com/user-attachments/assets/38b19329-d3bc-4fec-a708-41250bd8bd03" />

# RESULT:
A digital Butterworth low pass filter satisfying the given constraints was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.


