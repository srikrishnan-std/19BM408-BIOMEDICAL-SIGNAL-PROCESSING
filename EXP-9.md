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
<img width="900" height="1600" alt="61c66c98-23b6-4b21-a254-585b01d12910" src="https://github.com/user-attachments/assets/3de04572-26da-471b-85a2-dc408638eeba" />
<img width="900" height="1600" alt="da714e6a-4f90-4258-a4ce-c083376ad6a3" src="https://github.com/user-attachments/assets/37a604d1-1f33-4f52-8ec8-f92c4267e2be" />



# OUTPUT GRAPH :
<img width="900" height="1600" alt="f2f0ac21-272d-47de-940e-aa1a2c34d278" src="https://github.com/user-attachments/assets/1f4e87a3-3a42-4abf-a1c9-ee7575280551" />



# RESULT :
<img width="900" height="1600" alt="aa5d6281-2969-4ce9-8094-0b0aa20c6252" src="https://github.com/user-attachments/assets/8787cf04-0da4-42c4-b935-2e6e4182f240" />


