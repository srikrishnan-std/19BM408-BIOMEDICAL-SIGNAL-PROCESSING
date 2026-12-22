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

<img width="1200" height="1600" alt="fcce003f-1ae2-417a-8311-da50b49f692a" src="https://github.com/user-attachments/assets/7434019c-2d41-4093-a2f9-c97ea1962b5d" />
<img width="1200" height="1600" alt="db15befb-1e34-4e51-9cea-dec31780aada" src="https://github.com/user-attachments/assets/5ecde30b-cc97-466d-bbf6-c6b456e64dab" />
# OUTPUT GRAPH :
<img width="1200" height="1600" alt="1616b728-5749-4bae-be83-acae7e9eca12" src="https://github.com/user-attachments/assets/2d0590dc-0ccf-49e1-b284-1cfde06cec5a" />


# Result :
<img width="1200" height="1600" alt="f2b3f299-2051-42de-a024-40719e61d6a2" src="https://github.com/user-attachments/assets/65fbfd0b-a01d-4dc9-9dbc-2b20781629f6" />





# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



