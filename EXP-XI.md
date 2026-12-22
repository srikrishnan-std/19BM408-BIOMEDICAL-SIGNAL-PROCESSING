# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :
<img width="900" height="1600" alt="9695627f-e1a9-4771-9fde-e4df5d57f2d0" src="https://github.com/user-attachments/assets/d0aef848-c3c2-4fd4-8724-b84aaecd31a3" />

# OUTPUT GRAPH :
<img width="900" height="1600" alt="62504473-4736-4bd3-a1a6-7f9220713282" src="https://github.com/user-attachments/assets/a3f328c6-32e2-4968-9513-793d5c7d3377" />

# RESULT :
<img width="900" height="1600" alt="b73ebd21-a5aa-4b5e-9ba1-a14fcce56c6a" src="https://github.com/user-attachments/assets/2a21ab37-bbef-4b9a-8409-306aa0c74644" />
