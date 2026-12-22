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

<img width="1200" height="1600" alt="eca3bb1c-c61c-4171-a7e1-d38fd453d41d" src="https://github.com/user-attachments/assets/7ee24356-1b37-4ca8-ad77-173350e67919" />
<img width="1600" height="1200" alt="5e6d7b46-1dc9-46be-a7ea-27abee7200fb" src="https://github.com/user-attachments/assets/59b7b902-a730-4e66-b42f-5882bc7a0dab" />
# OUTPUT GRAPH :
<img width="1200" height="1600" alt="f3aab39f-95b7-47c2-a79a-9e8e8807ffee" src="https://github.com/user-attachments/assets/169bb473-a007-41be-90ef-3a935330e43a" />


# RESULT:
<img width="1200" height="1600" alt="a5af2c7a-901f-477f-910f-02b4070a52fc" src="https://github.com/user-attachments/assets/c31bc7de-e90b-4185-a794-7581a166042d" />




