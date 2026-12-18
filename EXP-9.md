# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response
clc;
clear;
close all;

% FIR Low-Pass Filter using Hanning Window
N = 7;
Wn = 0.8;

% Design FIR filter
b = fir1(N, Wn, 'low', hann(N+1));
a = 1;

% Calculate frequency response
[H, w] = freqz(b, a, 1024);

% Normalized frequency
f = w/pi;

% Magnitude response
mag = abs(H);

% Phase response
phase = angle(H);

% Plot Magnitude and Phase Response
figure;

subplot(2,1,1);
plot(f, mag, 'LineWidth', 2);
grid on;
xlabel('Normalized Frequency (\omega/\pi)');
ylabel('|H(\omega)|');
title('Magnitude Response of FIR High-Pass Filter (Hanning Window)');
xlim([0 1]);
ylim([0 1]);

subplot(2,1,2);
plot(f, phase, 'LineWidth', 2);
grid on;
xlabel('Normalized Frequency (\omega/\pi)');
ylabel('Phase (radians)');
title('Phase Response');
xlim([0 1]);
ylim([-4 4]);
# MATLAB CODE :


# OUTPUT GRAPH :
<img width="572" height="423" alt="image" src="https://github.com/user-attachments/assets/769fd4dc-3352-48f9-b352-5c2513fed9c7" />

# RESULT :
The FIR filter was designed using Hanning window.
