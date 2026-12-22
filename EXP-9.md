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
<img width="900" height="1600" alt="70d2e2dd-2065-4cb9-bfde-4ef12e2083cc" src="https://github.com/user-attachments/assets/f71aa1ef-35b1-4564-9525-12f36948440e" />
<img width="900" height="1600" alt="8d4d5665-31b8-455b-a329-8dffea28422c" src="https://github.com/user-attachments/assets/82412b38-ea94-464f-9ab7-d941f373eeff" />


# OUTPUT GRAPH :
<img width="900" height="1600" alt="9c5f03f1-c8a6-45b5-9e7d-522765f73fd5" src="https://github.com/user-attachments/assets/10577bf3-943c-49a6-a1a5-9c1016ed6fe5" />


# RESULT :
<img width="900" height="1600" alt="c8526e8a-d254-4e5f-a613-50c82318994e" src="https://github.com/user-attachments/assets/2a005280-5031-4483-aa78-3475f1d91145" />

