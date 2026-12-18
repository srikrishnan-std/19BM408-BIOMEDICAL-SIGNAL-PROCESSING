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
clc;
clear all;
close all;

AP = 0.8;             % Gain at passband edge frequency
AS = 0.2;             % Gain at stopband edge frequency

PEF_D = 0.2*pi;       % Passband edge digital frequency
SEF_D = 0.32*pi;      % Stopband edge digital frequency

T = 1;                % Sampling time

alpha_P = -20*log10(AP);   % Passband attenuation in dB
alpha_S = -20*log10(AS);   % Stopband attenuation in dB

PEF_A = (2/T)*tan(PEF_D/2);
SEF_A = (2/T)*tan(SEF_D/2);

% Order and cutoff frequency
[N,CF] = cheb1ord(PEF_A,SEF_A,alpha_P,alpha_S,'s');

% Normalized transfer function
[Bn,An] = cheby1(N,alpha_P,1,'s');

disp('Normalized Transfer Function is')
Hsn = tf(Bn,An)

% Unnormalized transfer function
[B,A] = cheby1(N,alpha_P,CF,'s');

disp('Unnormalised Transfer Function is')
Hs = tf(B,A)

% Digital transfer function
[num,den] = impinvar(B,A,1/T);

disp('Digital Transfer Function is')
Hz = tf(num,den,T)

% Frequency response
w = 0:pi/16:pi;

disp('Frequency Response is')
Hw = freqz(num,den,w);

% Magnitude response
disp('Magnitude Response is')
Hw_mag = abs(Hw);

% Plot graph
plot(w/pi,Hw_mag,'k','LineWidth',1.5);
grid on;

title('Magnitude Response of Chebyshev 3rd Order Lowpass Filter','FontWeight','b');
xlabel('Normalised frequency, \omega/\pi','FontWeight','b');
ylabel('Magnitude','FontWeight','b');

axis([0 1 0 1]);
# OUTPUT GRAPH :
<img width="843" height="442" alt="image" src="https://github.com/user-attachments/assets/23c28671-f588-4f6f-ac5c-b959bc7246ba" />

# RESULT:
A digital Chebyshev low pass filter satisfying the given specifications was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.
