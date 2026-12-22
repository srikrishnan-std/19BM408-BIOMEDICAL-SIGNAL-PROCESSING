# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="1600" height="1200" alt="fa02c5bc-5bdd-407d-b627-778f2bc1bf17" src="https://github.com/user-attachments/assets/80d70002-381a-4433-975d-505c9dbd86c5" />
<img width="1200" height="1600" alt="8c614d35-0510-477f-aab0-e69156de746c" src="https://github.com/user-attachments/assets/bb9a57fb-c55e-4187-afcf-ad99a56d5a1d" />

# OUTPUT GRAPH :
<img width="1200" height="1600" alt="bc4261cb-6e09-4be3-8265-685e826e9346" src="https://github.com/user-attachments/assets/ef10f13d-4bd8-458f-8256-29d4cf91a4a8" />


# RESULT :
<img width="1200" height="1600" alt="1d5b2090-4c76-4dbf-b327-7974382fbbce" src="https://github.com/user-attachments/assets/12b7e876-c04f-4599-b586-efb5663a31e6" />



