# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
clc;
clear;
% Input signal
x = [1 2 3 4];
N = length(x);
% Compute DFT
X = fft(x);
% Compute IDFT
x_rec = ifft(X);
% Frequency vector
k = 0:N-1;
% Plot results
subplot(2,2,1);
stem(0:N-1, x);
title('Input Sequence x[n]');
xlabel('n'); ylabel('x[n]'); grid on;
subplot(2,2,2);
stem(k, abs(X));
title('Magnitude Spectrum');
xlabel('k'); ylabel('|X[k]|'); grid on;
subplot(2,2,3);
stem(k, angle(X));
title('Phase Spectrum');
xlabel('k'); ylabel('∠X[k]'); grid on;
subplot(2,2,4);
stem(0:N-1, real(x_rec));
title('Reconstructed Sequence from IDFT');
xlabel('n'); ylabel('x[n]'); grid on;
# OUTPUT GRAPH :
<img width="896" height="615" alt="image" src="https://github.com/user-attachments/assets/10a4ecde-8eaa-4a45-99cd-87c10a9e7474" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.




# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



