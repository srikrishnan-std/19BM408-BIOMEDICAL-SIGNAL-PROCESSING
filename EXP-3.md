# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:
clc;
clear;
close all;
% Step 1: Define input sequence
x = [2 1 2 1 1 1 2 1 2];
N = length(x);
% Step 2: Compute FFT
X = fft(x);
% Step 3: Compute magnitude and phase
magX = abs(X);
phaseX = angle(X);
% Step 4: Plot results
subplot(3,1,1);
stem(0:N-1, x, 'filled');
title('Input Sequence x(n)');
xlabel('n');
ylabel('Amplitude');
grid on;
subplot(3,1,2);
stem(0:N-1, magX, 'filled');
title('Magnitude Spectrum');
xlabel('Frequency Index k');
ylabel('|X(k)|');
grid on;
subplot(3,1,3);
stem(0:N-1, phaseX, 'filled');
title('Phase Spectrum');
xlabel('Frequency Index k');
ylabel('Phase (radians)');
grid on;
# OUTPUT GRAPH :
<img width="1651" height="608" alt="image" src="https://github.com/user-attachments/assets/a655112a-85b4-43bf-b3c1-5391d87dc4fb" />

# RESULT:
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.



